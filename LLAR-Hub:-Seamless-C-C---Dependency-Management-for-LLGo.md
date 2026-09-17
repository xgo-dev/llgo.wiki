## Design Proposal

## 1. Vision

A Go developer using LLGo to depend on a C/C++ open-source project should never have to leave the Go toolchain's mental model. Fetching a dependency should still mean `go get`; building should still mean `llgo build`/`install`/`test`. No separate, manually-invoked step should be required to obtain the native binaries a dependency needs. Concretely, the target experience is:

```
go get llar.io/zlib
llgo build      # or: llgo install / llgo test
```

That's it — from the developer's point of view, `llar.io/zlib` behaves like any other Go module.

This document specifies the capabilities each component needs to provide to support that experience, and how those capabilities compose. It does not distinguish what is already built from what remains to be built; it describes the target design purely at the level of what each piece is responsible for.

## 2. Component Responsibilities

Four components divide the responsibility:

1. **`llgo` — native call interop.** Lets Go code reference a C/C++ function directly, via `//go:linkname` or `//llgo:link`, and, at build/link time, drives resolution of whatever native artifacts that code depends on.
2. **`llar` — the native formula and install mechanism.** Defines a *formula* format, built on the XGo Class Framework, describing how to obtain and lay out a C/C++ project's distribution package (`bin` + `lib` + `include`). `llar install <identifier>` fetches that package for a given project identifier.
3. **`llcppg` — Go binding generation.** Given a C/C++ project's `include` headers, generates a corresponding Go package. That package is self-contained — it does not depend on the original headers at build time — with one exception: inline functions. Simple inline functions are translated directly into Go; complex ones are wrapped by a generated C shim under a `_wrap` directory, in which case the headers that shim needs travel with the Go package itself (under `include` or `_wrap/include`; the exact convention is a detail orthogonal to this proposal).
4. **The `llarhub` index — project naming and registration.** A registry, described in §3–4, that assigns each supported C/C++ project a canonical short name and coordinates where its formula, its llcppg configuration, and its generated Go package live.

## 3. Naming Model

Each supported project has exactly one **canonical identifier**, its short name `proj`, and exactly one user-facing Go import path derived from it:

- **`llar.io/proj`** is the only path a developer ever writes — in `go get`, in `import`, in `llar install`. This is the project's identity within the Go ecosystem, where a single unique package path per project is the expected convention.
- **`github.com/llarhub/proj`** is the *physical hosting location* of the generated Go package behind that identity. It is where `go get` actually fetches source from, but it is an implementation detail: developers are not expected to reference it directly, the same way a Go developer isn't expected to know or care which physical host a vanity import path redirects to.

Put differently: `llar.io/proj` is the interface; `github.com/llarhub/proj` is where that interface happens to be implemented today. Nothing in the developer-facing workflow should depend on the latter.

(A project can also be *installed* by its original source identifier — `user/repo`, `domain/repo`, or `domain/user/repo` — via `llar install`, since `llar` as a general-purpose formula hub is not specific to Go or to `llarhub`. But for the `go get` / `llgo build` workflow this proposal targets, `llar.io/proj` is the only identifier that matters.)

## 4. Onboarding a New C/C++ Project

Before a project can be depended on as `llar.io/proj`, someone has to register it. This section specifies that process.

### 4.1 Submission

A maintainer (of the C/C++ project, or anyone wishing to add support for it) opens a PR against **`github.com/llarhub/.index`**. The index is organized with the project's short name as the top-level directory — `proj/` — which is an adjustment from the index's earlier directory layout, where the short name was not the first-level key. Each such directory carries:

1. **Source address** — the project's origin, in one of the three forms `user/repo`, `domain/user/repo`, or `domain/repo`.
2. **Short name** — `proj`, doubling as the directory name itself.
3. **llar formula(s)** — one or more formulas describing how to build/fetch the project's native distribution, using the existing llar formula semantics as-is. Different versions of the project may require different formulas.
4. **llcppg configuration** — whatever configuration `llcppg` needs to generate the project's Go package from its headers.
5. **Metadata** (optional but encouraged) — a description, homepage/website link, and any other information useful to someone browsing or evaluating the project.

### 4.2 Automated provisioning after merge

