Introduce `//llgo:` source annotations to describe function properties, parameter and result guarantees, and native calling conventions in Go source code. Ordinary packages and the LLGo runtime use the same mechanism. Attributes describe the Go declaration consistently across targets, regardless of how the ABI passes arguments or returns results.

## Background and goals

The runtime work in [#2510](https://github.com/xgo-dev/llgo/pull/2510) identified properties that implementations already guarantee but that callers cannot always use for optimization. Examples include a checked pointer being non-nil on normal return, a copy helper returning its destination, and map lengths being nonnegative.

Placing this information next to a declaration makes it available to ordinary packages and to callers compiled separately. A common annotation syntax also gives native function declarations and function types a direct way to specify their calling convention.

This proposal aims to:

- Provide attributes with explicit meanings, applicable types and validation rules.
- Use one `//llgo:` syntax for function properties and calling conventions.
- Preserve attribute meanings across ABI conversion, imports, generic instantiation and cached builds.
- Express runtime properties through the same source annotations available to ordinary packages.

Attributes apply to named function and method declarations, including external declarations, and split into two groups: **function attributes**, written with no selector, and **parameter and result attributes**, written with a `param`, `result`, or `receiver` selector.

## Function attributes

These attributes take no selector — they describe the call as a whole, not a specific parameter or result. Each attribute below is independent and is written on its own `//llgo:` line; a declaration may combine several of them (`cdecl` and `stdcall` are the one pair that's mutually exclusive, since a declaration selects exactly one calling convention).

### Memory

`memory(...)` restricts the whole call and its callees' access through input pointers, to globals and to external state. Local variables and ABI copies are accounted for separately.

The modes are none/read/write/readwrite:

- `memory(none)`: no access through input pointers, to globals or to external state.
- `memory(read)`: reads are allowed, writes are not.
- `memory(args: read)`: only reads through input-derived pointers are allowed.
- `memory(args: readwrite, other: read)`: input-derived accesses may read or write; other accesses may only read.

A default mode applies to both args and other; an explicit location overrides it. Without a default, unspecified locations are none.

The classification follows how an access obtains its pointer. Access through a global is other even if the pointer equals an input. A pointer loaded from input-addressed memory is not automatically part of args.

Clocks, entropy, I/O and volatile/device observations require `other: readwrite`. Ordinary global reads require `other: read`.

```go
//llgo:memory(none)
func Add(a, b int) int {
    return a + b
}
```

`Add` touches no memory at all — both parameters are passed by value, so there is nothing to read or write through a pointer. A more elaborate example combining `memory` with a per-parameter `access` restriction is given under Pointer parameter attributes below.

### Noreturn

`noreturn` states that the function never returns normally; it may panic or run indefinitely.

```go
//llgo:noreturn
func Fatal(msg string) {
    panic(msg)
}
```

Callers and the optimizer can treat any code path after a call to `Fatal` as unreachable.

### Cold

`cold` is an optimization hint: calls to the function are expected to be uncommon, so the compiler may deprioritize the call path for size or speed.

```go
//llgo:cold
func logRareEvent(err error) {
    ...
}
```

### Calling convention

`cdecl` and `stdcall` take no arguments and apply to a function declaration or a named function *type* as a whole, selecting the ABI used for arguments, results, and stack cleanup.

```go
//llgo:cdecl
type Compare func(a, b *int32) int32

//llgo:stdcall
type WindowProc func(hwnd uintptr, message uint32, wparam, lparam uintptr) uintptr
```

`cdecl` and `stdcall` are each written on their own line and cannot be merged onto the same `//llgo:` line as another attribute. To combine a calling convention with another function attribute, write two separate lines:

```go
//llgo:cdecl
//llgo:memory(args: read)
//go:linkname NativeCompare C.native_compare
func NativeCompare(a, b *int32) int32
```

> **Note:** `//go:linkname` (and the analogous `//llgo:link`) already implies a calling convention through the linked symbol's name — `C.native_compare` implies `cdecl`, and a name of the form `stdcall.<symbol>` implies `stdcall`. How that implicit convention relates to an explicit `//llgo:cdecl` / `//llgo:stdcall` annotation on the same declaration (e.g. whether one is required, or how a conflict is diagnosed) is left to a separate, forthcoming proposal on `//go:linkname` and `//llgo:link`.

A function declaration or named function type selects one convention. On a named function type, the annotation specifies the convention used by calls through that type.

| Attribute | Applicable object | Meaning |
| --- | --- | --- |
| `cdecl` | Function declaration / named function type | Use the target platform's native C calling convention. |
| `stdcall` | Function declaration / named function type | Use the Windows calling convention shown in the target table below. |

Native definitions use concrete, fixed-arity signatures supported by the selected ABI. C variadic binding support remains available through `cdecl`; `stdcall` requires a fixed-arity signature.

`cdecl` selects the target's native C ABI, including argument and result representation.

| Target | `cdecl` | `stdcall` |
| --- | --- | --- |
| Windows/386 | Native C ABI; caller cleans up stack arguments. | x86 stdcall; callee cleans up stack arguments. |
| Windows/amd64 and Windows/arm64 | Platform native C ABI. | The same platform native C ABI. |
| Other targets supported by LLGo's C ABI | Target native C ABI. | Report an unsupported-target error. |

These Windows rules follow the platform's [cdecl](https://learn.microsoft.com/en-us/cpp/cpp/cdecl?view=msvc-170) and [stdcall](https://learn.microsoft.com/en-us/cpp/cpp/stdcall?view=msvc-170) conventions.

Definitions, declarations, direct calls, indirect calls and callbacks must agree on the calling convention. A named native function type carries that convention across package boundaries and into calls through a function pointer.

Native function types represent function pointers. Supported conversions and callback adaptation preserve the selected ABI. Callback state is supplied through an explicit context argument where the native API provides one. Conversions that require an unsupported way to carry captured Go state are diagnosed.

Symbol visibility and names continue to be determined by export and linkname declarations. Calling-convention attributes must agree with those declarations, including `C.` and `stdcall.` linkname conventions. Other attributes retain their meanings and source parameter/result numbering under either convention.

## Parameter and result attributes

These attributes use a `param`, `result`, or `receiver` selector to identify the single parameter, result, or receiver they describe:

```go
//llgo:result(out) nonnull sameas(p)
//llgo:result(count) range(0, 64)
func Make(p *int, n uint32) (out *int, count uint32) {
    if p == nil {
        panic("nil pointer")
    }
    return p, n & 63
}
```

On normal return, out is non-nil and equals the entry value of p, and count is below 64. Calling Make(nil, n) still panics.

Multiple attributes on a line are separated by whitespace. Multiple annotation lines are combined independently of order. Both the compact `//llgo:` and spaced `// llgo:` forms are accepted.

| Selector | Meaning |
| --- | --- |
| `param(name)` / `param(index)` | A parameter in the Go signature. |
| `result(name)` / `result(index)` | One result in the Go signature. |
| `receiver` | The method's receiving parameter, using the same attributes as a parameter selector. |

**Indexing.** `index` is **0-based**: index `0` is the first source parameter or result, index `1` is the second, and so on. Indices count declared parameters/results in source order, including unnamed ones and those named `_`. ABI changes (packing, splitting, indirect passing, sret, etc.) never renumber parameters or results — `param(i)` and `result(i)` always refer back to the corresponding whole Go value.

**Single-result shorthand.** When a function declares exactly one result, `result` may be written with no selector at all — `//llgo:result` — as shorthand for `result(0)`:

```go
//llgo:result nonnull
func Lookup(key string) *Entry {
    ...
}
```

This shorthand is only valid when the function has exactly one result; functions with two or more results must select each one explicitly with `result(name)` or `result(index)`.

Parameter and result attributes split into two kinds: value attributes, which state a fact about the value itself, and pointer parameter attributes, which state an access or lifetime rule and interact with the function attribute `memory`.

### Value attributes

| Attribute | Applicable object | Meaning |
| --- | --- | --- |
| `nonnull` | Pointer parameter/result | The pointer is not nil. Valid dereferencing still depends on the referenced memory. |
| `range(lo, hi)` | Integer parameter/result | `lo <= value && value < hi`, using integer-literal bounds and a nonempty, non-wrapping interval within the Go type's domain. |
| `nonnegative` | Integer parameter/result | `value >= 0`. The width of int follows the target. On unsigned integers this adds no restriction. |
| `sameas(name)` / `sameas(receiver)` | Pointer/integer result | The result equals the selected input's entry value. Integer types must match; pointer conversions must preserve the pointer. |

Parameter value attributes apply to entry values. Result attributes hold after normal return, including changes made by deferred functions.

### Pointer parameter attributes

| Attribute | Applicable object | Meaning |
| --- | --- | --- |
| `access(none/read/write/readwrite)` | Pointer parameter | Allows no reads/writes, reads, writes, or both through this particular pointer and pointers derived from it. |
| `capture(none)` | Pointer parameter | The pointer or its address is never saved anywhere visible outside the call, even temporarily or through a result. |
| `capture(results)` | Pointer parameter | Allows saving the pointer only through returned values, including within a returned struct. |
| `capture(any)` | Pointer parameter | Allows unrestricted saving of the pointer. |
| `noalias` | Pointer parameter | During the call, memory accessed through this pointer that is modified by any means must be accessed only through this pointer or pointers derived from it. Shared reads of unmodified memory remain allowed. |

`memory`, `access`, `capture` and `noalias` cover the whole call, including functions it calls.

`memory` and `access` apply together: `memory` limits the whole call, while `access` limits the accesses through a selected pointer parameter. An access must satisfy both. For example:

```go
//llgo:memory(args: readwrite)
//llgo:param(dst) access(write)
//llgo:param(src) access(read)
func CopyOne(dst, src *int) {
    *dst = *src
}
```

The function may read through src and write through dst; its memory attribute excludes global and other-memory accesses. Overlap remains permitted. `access(read)` alone would allow the function to write through other parameters or to globals. Conversely, `memory(read)` would prohibit writes even with `param(dst) access(write)`: the latter grants no exception to the function-wide restriction.

The `noalias` rule follows [LLVM's pointer-parameter semantics](https://releases.llvm.org/22.1.0/docs/LangRef.html#parameter-attributes). For `param(p) noalias`, independent accesses through another parameter or a global violate the promise when they access modified memory also accessed through p. The rule concerns accessed memory, rather than pointer-address inequality alone, and lasts for this call. Nullability and saving the pointer are described separately by `nonnull` and `capture`.

## Validity and combinations

Value and behavior attributes are programmer promises. LLGo checks syntax, types and known conflicts; it relies on the author for properties of an arbitrary implementation. Incorrect promises can cause incorrect optimization. The annotations themselves generate no runtime checks.

Attributes compose according to their individual meanings. In particular, `range` and `nonnegative` apply their intersection, which must be nonempty. `access` restricts reads/writes, `capture` restricts saving a pointer, and `noalias` restricts independent accesses to modified memory. These are separate guarantees. A function that permits overlapping copies must retain valid overlapping calls.

## ABI implementation

An ABI can pass values directly, pack or split them into registers, or pass an argument-copy address, including LLVM byval. Results can also be written into caller-provided storage through sret. In every case, `param(i)` and `result(i)` refer to the corresponding whole Go values.

`llvm.assume(condition)` communicates a guaranteed condition to LLVM without adding a runtime check.

### Function attributes

| Attribute | Direct matching LLVM value | Packing, splitting or indirect passing |
| --- | --- | --- |
| `noreturn` | LLVM noreturn. | Preserve it on the generated function that never returns normally. |
| `cold` | LLVM cold. | Preserve the hint independently of value representation. |
| `cdecl` / `stdcall` | Select the declared calling convention. | Apply its argument and result rules consistently to definitions and all calls. |

Memory-related qualifiers require the following adjustments:

| Attribute | LLVM implementation | ABI adjustments |
| --- | --- | --- |
| `memory` | Corresponding LLVM memory attribute. | Include indirect argument reads and sret writes. Allow corresponding other-memory accesses when pointers inside an aggregate cannot be classified as LLVM argument memory. |

For a source `memory(none)` function, ABI copies alone may require:

| ABI operation | LLVM memory attribute |
| --- | --- |
| Direct values or register packing | `memory(none)` |
| Read an indirect argument copy | `memory(argmem: read)` |
| Write result storage | `memory(argmem: write)` |
| Both | `memory(argmem: readwrite)` |

### Parameter and result attributes

| Attribute | Direct matching LLVM value | Packing, splitting or indirect passing |
| --- | --- | --- |
| `nonnull` | LLVM nonnull and a non-null assumption. | Recover the selected Go pointer and apply the non-null condition to that value. |
| `range` / `nonnegative` | LLVM range and the corresponding integer condition. | Recover the selected integer at its Go width and apply the condition to it. |
| `sameas` | LLVM returned when suitable; result uses can reuse the entry input value. | Reads of the selected Go result can reuse the entry input value after the call; other results retain their actual values. |

Parameter value assumptions belong at entry; result assumptions belong on the normal return path. `sameas` uses the entry input value even if memory supplying that value changes during the call.

Pointer parameter attributes require the following adjustments:

| Attribute | LLVM implementation | ABI adjustments |
| --- | --- | --- |
| `noalias` | LLVM parameter noalias. | Preserve it on the corresponding pointer parameter when other arguments or results change. |
| `access` | LLVM parameter readnone/readonly/writeonly; readwrite is unrestricted. | Preserve the restriction on the corresponding pointer parameter. |
| `capture(none)` | LLVM captures(none). | Preserve it on the corresponding pointer parameter. |
| `capture(results)` | LLVM return-only capture. | Allow capture through memory when sret implements the source return. |
| `capture(any)` | Unrestricted capture. | Retain unrestricted capture. |

A pointer's attributes describe that pointer, including when it is stored inside ABI transfer storage. The transfer-storage address represents a different value. Where an ABI representation prevents LLVM from expressing a restriction precisely, use weaker LLVM restrictions and retain correct program behavior.

Compiler-added GC and scheduling operations must also be accounted for consistently in definitions and imported declarations. Required operations that cannot be reconciled with retained restrictions produce a diagnostic.

## Validation and compatibility

The compiler reports invalid attributes, selectors, types, arguments, bounds and conflicting declarations at the source annotation. Identical repeated annotations may be combined. Results must be independent of annotation order and package loading order.

Definitions and imported declarations share applicable attributes. Known declarations of the same function, including those connected by `go:linkname`, must agree. Generic attributes are validated against concrete types. Cached builds must reflect annotation changes.

A call may use a known callee's value and behavior guarantees. Calls through a named native function type use that type's calling convention.

Existing `llgo:type C` and `llgo:type stdcall` function-type annotations remain compatible with `llgo:cdecl` and `llgo:stdcall`. Non-function uses of `llgo:type C` retain their C representation meaning. Existing Go directives, export declarations and linkname behavior remain compatible.

## Implementation and acceptance

Implementation comprises declaration parsing and validation, propagation across packages and caches, ABI handling, and migration of applicable runtime properties to source annotations. Related implementation work is tracked in [PR #2572](https://github.com/xgo-dev/llgo/pull/2572).

Acceptance requires:

1. Syntax, type and conflict checks for the supported declaration and attribute combinations.
2. Consistent behavior across definitions, imports, methods, generic instances, linkname declarations and cached builds.
3. Correct optimization across direct, packed, split and indirect arguments/results, including multiple Go results.
4. Preservation of nil-triggered panic, results after defer, valid overlapping copies and reads separated by relevant writes.
5. `noalias` optimization on valid calls, acceptance of shared reads of unmodified memory, and correct parameter mapping after ABI conversion.
6. Calling-convention agreement across definitions, direct/indirect calls and callbacks, with coverage of the target matrix and existing native bindings.
7. Runtime tests in the applicable GC modes and native interoperability tests on the relevant platforms, together with target-specific IR and assembly checks.
