F-Mesh (aka FMesh or fmesh) is a Golang framework inspired by FBP (Flow-Based Programming) that enables the creation of data flow networks using interconnected components, each processing signals. Components may have multiple inputs and outputs called "ports" linked via type-agnostic pipes.

F-Mesh provides powerful extension mechanisms including hooks (for observability and custom logic at key execution points), labels and scalars (for metadata and filtering via the `meta` package), and collections/groups (for working with multiple entities).

# Installation

```
go get github.com/hovsep/fmesh
```

# Release naming and versioning conventions

F-Mesh releases are named after 17 historical capitals of Armenia, honouring the ancient cities that played foundational roles in Armenian history. This tradition highlights the project's growth with each version, paralleling Armenia's own historical progression.

F-Mesh follows semantic versioning. See [releases page](https://github.com/hovsep/fmesh/releases) for the latest version and changelog.

# API reference
* [FMesh](https://pkg.go.dev/github.com/hovsep/fmesh)
* [Component](https://pkg.go.dev/github.com/hovsep/fmesh/component)
* [Port](https://pkg.go.dev/github.com/hovsep/fmesh/port)
* [Signal](https://pkg.go.dev/github.com/hovsep/fmesh/signal)
* [Meta (labels & scalars)](https://pkg.go.dev/github.com/hovsep/fmesh/meta)
* [Hook](https://pkg.go.dev/github.com/hovsep/fmesh/hook)
* [Cycle](https://pkg.go.dev/github.com/hovsep/fmesh/cycle)
