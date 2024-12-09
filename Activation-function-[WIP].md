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

## Returning Errors

In most cases, your activation function will complete successfully, and you can simply return ***nil***. However, if an issue arises, returning an error is the proper way to communicate it to F-Mesh. Here's how error handling works:

 * **Error Propagation**: When your activation function returns an error, it notifies F-Mesh of the problem.
 * **Mesh Behavior**: Returning an error does not halt the entire mesh unless the error-handling strategy is explicitly set to ***StopOnFirstErrorOrPanic***. This allows your mesh to continue processing other components even if one encounters an issue.
 * **Error Handling Strategy**:
        If you expect components to occasionally fail and want the mesh to proceed regardless, choose an error-handling strategy that tolerates errors when creating the mesh.
        Examples of such strategies include logging errors or collecting them for later inspection without stopping execution.

 * **Signal Flushing**: Errors do not affect how signals are drained from output ports. Any signals that were added to the output ports before the error occurred will still be flushed as usual.
 * **Inspecting errors after execution**: When you call **fm.Run()**, it provides detailed information about errors encountered during execution. The first return value contains the completed cycles, while the second return value is an error with running fmesh itself. This allows you to review the specific components activation results and understand the nature of the errors for debugging or reporting purposes.
Here is the struct you will get per each component activation:

```go
type ActivationResult struct {
	*common.Chainable
	componentName   string //The name of the component
	activated       bool // Did it activate? (e.g. if component was not "scheduled" in given cycle you will see false here)
	code            ActivationResultCode // The code describing what happened with the component from FMesh point of view, see codes below
	activationError error //Error returned from component activation function
}
```

And here is the description of activation result codes:

- **`ActivationCodeUndefined`**: The component's state is not defined.  
- **`ActivationCodeOK`**: The activation function executed successfully.  
- **`ActivationCodeNoInput`**: The component did not receive any input signals.  
- **`ActivationCodeNoFunction`**: No activation function is assigned to the component.  
- **`ActivationCodeReturnedError`**: The activation function encountered an error and returned it.  
- **`ActivationCodePanicked`**: The activation function caused a panic during execution.  
- **`ActivationCodeWaitingForInputsClear`**: The component is waiting for input signals and clears its current inputs each cycle.  
- **`ActivationCodeWaitingForInputsKeep`**: The component is waiting for input signals but retains all current inputs for processing in the next cycle.  


### Example

Here’s a simple example that demonstrates returning an error:

```go
func(inputs *port.Collection, outputs *port.Collection) error {
    // This signal will be successfully transferred, as it is put before any error is returned
    outputs.ByName("log").PutSignals(signal.New("component activated"))

    firstPayload := inputs.ByName("i1").FirstSignalPayloadOrNil()
    if firstPayload == nil {
        return fmt.Errorf("no signals received on input port 'i1'")
    }

    number, ok := firstPayload.(int)
    if !ok {
        return fmt.Errorf("expected integer payload on 'i1', but got %T", firstPayload)
    }

    outputs.ByName("o1").PutSignals(signal.New(number * 2))
    return nil // Success
}
```
Explanation:

 * If no signals are received on the input port ***i1***, an error is returned with a descriptive message.
 * If the payload type is not an integer, an error is returned indicating the type mismatch.
 * If everything is fine, the function processes the input and sends a signal to the output port ***o1*** with the doubled value.

Key Considerations

 * Use meaningful error messages to help diagnose issues during execution.
 * Ensure your mesh's error-handling strategy aligns with your system's requirements.
 * Errors are a tool to maintain clarity and predictability in your system without disrupting the entire flow unnecessarily.