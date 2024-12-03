Having a mesh with only one component does not make much sense, but what makes sense is connecting multiple components together with pipes. When connected, components can exchange signals and break down a complex problem to tiny small steps. This concept is not new, same idea is used in OOP or functional programming, but we think FMesh does it in a much simpler and more transparent way.

Pipes are very dumb, they just connect two ports. Even the term ***pipe*** is a pure abstraction, there is no such thing in the source code, pipes are modelled as a group of outbound [ports](https://github.com/hovsep/fmesh/blob/main/port/port.go#L21).
A pipe always connects exactly one output port to exactly one input port (we tried to implement any to any pipes, but it turned out a horrible idea). But it does not mean you can not have one to many or many to one connections, we just say that there will be multiple pipes involved.

Let's start with some basic example:

```go
c1.OutputByName("o1").PipeTo(
		c2.InputByName("i1"),
	)
```

The code above says: create a pipe from port ***o1*** of component ***c1*** to port ***i1*** of component ***c2***. So it basically creates a single pipe.
Semantics: all signals that were put to ***o1*** will be moved to ***i1*** in next activation cycle. 

>[!IMPORTANT]
Signals are always copied by reference. FMesh does not phisically copy signals from one port to another, it only moves pointers, so signals are removed from source port and appended to destination port buffer.

To create one to many connection we create multiple pipes from the same source port:

```go
c1.OutputByName("o1").PipeTo(
		c2.InputByName("i1"),
                c3.InputByName("i2"),
                c4.InputByName("i3"),
	)
```

The code above says: create three pipes from ***o1***. Semantics: all signals put on ***o1*** will be copied by reference to all three destination ports.

>[!IMPORTANT]
It is very important to understand that signals are copied by reference, so you must understand what you do. The rule of thumb here is to keep signals immutable and keep components as much as possible as pure functions. Another option is to make a deep copy of the signal when needed, but still, YOU MUST UNDERSTAND HOW POINTERS WORK IN GO.

Many to one connections are created via the same API:

```go
c1.OutputByName("o1").PipeTo(sink.InputByName("i1"))
c2.OutputByName("o1").PipeTo(sink.InputByName("i1"))
c3.OutputByName("o1").PipeTo(sink.InputByName("i1"))
```

The code above says: create three pipes sourced by three different ports in different component and plug all them to ***i1*** of our ***sink*** component. Semantics: all signals will be copied from respective ports and will appear on ***i1***.

You can find similar examples in [this integration test](https://github.com/hovsep/fmesh/blob/main/integration_tests/piping/fan_test.go).

In some cases you may want to create cycled connection when an output port is connected to the same component's input port, that's perfectly fine. As in FP you prefer recursion over loops, in FMesh cycle pipes are the way for components to activate themselves.

Example:

```go
c1.OutputByName("o1").PipeTo(c1.InputByName("i1"))
```

Of course the component will be "re-activated" only if there is at least one signal on any input port, so the component can control how many times it wants to activate and when to stop. [The Fibonacci example](https://github.com/hovsep/fmesh/blob/main/examples/fibonacci/main.go#L40) is all about cycles, go check it out.

That's all about pipes.