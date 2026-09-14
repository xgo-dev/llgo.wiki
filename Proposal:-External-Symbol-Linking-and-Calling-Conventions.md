Define `//go:linkname` and `//llgo:link` as the mechanisms that bind a Go declaration to an external native symbol, specify the syntax and validation rules for both directives, and define how the linked symbol's name implies a calling convention that must agree with any calling-convention attribute on the declaration.

## Background and goals

Native bindings need a way to say "this Go declaration is implemented by that external symbol." `//go:linkname` already does this for the Go toolchain in a limited, package-internal way; LLGo needs the same capability generalized to its native-compilation model, plus a way to know — from the binding itself — which calling convention a linked declaration uses, since that information is not otherwise present in Go source.

This proposal aims to:

- Give `//go:linkname` and `//llgo:link` a complete, precise specification: what they accept, what they attach to, and what must match between the Go declaration and the target symbol.
- Define the symbol name forms (`C.<symbol>`, `stdcall.<symbol>`, and the plain form) and the calling convention each implies.
- Establish the relationship between a linked declaration's implied convention and the explicit `//llgo:cdecl` / `//llgo:stdcall` attributes used elsewhere, so the two never need to be written on the same declaration.
- Preserve linkage and convention meaning across imports, generic instantiation, and cached builds, consistent with how other `//llgo:` attributes are preserved.

## `//go:linkname`

`//go:linkname localname [importpath.name]` is the existing Go compiler directive that binds a local Go declaration to another symbol by name, bypassing normal Go visibility and typechecking of the reference. LLGo accepts it on:

- A function declaration with no body, in which case the declaration is implemented by the named symbol.
- A function declaration with a body, in which case the directive additionally exposes the declaration's own compiled symbol under the given name for others to link against.

The directive requires no additional `//llgo:` annotation to take effect; it is recognized as-is, matching upstream Go semantics, so that existing `//go:linkname` bindings in a package continue to work unmodified under LLGo.

## `//llgo:link`

`//llgo:link` is LLGo's own linking directive, used where a binding needs to name a native symbol directly rather than another Go declaration:

```go
//llgo:link Fatal C.abort
func Fatal()

//llgo:link SetWindowPos stdcall.SetWindowPos
func SetWindowPos(hwnd uintptr, x, y, cx, cy int32, flags uint32) bool
```

`//llgo:link localname target` attaches to a named function or method declaration with no body and states that calls to `localname` are calls to the native symbol `target`. Unlike `//go:linkname`, the target is always a native symbol name, not a Go-importpath-qualified name, and the annotation is a single `//llgo:` line rather than a two-token compiler directive. `//llgo:link` and `//go:linkname` are otherwise handled uniformly wherever this proposal refers to "linkname declarations": both bind a declaration to an external symbol, and both are subject to the same signature-, visibility-, and convention-agreement rules below.

A declaration carries at most one of `//go:linkname` or `//llgo:link`.

## Symbol name forms and implied calling convention

The target symbol name in a `//go:linkname` or `//llgo:link` declaration is parsed for a recognized prefix, and that prefix implies a calling convention for the declaration:

| Symbol name form | Implied convention |
| --- | --- |
| `C.<symbol>` | `cdecl` |
| `stdcall.<symbol>` | `stdcall` |
| Any other form | No implied convention from the name; the declaration must not require one, or must state one another way permitted by this proposal. |

Because the convention is already implied by the symbol name in the `C.` and `stdcall.` forms, a `//go:linkname` / `//llgo:link` declaration does **not** also carry an explicit `//llgo:cdecl` or `//llgo:stdcall` annotation — the two mechanisms are never layered on the same declaration. This keeps a single, unambiguous source of the convention for any given declaration: an explicit `//llgo:cdecl`/`//llgo:stdcall` line for ordinary native declarations and named function types, or the linkname/link symbol form for linked declarations.

## Interaction with function attributes and function types

A linked declaration is otherwise an ordinary function declaration for the purposes of the rest of the attribute system:

- Function attributes such as `noreturn` and `cold`, and parameter/result attributes such as `nonnull` or `range`, may be written on a `//go:linkname`/`//llgo:link` declaration and carry their usual meaning.
- If the declaration's signature includes a function-typed parameter or result, that function type's own calling convention (from its own `//llgo:cdecl`/`//llgo:stdcall` annotation, if a named type, or from context) must agree with the convention implied by the linked symbol's name.
- Where a linked declaration is later referenced as a value of a named native function type, the named type's declared convention must match the symbol-implied convention; a mismatch is a conflicting-declaration error.

Native function types continue to represent function pointers; supported conversions and callback adaptation preserve the selected ABI, and conversions that would require an unsupported way to carry captured Go state are diagnosed, whether the function value originates from an explicit `cdecl`/`stdcall` declaration or from a linked declaration.

