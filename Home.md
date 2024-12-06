F-Mesh is a Go-based framework inspired by Flow-Based Programming (FBP) that enables the creation of data flow networks using interconnected components, each processing signals. Components may have multiple input and output called "ports" linked via type-agnostic pipes.

# Why

Creating F-Mesh was driven by a desire to simulate the complex mechanics of an elevator state machine, down to each LED and button, reflecting the intricate interactions and precise states that govern a real-world system. This project envisions a space where every component—each floor button, directional indicator, and door mechanism—can interact dynamically, offering a realistic and modular approach to handling such interconnected states. Through F-Mesh, the goal is to enable robust, flexible simulations of complex systems with ease and clarity.

# Release naming convention

F-Mesh releases are named after 17 historical capitals of Armenia, honouring the ancient cities that played foundational roles in Armenian history. This tradition highlights the project's growth with each version, paralleling Armenia's own historical progression.

# Installation

```
go get github.com/hovsep/fmesh
```

# Dependencies

Latest release has exactly one dependency used only for unit tests:

```
github.com/stretchr/testify
```

# API reference
* [FMesh](https://pkg.go.dev/github.com/hovsep/fmesh)
* [Component](https://pkg.go.dev/github.com/hovsep/fmesh/component)
* [Port](https://pkg.go.dev/github.com/hovsep/fmesh/port)
* [Signal](https://pkg.go.dev/github.com/hovsep/fmesh/signal)
* [Export](https://pkg.go.dev/github.com/hovsep/fmesh/export)
* [Common](https://pkg.go.dev/github.com/hovsep/fmesh/common)