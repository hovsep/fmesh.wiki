F-Mesh (aka FMesh or fmesh) is a Golang framework inspired by FBP (Flow-Based Programming) that enables the creation of data flow networks using interconnected components, each processing signals. Components may have multiple inputs and outputs called "ports" linked via type-agnostic pipes.

# Installation

```
go get github.com/hovsep/fmesh
```

# Release naming and versioning conventions

F-Mesh releases are named after 17 historical capitals of Armenia, honouring the ancient cities that played foundational roles in Armenian history. This tradition highlights the project's growth with each version, paralleling Armenia's own historical progression.

F-Mesh is under active development, so all released versions use the v0.x.y convention. Whenever a release introduces incompatible changes, its tag description will include the label BREAKING to signal that import paths or APIs have changed and consumers must update accordingly.

# API reference
* [FMesh](https://pkg.go.dev/github.com/hovsep/fmesh)
* [Component](https://pkg.go.dev/github.com/hovsep/fmesh/component)
* [Port](https://pkg.go.dev/github.com/hovsep/fmesh/port)
* [Signal](https://pkg.go.dev/github.com/hovsep/fmesh/signal)
* [Export](https://pkg.go.dev/github.com/hovsep/fmesh/export)
* [Common](https://pkg.go.dev/github.com/hovsep/fmesh/common)