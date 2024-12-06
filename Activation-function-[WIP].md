The Activation Function is the heart of every component, defining its core behavior. To design elegant and maintainable systems, always strive to keep your activation functions simple and concise.

All activation functions in F-Mesh share the same signature:
```go
func(inputs *port.Collection, outputs *port.Collection) error
```
This signature ensures a consistent approach to processing signals, where:

*  **inputs**: Represents the collection of input ports.
*  **outputs**: Represents the collection of output ports.
The function returns an error to indicate if the activation encountered any issues.

Both inputs and outputs are of type port.Collection, allowing you to use the same [API](https://pkg.go.dev/github.com/hovsep/fmesh/port) to interact with ports. Typically, you will:

* Read signals from input ports.
* Process these signals.
* Write results as signals to output ports.

This pattern resembles the concept of pure functions in functional programming, promoting clean and predictable behavior.
Example: Summing Input Signals

Here’s a straightforward activation function that demonstrates how to use input and output ports:

```go
func(inputs *port.Collection, outputs *port.Collection) error {
    sum := 0

    // Access all signals from input port "i1"
    for _, sig := range inputs.ByName("i1").AllSignalsOrNil() {
        sum += sig.PayloadOrNil().(int) // Extract and type-cast the payload
    }

    // Create a new signal with the sum and put it on output port "o1"
    outputs.ByName("o1").PutSignals(signal.New(sum))

    return nil // Return nil to indicate success
}
```

Explanation:

* The function calculates the sum of all integer payloads received on input port ***i1***.
* A new signal with the computed sum is sent to output port ***o1***.
* The loop iterates over all signals in the input port's buffer, allowing flexible handling of multiple signals.

## Returning error
todo

## Waiting for input
todo