F-Mesh (aka FMesh or fmesh) is a Golang framework inspired by FBP (Flow-Based Programming) that enables the creation of data flow networks using interconnected components, each processing signals. Components may have multiple inputs and outputs called "ports" linked via type-agnostic pipes.

F-Mesh provides extension mechanisms including hooks (observability), labels and scalars (metadata), and collections/groups (working with multiple entities).

# Installation

```
go get github.com/hovsep/fmesh
```

# Release naming and versioning conventions

F-Mesh releases are named after 17 historical capitals of Armenia, honouring the ancient cities that played foundational roles in Armenian history. This tradition highlights the project's growth with each version, paralleling Armenia's own historical progression.

F-Mesh follows semantic versioning. See [releases page](https://github.com/hovsep/fmesh/releases) for the latest version and changelog.

# User guide

| Topic | Page |
|-------|------|
| Quick start | [1. Quick start](https://github.com/hovsep/fmesh/wiki/1.-Quick-start) |
| Signals | [2. Signals](https://github.com/hovsep/fmesh/wiki/2.-Signals) |
| Ports | [3. Ports](https://github.com/hovsep/fmesh/wiki/3.-Ports) |
| Pipes | [4. Pipes](https://github.com/hovsep/fmesh/wiki/4.-Pipes) |
| Components | [5. Component](https://github.com/hovsep/fmesh/wiki/5.-Component) |
| Running the mesh | [6. Scheduling rules](https://github.com/hovsep/fmesh/wiki/6.-Scheduling-rules) |
| Export / visualization | [7. Export](https://github.com/hovsep/fmesh/wiki/7.-Export) |
| Configuration & tips | [8. Tips & tricks](https://github.com/hovsep/fmesh/wiki/8.-Tips-&-tricks) |
| Hooks | [9. Hooks](https://github.com/hovsep/fmesh/wiki/9.-Hooks) |
| Labels & scalars | [10. Labels](https://github.com/hovsep/fmesh/wiki/10.-Labels) |
| Collections & groups | [11. Collections and Groups](https://github.com/hovsep/fmesh/wiki/11.-Collections-and-Groups) |

# Internals

Scheduler details, run-time reports, and framework types: [12. Internals](https://github.com/hovsep/fmesh/wiki/12.-Internals)

# API reference (user-facing packages)

* [FMesh](https://pkg.go.dev/github.com/hovsep/fmesh) — mesh, config, hooks
* [Component](https://pkg.go.dev/github.com/hovsep/fmesh/component)
* [Port](https://pkg.go.dev/github.com/hovsep/fmesh/port)
* [Signal](https://pkg.go.dev/github.com/hovsep/fmesh/signal)
* [Meta (labels & scalars)](https://pkg.go.dev/github.com/hovsep/fmesh/meta)

Framework packages (`cycle`, `hook`) are documented under [Internals](https://github.com/hovsep/fmesh/wiki/12.-Internals).

# Examples

[fmesh-examples](https://github.com/hovsep/fmesh-examples) — including [nested meshes](https://github.com/hovsep/fmesh-examples/tree/main/nesting), pipelines, filters, and more.