## Calling convention reference (`cdecl` / `stdcall`)

For declarations that state their convention directly rather than through a linked symbol name, `cdecl` and `stdcall` are function attributes, written with no selector, applying to a function declaration or a named function type as a whole:

| Attribute | Applicable object | Meaning |
| --- | --- | --- |
| `cdecl` | Function declaration / named function type | Use the target platform's native C calling convention. |
| `stdcall` | Function declaration / named function type | Use the Windows calling convention shown in the table below. |

`cdecl` and `stdcall` are mutually exclusive on a single declaration, since a declaration selects exactly one calling convention. Native definitions use concrete, fixed-arity signatures supported by the selected ABI; C variadic binding support remains available through `cdecl`, and `stdcall` requires a fixed-arity signature.

| Target | `cdecl` | `stdcall` |
| --- | --- | --- |
| Windows/386 | Native C ABI; caller cleans up stack arguments. | x86 stdcall; callee cleans up stack arguments. |
| Windows/amd64 and Windows/arm64 | Platform native C ABI. | The same platform native C ABI. |
| Other targets supported by LLGo's C ABI | Target native C ABI. | Report an unsupported-target error. |

These Windows rules follow the platform's [cdecl](https://learn.microsoft.com/en-us/cpp/cpp/cdecl?view=msvc-170) and [stdcall](https://learn.microsoft.com/en-us/cpp/cpp/stdcall?view=msvc-170) conventions. This table applies identically whether the convention comes from an explicit attribute or is implied by a linked symbol's name — the two are different sources for the same piece of information, never combined on one declaration.

## Validation and compatibility

Definitions, declarations, direct calls, indirect calls, and callbacks must agree on the calling convention, regardless of whether that convention was stated explicitly or implied by a linkname/link symbol. Symbol visibility and names continue to be determined by export and linkname declarations; calling-convention attributes must agree with those declarations, including the `C.` and `stdcall.` linkname conventions.

Known declarations of the same function, including those connected by `//go:linkname` or `//llgo:link`, must agree: on signature, on visibility, and on calling convention (explicit or implied). A mismatch between an implied convention and any other declaration of the same symbol — an explicit attribute, a named function type it is assigned to, or another linkname/link declaration of the same target — is reported as a conflicting-declaration error at the source annotation.

Existing `llgo:type C` and `llgo:type stdcall` function-type annotations remain compatible with `llgo:cdecl` and `llgo:stdcall`; non-function uses of `llgo:type C` retain their C representation meaning. Existing Go directives, export declarations, and `//go:linkname` behavior outside of LLGo's extensions remain compatible. Generic attributes are validated against concrete types, and cached builds must reflect changes to linkname targets or convention annotations.

## ABI implementation

| Attribute | Direct matching LLVM value | Packing, splitting or indirect passing |
| --- | --- | --- |
| `cdecl` / `stdcall` | Select the declared or symbol-implied calling convention. | Apply its argument and result rules consistently to definitions and all calls, including calls through a linkname/link-bound symbol. |

An ABI can pass values directly, pack or split them into registers, or pass an argument-copy address, including LLVM byval; results can also be written into caller-provided storage through sret. The selected calling convention determines these rules, applied consistently whether the call target is a direct definition, an indirect call through a function pointer, a callback, or a `//go:linkname`/`//llgo:link` symbol. Compiler-added GC and scheduling operations must also be accounted for consistently across all of these; required operations that cannot be reconciled with the convention produce a diagnostic.

## Acceptance criteria

1. `//go:linkname` is accepted with upstream-compatible semantics, on both bodyless (implemented-elsewhere) and bodied (exposed-symbol) declarations.
2. `//llgo:link localname target` is accepted on bodyless function and method declarations, binding to a native symbol name.
3. Symbol name forms `C.<symbol>` and `stdcall.<symbol>` are parsed correctly and imply `cdecl`/`stdcall` respectively; other forms imply no convention.
4. A linkname/link declaration combined with an explicit `//llgo:cdecl`/`//llgo:stdcall` annotation on the same declaration is rejected.
5. Conflicts between a symbol-implied convention and any other declaration of the same symbol (explicit attribute, named function type, or another linkname/link declaration) are diagnosed at the source annotation.
6. Function-typed parameters and results of a linked declaration correctly inherit and check against the implied convention, including rejection of conversions requiring unsupported captured-state representations.
7. Calling-convention agreement across definitions, direct/indirect calls, callbacks, and linkname/link-bound symbols, with coverage of the target matrix (Windows/386, Windows/amd64, Windows/arm64, other LLGo-supported C ABI targets) and existing native bindings.
8. Native interoperability tests on the relevant platforms, together with target-specific IR and assembly checks confirming the selected convention's argument/result and stack-cleanup rules for both explicitly annotated and linkname/link-implied declarations.
