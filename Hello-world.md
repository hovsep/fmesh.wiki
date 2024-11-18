Author believes that F-Mesh is such a simple framework, so almost any programmer can start tinkering with it right away.
So let's build your first functional mesh.


For simplicity it will be a mesh with just 1 component, which just accepts 1 input signal and generates "Hello World!" string as it's output signal.

We always start with creating a mesh object:

`fm := fmesh.New("simple mesh")`

As you can see it has a name, so you can use it when managing multiple meshes in your code. Also there are some other properties like Description or Configuration, but for now we do not need them.

Now let's do something more interesting, we will create our first component:
    

    	c := component.New("concat"). //Unique name is required
		WithDescription("Concatenates 2 strings"). // Optional
		WithInputs("i1", "i2"). // Optional (ports must have unique names)
		WithOutputs("o1").//  Optional (ports must have unique names)
		WithActivationFunc(func(inputs *port.Collection, outputs *port.Collection) error {
			// Read input signals
			payload1 := inputs.ByName("i1").FirstSignalPayloadOrDefault("").(string)
			payload2 := inputs.ByName("i2").FirstSignalPayloadOrDefault("").(string)

			// Generate output signal
			resultSignal := signal.New(payload1 + payload2)

			// Put the signal
			outputs.ByName("o1").PutSignals(resultSignal)
			
			// Inform the framework that activation finished without errors
			return nil
		})

The code above creates a component called **_concat_** and assigns it to variable **_c_**. The component simply joins 2 strings coming from 2 input ports (**_i1_** and **_i2_**) and then creates a new signal with the concatenation which appears on output port with name **_o1_**. In general that is the work of any well encapsulated system (ideally a pure function): read inputs, provide outputs and leave zero side effects. 
In F-Mesh you do not _read_ the signal from port, you just _get_ it, because when component is activated all input signals are already there, buffered on input ports. Same with writes, it is non-blocking operation, that why in F-Mesh we do not _send_, rather we put signals on the ports. It gives you the feeling of "frozen" or discrete time, which means that within the activation function there is no async IO, you just take inputs, put outputs and exit with or without error. The IO is done by the framework.(TODO: add link)

The job done by the component sounds pretty simple and the code looks pretty bulky in comparison with conventional function notation:

    func concat(i1,i2 string) (string, error) {
	    return i1 + i2, nil
    }
    
What is the point of doing the same thing in a more complex and verbose way ? Of course it does not make sense to use F-Mesh when you need to just concatenate 2 strings or do something else on similar level of complexity. But imagine a component with tens or hundreds input and output ports, that is when F-Mesh shines with it's declarative syntax ! But let's continue coding, let's add the component into the mesh:

    // Add component to mesh
    fm.WithComponents(c)

All components must be added into the mesh explicitly. So far so good, we have a mesh consisting of 1 component, now we can pass some data into it:

    // Pass input signals to mesh
	c.InputByName("i1").PutSignals(signal.New("Hello"))
	c.InputByName("i2").PutSignals(signal.New(" World!"))

