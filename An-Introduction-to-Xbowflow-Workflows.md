Workflows are a common feature of molecular simulation projects. A simple example would be:

<table><tr>
<td><ol><li>Run a restrained energy minimisation of the system to relax the solvent.</li><li>Starting with the final coordinates from step 1, run an unrestrained minimisation.</li><li>Starting with the final coordinates from step 2, run the production MD.</li></ol> </td><td><img src="./images/flow1.png" width="50%"></td>
</tr></table>

While it's pretty trivial to write a bash script or similar for a case as simple as the above, once the workflow gets more complex, or you want to make it flexible enough to be used for any system, or you want to run it as efficiently as possible on your available computational resources, it can get more complicated.

For example, here is a workflow that features looping, and decision points:

<table><tr>
<td><ol>
<li>Run initial equilibration of the system.</li>
<li>Run 1 ns of MD.</li>
<li>Calculate the RMSD of the final coordinates from the starting structure.</li>
<li>If the RMSD < 3 angstroms go back to step 2.</li>
<li>Energy minimise the final structure.</li>
</ol?</td>
<td><img src="./images/flow2.png" width="50%"></td></tr></table>


Another frequent feature of workflows is parallel execution of replicate jobs, e.g.:

<table><tr>
<td><ol>
<li>Run initial equilibration of the system.</li>
<li>Run ten independent 1 ns MD simulations starting from the final structure, but with different random velocities.</li>
<li>Analyse all ten trajectory files to calculate the protein atom RMSFs.</li>
</ol></td>
<td><img src="./images/flow3.png" width="80%"></td>
</tr></table>


A very straightforward way to construct complex workflows is to use the power of a standard programming language. This is what **XBowflow** does, using Python.

## Xbowflow workflow programming concepts.

### Kernels
The basic unit of execution within an xbowflow **workflow** is called a **kernel**. A kernel is just a
slightly specialised form of a Python function. **Xbowflow** kernels come in two flavours: **SubprocessKernels** wrap command line applications, while **FunctionKernels** wrap standard Python functions. Details on how kernels are constructed will be covered later, for now though it's enough to appreciate that they all have the same call signature: each input is an argument to the kernel's *.run()* method, and the outputs are returned as a tuple:

```
output1, output2 = my_kernel.run(input1, input2)
```

We can create a workflow if the outputs from one kernel can function as the inputs for the next:
```
outputs_1 = my_first_kernel.run(inputs_1)
outputs_2 = my_other_kernel.run(outputs_1)
```

### Clients
To make use of the distributed computing power of the **Xbow** cluster, the functions are sent to worker nodes for execution, via an **Xbowflow** *client*. To submit a single job (function execution) to a single worker, we use the client's *.submit()* method:

```
outputs_1 = client.submit(my_first_kernel, inputs_1)
outputs_2 = client.submit(my_other_kernel, outputs_1)
```

If the workflow contains **scatter** processes, we can use the client's *.map()* method to distribute the required jobs over the cluster in as efficient a way as possible:

```
inputs = [input_1, input_2, input_3, input_4]
outputs_1 = client.map(my_first_kernel, inputs) # outputs_1 is now a list
outputs_2 = client.map(my_second_kernel, outputs_1) # outputs_2 is also a list
```

### Futures

The objects returned by **Xbowflow** clients are not the data themselves, but *futures* - references to the data items, which remain on the worker nodes they were generated on. And indeed they may refer to data that doesn't even exist yet - it will be generated 'on demand' when the future's *.result()* method is called. So in the example above, *outputs_1* and *outputs_2* are lists of futures; to get the actual data itself, we need to add something like:

```
real_results = [future.result() for future in outputs_2]
```
