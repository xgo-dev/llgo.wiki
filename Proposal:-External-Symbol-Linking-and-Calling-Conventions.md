Define how LLGo extends `//go:linkname` with two pseudo package paths, `C` and `stdcall`, that jointly express a native calling convention and a symbol-mangling scheme; define `//llgo:link` as a superset of `//go:linkname` that additionally allows a plain function symbol to be linked as a Go method; and define how both directives' implied convention relates to the explicit `//llgo:cdecl` / `//llgo:stdcall` attributes used elsewhere.

## Background and goals

Native bindings need a way to say "this Go declaration is implemented by that external symbol," and, for a native symbol, to say which calling convention and name form that symbol uses. Standard `//go:linkname` already binds a declaration to another symbol by name; it has no notion of calling convention or mangling, because pure Go symbols don't need one. LLGo repurposes the second argument's package-path position to carry that information via two reserved pseudo package paths, and extends the mechanism further with `//llgo:link` so that a plain global function can back a method.

This proposal aims to:

- Specify the standard behavior of `//go:linkname` that LLGo preserves.
- Specify the `C` and `stdcall` pseudo package paths: what target-symbol form each produces, and how each simultaneously implies a calling convention and a mangling scheme.
- Specify `//llgo:link` as accepting `//go:linkname`'s pull form only, plus a method-linking form that binds a global function symbol to a method declaration, remapping the receiver to an explicit parameter.
- Define why every `//llgo:link` declaration still carries a Go function body, and confirm that such a body carries no semantic weight for LLGo.
- Establish that a linkname/link-implied convention and an explicit `//llgo:cdecl`/`//llgo:stdcall` attribute are never both present on one declaration, and that they must agree wherever both are observable (e.g., through a named function type).

## `//go:linkname`

`//go:linkname localname [importpath.name]` is the standard Go compiler directive. LLGo accepts it with its existing semantics:

- **Pull form** — a declaration with no body, with `importpath.name` given: the declaration is implemented by that other symbol.

  ```go
  package clock

  import _ "unsafe" // required for go:linkname

  //go:linkname nanotime runtime.nanotime
  func nanotime() int64
  ```

  Here `clock.nanotime` has no body of its own; calls to it are calls to the runtime's private `nanotime`.

- **Push form** — a declaration with a body, with only `localname` given (or with `importpath.name` naming itself): the declaration's own compiled symbol is additionally exposed under `localname` for others to link against.

  ```go
  package sync2

  //go:linkname fastrand
  func fastrand() uint32 {
      return xorshift(&state)
  }
  ```

  Here `sync2.fastrand`'s real implementation is compiled normally, and other packages may reach it via `//go:linkname fastrand sync2.fastrand` in their own pull-form declarations.

`importpath.name` ordinarily names a real Go package path and an identifier within it, as in both examples above. LLGo reserves two additional, non-package values for this position: `C` and `stdcall`.

## The `C` and `stdcall` pseudo package paths

`C.<symbol>` and `stdcall.<symbol>` are not references to a package named `C` or `stdcall`; they are reserved forms that tell LLGo two things at once about `<symbol>`:

