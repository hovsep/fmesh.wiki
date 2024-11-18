Author believes that F-Mesh is such a simple framework, so almost any programmer can start tinkering with it right away.
So let's build your first functional mesh.


For simplicity it will be a mesh with just 1 component, which just accepts 1 input signal and generates "Hello World!" string as it's output signal.

We always start with creating a mesh object:

`fm := fmesh.New("simple mesh")`

As you can see it has a name, so you can use it when managing multiple meshes in your code. Also there are some other properties like Description or Configuration, but for now we do not need them.

Now let's do something more interesting, we will create our first component:
    
<pre>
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
</pre>

The code above creates a component called **_concat_** and assigns it to variable **_c_**. The component simply joins 2 strings coming from 2 input ports (**_i1_** and **_i2_**) and then creates a new signal with the concatenation which appears on output port with name **_o1_**. In general that is the work of any well encapsulated system (ideally a pure function): read inputs, provide outputs and leave zero side effects. 
In F-Mesh you do not _read_ the signal from port, you just _get_ it, because when component is activated all input signals are already there, buffered on input ports. Same with writes, it is non-blocking operation, that why in F-Mesh we do not _send_, rather we put signals on the ports. It gives you the feeling of "frozen" or discrete time, which means that within the activation function there is no async IO, you just take inputs, put outputs and exit with or without error. The IO is done by the framework.(TODO: add link)

The job done by the component sounds pretty simple and is equivalent of:

<pre>
func concat(i1,i2 string) (string, error) {
	    return i1 + i2, nil
}
</pre>
    
So what is the point of doing the same thing in a more complex and verbose way ? Of course it does not make sense to use F-Mesh when you need to just concatenate 2 strings or do something else on similar level of complexity. But imagine a component with tens or hundreds input and output ports, that is when F-Mesh shines with it's declarative syntax ! But let's continue coding, let's add the component into the mesh:

<pre>
// Add component to mesh
fm.WithComponents(c)
</pre>

All components must be added into the mesh explicitly. So far so good, we have a mesh consisting of 1 component, now we can pass some data into it:

<pre>
// Pass input signals to mesh
c.InputByName("i1").PutSignals(signal.New("Hello"))
c.InputByName("i2").PutSignals(signal.New(" World!"))
</pre>

There is no special API for initialising the mesh, you just put some signals on input ports of any component you want. In real-world scenario you probably will know which components are entry points for the initial data. Putting signals does not trigger anything, it is just like appending an item to slice.


Now everything is ready to start the computations and run the mesh:

<pre>
// Run and check errors  
_, err := fm.Run()
if err != nil {
    fmt.Println(fmt.Errorf("F-Mesh returned an error: %w", err))
}
</pre>

It may sound strange, but yes, first we pass input signals and only then we run the mesh. The mesh is not a long running process, it is more like a computational graph, you build it of components, initialize with some state (input signals) and then just run. Running an f-mesh means starting activation cycles till the terminal state: error, panic, natural stop. The happy path is the natural stop, a situation when no component have any signals on any input ports. You can learn more about scheduling rules here (TODO:add link)
Please note that Run() is blocking operation, it blocks until mesh enters any terminal state. As a result of running a mesh you get **_activation cycles_** report and error. The report can be used for debugging or visualizing the mesh. In the code above it is replaced with blank identifiers for simplicity.

Now the most important part, we want to get the results of our computations:

<pre>
// Extract results from mesh
resultPayload := fm.Components().ByName("concat").OutputByName("o1").FirstSignalPayloadOrNil().(string)
fmt.Println("Got from mesh: ", resultPayload)
</pre>

No surprises here, just get the signals from output ports of respective components (you or the author of the mesh must know where to put inputs and where to get outputs). And that's basically it, if everything is ok you should see something like:

`Got from mesh:  Hello World!`


Now we hope you have that feeling of small chunks of data (signals) going in and out of components. That is what FBP and F-Mesh is all about, do not write imperative code, just describe how your data flows if it is more natural for your task.

By the way you may have noticed the chained API, the idea is simple, you do not have to check for error after each operation, so you can do something like this:

<pre>
if sig := c.Inputs().ByName("invalid port name").Buffer().First(); sig.HasErr() {
  // Handle error
}
</pre>

All main APIs have HasErr() and Err() methods which may be used for checking if there was an error in the chain of calls. The errors are always propagated to the parent level (e.g. signal -> signals group\collection -> port -> ports group\collection-> component -> components collection -> fmesh)

Congratulations ! You've just build your first f-mesh ! In next tutorials we will cover more advance topics like piping and waiting.