Once a PR is merged, a bot (**cibot**) watches `.index` for newly added projects. For each new `proj` it finds, cibot:

1. Creates the corresponding **`github.com/llarhub/proj`** repository.
2. Builds and publishes an initial set of Go package versions into it, by running `llcppg` against the registered source using the submitted configuration and formula(s).

From that point on, `llar.io/proj` resolves to `github.com/llarhub/proj`, and the project becomes `go get`-able like any other dependency described in §5.

This gives the overall system a clean separation: **registration** (a reviewed, human-in-the-loop PR to `.index`) is decoupled from **provisioning** (an automated, repeatable step performed by cibot), so that adding support for a new library is a one-time, auditable act rather than an ad hoc manual process.

## 5. The Dependency, Split in Two

`llar.io/zlib` is not one dependency — it is two layered together, and each has a natural owner:

| Layer | What it is | Resolved by |
|---|---|---|
| Go binding package | Pure Go source generated by `llcppg`, physically hosted at `github.com/llarhub/zlib` | `go get`, via ordinary Go module resolution |
| Native distribution | Platform-specific `bin` + `lib` (`include` not needed at this stage) | `llar install llar.io/zlib` |

The workflow in §6 does not change *how* either layer is resolved — it changes *when* the second layer's resolution is triggered, and by whom.

## 6. Proposed Workflow

### 6.1 `go get llar.io/zlib` — unchanged, Go-native

`go get` resolves `llar.io/zlib` to its physical location, `github.com/llarhub/zlib`, and downloads the Go package from there, exactly as it would any other Go module. No llgo- or llar-specific logic is involved at this stage.

### 6.2 `llgo build`/`install`/`test` — link-time native resolution

When the build reaches the link stage and `llgo` determines that the binary depends on `llar.io/zlib`, it transparently runs, on the developer's behalf:

```
llar install llar.io/zlib
```

Because this happens at *link* time, and because the `llcppg`-generated package is already self-contained, only `bin` + `lib` need to be fetched here — `include` is deliberately skipped (the one exception, `_wrap`-related headers, ships with the Go package itself, per §2).

From the developer's perspective this step is invisible: `llgo build` simply works, without any prior manual `llar install`.

## 7. Design Considerations

### 7.1 Triggering signal

`llgo` needs a reliable way to tell, from the Go module graph, that a given import is llar-backed. Two candidate signals:

- **Path convention** — treat any import resolving through `llar.io/...` as llar-backed.
- **In-package marker** — have `llcppg` embed metadata (e.g. the corresponding short name `proj`) inside the generated package, which `llgo` reads at build time.

The marker-based approach is more robust: it ties the trigger to the artifact itself rather than to a naming convention, and does not assume every native dependency is necessarily surfaced through `llar.io`.

### 7.2 Artifact placement and versioning

The automatic `llar install` needs a deterministic, cacheable install location, conceptually similar to the Go module cache, so that:

- the link step can locate `lib` unambiguously;
- the native distribution version fetched stays pinned to the Go module version `go get` resolved, extending `go.sum`-style reproducibility to the native side;
- multiple projects depending on the same `llar.io/zlib` version can share one cached copy.

### 7.3 Failure diagnostics

Because `llar install` is invoked implicitly, its failures (network errors, missing formula, unsupported platform) must surface through `llgo build`/`install`/`test` clearly enough that the developer understands the failure is on the native-dependency side, and which project/version is at fault.

### 7.4 Platform matrix

`bin`/`lib` artifacts are platform- and architecture-specific; the implicit install step must resolve the correct artifact for the host (or cross-compilation target) without manual input in the common case.

## 8. Summary

Four components, each with a narrow responsibility, compose into one seamless workflow:

- **`llarhub` index** turns a reviewed PR into a registered project, and cibot turns a registered project into a `go get`-able Go package.
- **`llar.io/proj`** gives that project one canonical, Go-idiomatic identity, independent of where it happens to be physically hosted.
- **`go get`** resolves the Go binding layer exactly as it always has.
- **`llgo`**, at link time, resolves the native distribution layer by delegating to `llar install`, scoped to just `bin` + `lib`.

The result, from the developer's chair, is indistinguishable from depending on any ordinary Go module:

```
go get llar.io/zlib
llgo build
```