| Pseudo package path | Implied calling convention | Implied symbol form (mangling) |
| --- | --- | --- |
| `C.<symbol>` | `cdecl` | Link directly against `<symbol>` as written — the plain C symbol name, with none of Go's package-qualified name mangling applied. |
| `stdcall.<symbol>` | `stdcall` | Link against the stdcall-decorated form of `<symbol>` (e.g., the platform's `_<symbol>@N`-style decoration on 32-bit Windows), computed from `<symbol>` and the declaration's argument layout. |

These two aspects — convention and mangling — always travel together: choosing `C.` or `stdcall.` is a single decision about how the target native toolchain named and will call the symbol, not two independent choices. Any other `importpath.name` value (a real Go package path) implies neither a calling convention nor a mangling scheme; it is resolved as an ordinary Go symbol reference and carries no calling-convention information.

For example:

```go
package libc

import _ "unsafe"

//go:linkname Malloc C.malloc
func Malloc(size uintptr) unsafe.Pointer

//go:linkname Free C.free
func Free(p unsafe.Pointer)
```

`Malloc` and `Free` are both `cdecl` and link directly against the C library's `malloc`/`free` symbols, unmangled. On Windows, the same pattern with `stdcall` instead reaches a decorated symbol:

```go
package winapi

import _ "unsafe"

//go:linkname GetTickCount stdcall.GetTickCount
func GetTickCount() uint32
```

On Windows/386, `GetTickCount` is called using x86 stdcall (callee cleans the stack), and the linker looks for the stdcall-decorated form of the symbol (e.g. `_GetTickCount@0`) rather than the bare name `GetTickCount`.

Because the convention is already implied by `C.`/`stdcall.`, a `//go:linkname` declaration using either form does **not** also carry an explicit `//llgo:cdecl` or `//llgo:stdcall` annotation — the two mechanisms are never layered on the same declaration. Where the declaration is later used as a value of a named native function type, or is called through a `cdecl`/`stdcall`-annotated function type, the named type's declared convention must match the convention implied by `C.`/`stdcall.`; a mismatch is a conflicting-declaration error. For instance, the following is rejected, because `Malloc` above is implicitly `cdecl` while `winapi.WindowProc` is declared `stdcall`:

```go
//llgo:stdcall
type WindowProc func(hwnd uintptr, message uint32, wparam, lparam uintptr) uintptr

var _ winapi.WindowProc = libc.Malloc // error: conflicting calling convention (cdecl vs stdcall)
```

## `//llgo:link`

`//llgo:link` supports only the **pull form** of `//go:linkname`: a declaration is implemented by another symbol. It does not support the push form — `//llgo:link` cannot be used to expose a declaration's own compiled symbol under an additional name. Within the pull form, it accepts plain Go package-path targets and the `C.`/`stdcall.` pseudo package paths with their implied convention and mangling, written as a single `//llgo:` line rather than a two-token compiler directive:

```go
//llgo:link Fatal C.abort
func Fatal() {
}
```

A more typical binding takes arguments and a result, still with an empty (or placeholder) body purely to satisfy the standard toolchain:

```go
//llgo:link Strlen C.strlen
func Strlen(s *byte) uintptr {
    return 0
}
```

Unlike `//go:linkname`'s pull form, the declaration must still carry an explicit (if empty) function body — see "The declared body is not used" below.

`//llgo:link` additionally allows `localname` to be a method selector, `(*T).Method` or `T.Method`, linking a plain global function symbol to a method:

```go
//llgo:link (*File).Dup C.file_dup
func (this *File) Dup(flags c.Int) *File {
    return nil
}
```

Here `file_dup`'s native prototype is:

```go
func file_dup(src *File, flags c.Int) *File
```

Linking a method this way maps the method's receiver to the target function's leading parameter: `(this *File)` corresponds to `src *File`, and the remaining method parameters and results correspond positionally to the target's remaining parameters and results. This mapping follows the same rule Go itself uses when a method is viewed as a function with an explicit receiver parameter — `//llgo:link` simply lets that function be a global symbol instead of another Go method.

A second example, binding a no-argument method to a C symbol that also takes the receiver as its only parameter:

```go
//llgo:link (*File).Close C.file_close
func (this *File) Close() c.Int {
    return 0
}
```

with native prototype `func file_close(f *File) c.Int`.

### The declared body is not used

Every `//llgo:link` declaration — a plain function like `Fatal` above or a method like `(*File).Dup` — must carry an ordinary Go function body, even if that body is empty (`{}`) or a placeholder (`return nil`). The standard Go toolchain does not recognize `//llgo:link`; it treats the line as an ordinary comment. `//go:linkname`'s pull form is special-cased by the standard compiler (given an `unsafe` import) to permit a missing body, but with no such directive in view, a bodyless `func Fatal()` or `func (this *File) Dup(...) *File` would simply be an ordinary declaration with a missing function body, which the standard compiler rejects. The body is therefore required purely so that `go build`, `go vet`, and similar tools accept the file.

The body's content carries no semantic weight for LLGo: LLGo ignores it entirely and generates the declaration's real implementation as a direct binding to the target symbol (with the receiver-to-parameter mapping described above, for a method). Any body is acceptable for this purpose, as long as it is syntactically valid and type-correct.

## Interaction with function attributes and function types

A linked declaration — via `//go:linkname` or `//llgo:link` — is otherwise an ordinary function or method declaration for the rest of the attribute system:

- Function attributes such as `noreturn` and `cold`, and parameter/result attributes such as `nonnull` or `range`, may be written on a linked declaration and carry their usual meaning, numbered according to the declaration's own Go signature (for a method-linking `//llgo:link`, that means the method's own parameter list, not the target function's parameter list — the receiver-to-parameter remapping is internal to the linkage, not visible to attribute indexing).
- If the declaration's signature includes a function-typed parameter or result, that function type's own calling convention must agree with the convention implied by `C.`/`stdcall.`, where present. For example:

  ```go
  //llgo:cdecl
  type CompareFunc func(a, b unsafe.Pointer) c.Int

  //llgo:link Qsort C.qsort
  func Qsort(base unsafe.Pointer, nmemb, size uintptr, compar CompareFunc) {
  }
  ```

  Here `Qsort` is implicitly `cdecl` (from `C.qsort`), and its `compar` parameter's type, `CompareFunc`, is independently declared `cdecl` — the two must agree, and do. Had `CompareFunc` instead been declared `//llgo:stdcall`, this would be a conflicting-declaration error, since a C library's `qsort` calls its comparator using the C convention, not stdcall.
- A mismatch between an implied convention and any other declaration of the same symbol — an explicit attribute, a named function type it is assigned to, or another linkname/link declaration of the same target — is reported as a conflicting-declaration error at the source annotation.

## Calling convention reference (`cdecl` / `stdcall`)

For declarations that state their convention directly, rather than through `C.`/`stdcall.`, `cdecl` and `stdcall` are function attributes, written with no selector, applying to a function declaration or a named function type as a whole:

| Attribute | Applicable object | Meaning |
| --- | --- | --- |
| `cdecl` | Function declaration / named function type | Use the target platform's native C calling convention. |
| `stdcall` | Function declaration / named function type | Use the Windows calling convention shown in the table below. |

`cdecl` and `stdcall` are mutually exclusive on a single declaration. Native definitions use concrete, fixed-arity signatures supported by the selected ABI; C variadic binding support remains available through `cdecl`, and `stdcall` requires a fixed-arity signature.

| Target | `cdecl` | `stdcall` |
| --- | --- | --- |
| Windows/386 | Native C ABI; caller cleans up stack arguments. | x86 stdcall; callee cleans up stack arguments. |
| Windows/amd64 and Windows/arm64 | Platform native C ABI. | The same platform native C ABI. |
| Other targets supported by LLGo's C ABI | Target native C ABI. | Report an unsupported-target error. |

These Windows rules follow the platform's [cdecl](https://learn.microsoft.com/en-us/cpp/cpp/cdecl?view=msvc-170) and [stdcall](https://learn.microsoft.com/en-us/cpp/cpp/stdcall?view=msvc-170) conventions. This table applies identically whether the convention comes from an explicit attribute or is implied by `C.`/`stdcall.` — the two are different sources for the same piece of information, never combined on one declaration.

## Validation and compatibility

Definitions, declarations, direct calls, indirect calls, and callbacks must agree on the calling convention, regardless of whether it was stated explicitly or implied by `C.`/`stdcall.`. Symbol visibility and names continue to be determined by export and linkname/link declarations; calling-convention attributes must agree with those declarations.

Known declarations of the same function, including those connected by `//go:linkname` or `//llgo:link`, must agree: on signature (accounting for the receiver-to-parameter remapping in a method-linking `//llgo:link`), on visibility, and on calling convention and mangling (explicit or implied). For a method-linking `//llgo:link`, the target function's leading parameter type must be compatible with the method's receiver type.

Existing `llgo:type C` and `llgo:type stdcall` function-type annotations remain compatible with `llgo:cdecl` and `llgo:stdcall`; non-function uses of `llgo:type C` retain their C representation meaning. Existing Go directives, export declarations, and `//go:linkname` behavior outside of LLGo's extensions remain compatible. Generic attributes are validated against concrete types, and cached builds must reflect changes to linkname/link targets or convention annotations.

## ABI implementation

| Attribute | Direct matching LLVM value | Packing, splitting or indirect passing |
| --- | --- | --- |
| `cdecl` / `stdcall` | Select the declared or symbol-implied calling convention. | Apply its argument and result rules consistently to definitions and all calls, including calls through a `//go:linkname`/`//llgo:link`-bound symbol. |

An ABI can pass values directly, pack or split them into registers, or pass an argument-copy address, including LLVM byval; results can also be written into caller-provided storage through sret. The selected calling convention determines these rules, applied consistently whether the call target is a direct definition, an indirect call through a function pointer, a callback, or a linked symbol. For a method-linking `//llgo:link`, the receiver is placed in the target's leading parameter position under these same rules. Compiler-added GC and scheduling operations must also be accounted for consistently across all of these; required operations that cannot be reconciled with the convention produce a diagnostic.

## Acceptance criteria

1. `//go:linkname` is accepted with upstream-compatible pull and push semantics.
2. `C.<symbol>` and `stdcall.<symbol>` are recognized in the `importpath.name` position of `//go:linkname` (and the target position of `//llgo:link`), each implying both a calling convention and its corresponding symbol-mangling behavior; other `importpath.name` values imply neither.
3. `//llgo:link localname target` is accepted only in pull form (rejected if used to attempt a push-form export), and requires a function body — even an empty one — on both plain function and method declarations; `localname` accepts a plain identifier or a `(*T).Method` / `T.Method` method selector.
4. Method-linking `//llgo:link` correctly maps the receiver to the target function's leading parameter and the remaining parameters/results positionally, with signature-compatibility checks between the receiver type and that leading parameter.
5. The Go function body required on every `//llgo:link` declaration (including a method-linking one) is validated only for standard-toolchain (`go build`/`go vet`) compatibility and has no effect on LLGo's generated implementation.
6. A linkname/link declaration combined with an explicit `//llgo:cdecl`/`//llgo:stdcall` annotation on the same declaration is rejected.
7. Conflicts between an implied convention/mangling and any other declaration of the same symbol (explicit attribute, named function type, or another linkname/link declaration) are diagnosed at the source annotation.
8. Calling-convention agreement across definitions, direct/indirect calls, callbacks, and linkname/link-bound symbols, with coverage of the target matrix (Windows/386, Windows/amd64, Windows/arm64, other LLGo-supported C ABI targets) and existing native bindings.
9. Native interoperability tests on the relevant platforms, together with target-specific IR and assembly checks confirming correct symbol mangling and the selected convention's argument/result and stack-cleanup rules, for explicit attributes, `C.`/`stdcall.` linkname forms, and method-linking `//llgo:link`.
