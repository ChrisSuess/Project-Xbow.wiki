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

The use of *Futures* helps keep the amount of data that is moved between nodes to the minimum. The *.submit()* and *.map()* functions can use real data objects (e.g. *inputs* in the above example) or *futures* (e.g. *outputs_1* in the above example) interchangeably. Sometimes though it improves performance if large data objects are explicitly uploaded to the cluster in advance, so an appropriate *future* is generate for each of them. So in the above example, if *input_1*, *input_2*, etc. are large, you may use the client's *.upload()* method at the start of the workflow:

```
input_futures = [client.upload(input) for input in inputs]
outputs_1 = client.map(my_first_kernel, input_futures)
(etc)
```

## Creating Kernels

Typically, the purpose of a workflow in a molecular simulation context is to chain together steps, each of which is the execution of, e.g., an energy minimisation or molecular dynamics simulation. In standard practice, these would be run by creating a command to be run from the command line, e.g. a simple Gromacs MD simulation might be:

```
gmx mdrun -s bpti_md.tpr -o bpti_md.gro -x bpti_md.xtc -l bpti_md.log
```

*Xflowlib* provides a simple way to turn this into a Python function (a kernel):

```
mdrun = xflowlib.SubprocessKernel('gmx mdrun -s x.tpr -o .gro -x x.xtc -x.log')
mdrun.set_inputs(['x.tpr'])
mdrun.set_outputs(['x.gro', 'x.log', 'x.xtc'])
```

In the first line, the kernel is created, using a template string for the desired command. The names of files in this template are arbitrary - you could use 'system.tpr', 'output.gro', etc. - whatever you like.

In the second line, the items in the template string that are inputs are listed, likewise in the third line the items that are outputs are identified. And that's it - now the kernel can be run:

```
grofile, logfile, xtcfile = mdrun.run(tprfile) # To run locally
grofile_future, logfile_future, xtcfile_future = client.submit(mdrun, tprfile) # To run on the cluster

```
Note the order of the outputs from the kernel matches the order they appear in *<kernel>.set_outputs()*.

In some cases the kernel will be an 'expensive' Python function, rather than a wrapped version of a command line tool. *FunctionKernels* are created similarly to *SubprocessKernels*:

```
# Define the Python function:
def myfunc(input1, input2):
    result = do_something_compute_intensive(input1, input2)
    return result

# Create the kernel:
my_kernel = xflowlib.FunctionKernel(myfunc)
my_kernel.set_inputs(['input1', 'input2'])
my_kernel.set_outputs(['result'])

# Run the kernel via the client:
output = client.submit(my_kernel, inp1, inp2)
```

## File handling

Arguments to command line applications are typically the *names* if input and output files, while inputs and outputs to Python functions are typically the underlying data itself. Using file names as arguments causes problems in distributed computing - the name may refer to a file that is on the file system on the master node, but who is to say it is present on the worker node where the job will run? To get round this, *xflowlib* works with objects that are the file data, not just file names. *Xflowlib* provides a *load()* method to import input files, and the 'file-like' objects returned by the kernels have a *.save()* method to generate the final output files. Thus a fuller version of the above workflow would be:

```
mdrun = xflowlib.SubprocessKernel('gmx mdrun -s x.tpr -o .gro -x x.xtc -x.log')
mdrun.set_inputs(['x.tpr'])
mdrun.set_outputs(['x.gro', 'x.log', 'x.xtc'])

tprfile = xflowlib.load('bpi_md.tpr')
grofile_future, logfile_future, xtcfile_future = client.submit(mdrun, tprfile)
grofile_future.result().save('bpti_md.gro')
logfile_future.result().save('bpti_md.log')
xtcfile_future.result().save('bpti_md.xtc')
```

### Wildcards in filenames

Unix-style wildcards in filenames are handled as lists of file data objects. A simple example should make this clear. Here we create two kernels, a 'splitter' that splits a long file into chunks 10 lines long, and then a 'joiner' that can join an arbitrary number of chunks back together again:

```
splitter = xflowlib.SubprocessKernel('split -n 10 input')
splitter.set_inputs(['input'])
splitter.set_outputs(['x*']) # The unix split command generates files xaa, xab, xac... etc.

joiner = xflowlib.SubprocessKernel('cat x* > output')
joiner.set_inputs(['x*'])
joiner.set_outputs(['output'])

longfile = xflowlib.load(longfilename)
bits = client.submit(splitter, longfile) # bits will be a future for a list
joined = client.submit(joiner, bits)

joined.result().save('copy_of_longfile.txt')
```

## Putting it together - a multi-step workflow.

Here is a three-stage MD equilibration workflow. We assume we have the following files ready:

 - `em.mdp`: defining an energy minimisation
 - `nvt-md.mdt`: defining a constant volume MD equilibration
 - `npt-md.mdt`: defining a constant pressure MD equilibration
 - `protein.gro`: initial structure for the protein
 - `protein.top`: topology file for the protein

```
# A three-stage equilibration workflow
from xbowflow.xflowlib import SubprocessKernel, load
from xbowflow.clients import XflowClient

def equilibrate(client, coordinate_file, topology_file, mdp_file_1, mdp_file_2, mdp_file_3):
    '''
    Perform a three-stage equilibration
    '''
    start_coordinates = load(coordinate_file)
    topology = load(topology_file)
    mdp_1 = load(mdp_file_1)
    mdp_2 = load(mdp_file_2)
    mdp_3 = load(mdp_file_3)

    grompp = SubprocessKernel('gmx grompp -f x.mdp -c x.gro -p x.top -o x.tpr')
    grompp.set_inputs(['x.mdp', 'x.gro', 'x.top'])
    grompp.set_outputs(['x.tpr'])

    mdrun = SubprocessKernel('gmx mdrun -s x.tpr -c x.gro -l x.log')
    mdrun.set_inputs(['x.tpr'])
    mdrun.set_outputs(['x.gro', x.log'])

    tpr1 = client.submit(grompp, mdp_1, start_coordinates, topology)
    step_1_coordinates, step_1_log = client.submit(mdrun, tpr1)
    tpr2 = client.submit(grompp, mdp_1, step_1_coordinates, topology)
    step_2_coordinates, step_2_log = client.submit(mdrun, tpr2)
    tpr3 = client.submit(grompp, mdp_3, step_2_coordinates, topology)
    step_3_coordinates, step_3_log = client.submit(mdrun, tpr3)

    return step_3_coordinates, step_1_log, step_2_log, step_3_log

if __name__ == '__main__':
    client = XflowClient()
    final_crds, log1, log2, log3 = equilibrate(client, 'protein.gro', 'protein.top', 
                                               'em.mdp', 'nvt-md.mdp', 'npt_md.mdp')
    final_crds.result().save('protein_equil.gro')
    log1.result().save('step1.log')
    log2.result().save('step2.log')
    log3.result().save('step3.log')

```