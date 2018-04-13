Workflows are a common feature of molecular simulation projects. A simple example would be:

<table><tr>
<td><ol><li>Run a restrained energy minimisation of the system to relax the solvent.</li><li>Starting with the final coordinates from step 1, run an unrestrained minimisation.</li><li>Starting with the final coordinates from step 2, run the production MD.</li></ol> </td><td><img src="./images/flow1.png" width="50%"></td>
</tr></table>

While it's pretty trivial to write a bash script or similar for a case as simple as the above, once the workflow gets more complex, or you want to make it flexible enough to be used for any system, or you want to run it as efficiently as possible on your available computational resources, it can get more complicated.

**Xbowflow** (**xflow** for short) is a workflow system for use on **xbow clusters**. It enables you to construct complex but re-usable workflows that will run efficiently and reliably on the cluster resources.

## Xbowflow workflow concepts.

In its simplest form, a **workflow** is a series of linked **steps**, where the output from one feeds into the input for the next - e.g. the example above. The workflow makes one pass through each step, and there are no decision-making points. But some workflows may be more complex, for example:

<table><tr>
<td><ol>
<li>Run initial equilibration of the system.</li>
<li>Run 1 ns of MD.</li>
<li>Calculate the RMSD of the final coordinates from the starting structure.</li>
<li>If the RMSD > 3 angstroms go back to step 2.</li>
<li>Energy minimise the final structure.</li>
</ol?</td>
<td><img src="./images/flow2.png" width="50%"></td></tr></table>

This workflow can be seen to consist of three **stages** that are run sequentially: the first stage is step 1, the second is the (looping) steps 2-4, and the third is step 5.

Another frequent feature of workflows is parallel execution of replicate jobs, e.g.:

<table><tr>
<td><ol>
<li>Run initial equilibration of the system.</li>
<li>Run ten independent 1 ns MD simulations starting from the final structure, but with different random velocities.</li>
<li>Analyse all ten trajectory files to calculate the protein atom RMSFs.</li>
</ol></td>
<td><img src="./images/flow3.png" width="50%"></td>
</tr></table>

A graphical representation of this workflow shows how it contains both **scatter** and **gather** steps, and that while the steps must be executed sequentially, the replicate simulations in step 2 can be run concurrently.

In summary:

* Xbowflow **workflows** consist of one or more **stages** that are executed sequentially.
* Each **stage** may be looped/iterated.
* Each **stage** consists of one or more **steps**.
* Each **step** may feature multiple concurrently executed jobs, if they are completely independent.
* Xbowflow **workflows** may feature **scatter** and/or **gather** operations.

## Xbowflow workflow programming concepts.

The basic unit of execution within an xbowflow **workflow** is called a **kernel**. When a kernel is created, the job it is required to do is defined by its **configuration**:

```
my_kernel = Kernel(configuration)
```

A kernel is run by giving it some **inputs** and collecting its **outputs**:

```
outputs = my_kernel.run(inputs)
```

We can create a workflow if the outputs from one kernel can function as the inputs for the next:
```
outputs_1 = my_first_kernel.run(inputs_1)
outputs_2 = my_other_kernel.run(outputs_1)
```

It may be the case though that at the time *my_first_kernel* and *my_other_kernel* were created, it wasn't known that the output from the first would need to function as the input for the other. In this situation, to create a functioning workflow we need to introduce an additional kernel to 'translate':
```
outputs_1 = my_first_kernel.run(inputs_1)
inputs_2 = my_translation_kernel.run(outputs_1)
outputs_2 = my_other_kernel.run(inputs_2)
```

In xbowflow-speak, *my_first_kernel* and *my_other_kernel* are **execution kernels**: they will be configured to do the computational "heavy-lifting", e.g. run MD or analysis jobs; while *my_translation_kernel* is an **interface kernel** and will be configured just to "rewire" the outputs from one execution kernel to be compatible with the inputs requirements for the next.

If the workflow contains **gather** or *scatter** processes, these are handled by specialised interface kernels (discussed in more detail below). These create or consume *lists* of inputs or outputs as required:
```
[output1, output2,...] = my_scatter_kernel.run(inputs)
output = my_gather_kernel.run([inputs1, inputs2, ...])
```

In summary:

* The basic unit of execution in an xbowflow workflow is a **kernel**.
* The job a kernel is to do is defined by its **configuration**.
* Kernels come in two types: **execution kernels** and **interface kernels**.
* Most kernels (and all execution kernels) take a single **input** and create a single **output**.
* Execution kernels do most of the heavy computational work.
* Interface kernels "rewire" the outputs from one execution kernel to function as inputs for the next.
* Interface kernels may perform **scatter** or **gather** operations, rewiring single inputs into multiple outputs, or vice-versa.

## Creating workflow definition and input files.

To run a workflow on an xbow cluster, you use the *xflow-run* command:
```
% xflow-run my_workflow.xdf my_inputs.dat
```

The file `my_workflow.xdf` describes the architecture of the workflow, while `my_inputs.dat` defines the actual input data for this run of the workflow. In this section we outline how to write the files.

### A simple example - a one-step workflow.

Imagine we want to run the following simple command via an xbowflow workflow:
```
% foo -o my_data.dat -o my_data.out
```
Here is the .xdf file:
```
# A very simple workflow with one stage and one step.
workflow:
    stages:
        - stage1

stage1:
    steps:
        - step1

step1:
    type: subprocesskernel
    configuration: foo -i {inputfile} -o {outputfile}
```

And here is the input data file:
```
inputfile: my_data.dat
outputfile: my_data.out
```

Both files are written in YAML format. Looking at the .xdf file first, you can see that it defines the workflow in terms of a series of stages, and each stage in terms of a series of steps, and then finally the configuration of each step is defined. The names of the stages (here 'stage1') and the steps (here 'step1') can be whatever you like, but the other parameters are obligatory - the 'workflow:' section must contain a 'stages:' section that defines a list of stage names, each stage must contain a 'steps:' section that defines a list of step names, and each step must contain 'type:' and 'configuration:' sections.

The step here is defined as running a type of execution kernel - in this case a 'subprocesskernel'. A subprocess kernel runs what would normally be a program executed from the command line. The 'configuration:' section provides a template for what this command should be and includes variables in curly braces: each of these is an item that must be defined somewhere - in this case, in the input data file.

### A simple two step example.

Here is the workflow we want to describe:
```
% foo -i my_input.dat -o my_foo.out
% bar -i my_foo.out -o my_bar.out
```
Here is a possible .xdf file (we say *possible* because there are many alternative ways to write this that will achieve the same ultimate outcome):
```
# A simple workflow with one stage and two steps.
workflow:
    stages:
        - stage1

stage1:
    steps:
        - prefoostep
        - foostep
        - foo2barstep
        - barstep

foostep:
    type: subprocesskernel
    configuration: foo -i {inputfile} -o {outputfile}

barstep:
    type: subprocesskernel
    configuration: bar -i {inputfile} -o {outputfile}

prefoostep:
    type: interfacekernel
    configuration:
        - inputfile $= {foo_inputfile}
        - outputfile $= {foo_outputfile}
foo2barstep:
    type: interfacekernel
    configuration:
        - inputfile $= {outputfile}
        - outputfile $= {bar_outputfile}
```
And here is the inputs data file:
```
foo_inputfile: my_input.dat
foo_outputfile: my_foo.out
bar_outputfile: my_bar.out
```
The workflow features an interface kernel step between the two execution kernel steps, and also one before the first execution kernel step - this is quite a common pattern. Note also that the order in which the steps are defined does not match the order they will be executed - this is allowed. 

Interface defining steps have a 'configuration:' section that is a little different from that used for execution kernels. They specify a list of commands, each of which defines a 'rewiring' action. Each command has the format: `<parameter> <operator> <expression>`. The command:
```
inputfile $= {foo_inputfile}
```
can be read as "set parameter *inputfile* in outputs to the value of parameter *foo_inputfile* in inputs". Note also that the configuration scripts for the interface workflows can define 'internal' parameters needed for the logic but not required to be defined in the inputs data file - e.g. here the parameters 'inputfile' and 'outputfile'.

### An example with a loop.

Here is a workflow that runs some sort of refinement process. The refinement is run three times:
```
% refine -i start.dat -o refined_1.dat
% refine -i refined_1.dat -o refined_2.dat
% refine -i refined_2.dat -o refined_3.dat
```
Here is the .xdf file:
```
# A workflow with a loop
workflow:
    stages:
        - preloop
        - mainloop

preloop:
    steps:
        - preloop_step

mainloop:
    steps:
        - refine_step
        - refine_interface
    iterations: n_iterations

preloop_step:
    type: interfacekernel
    configuration:
        - inputfile $= {startfile}
        - cycle ?= 1
        - outputfile $= refined_cycle_{cycle}.dat

refine_step:
    type: subprocesskernel
    configuration: refine -i {inputfile} -o {outputfile}

refine_interface:
    type: interfacekernel
    configuration:
        - inputfile $= {outputfile}
        - cycle ?= {cycle} + 1
        - outputfile $= refined_cycle_{cycle}.dat
```
And the inputs data file would be:
```
startfile: start.dat
n_iterations: 3
```
This workflow has two stages, as there is one preliminary setup step that needs to be run just once before the loop stage begins. The mainloop stage features the 'iterations:' parameter that defines how many times it will run. The interface kernels feature a new operator: '?=' that sets the parameter on the left to the *value* of the expression on the right.

### An example with scatter and gather steps.

This example looks more like a real MD workflow:
```
% minimise -i start.crds -o minimised.crds
% run_md -i minimised.crds -o trajectory_1.dat --random_seed 12345
% run_md -i minimised.crds -o trajectory_2.dat --random_seed 54321
% analyse -i trajectory_1.dat trajectory_2.dat -o analysis.out
```
The two MD steps could be run in parallel. Here is a possible .xcf file:
```
# A workflow with scatter and gather steps
workflow:
    stages:
        - stage1

stage1:
    steps:
        - minimise
        - min2md
        - md
        - md2analysis
        - analysis

minimise:
    type: subprocesskernel
    configuration: minimise -i {inputfile} -o {outputfile}

min2md:
    type: interfacekernel
    configuration:
        - inputfile $= {outputfile}
        - replicate ]= {replicates}
        - seed ]= {seeds}
        - outputfile $= trajectory_{replicate}.dat

md:
    type: subprocesskernel
    configuration: run_md -I {inputfile} -o {outputfile} --random_seed {seed}

md2analysis:
    type: interfacekernel
    configuration:
        - inputfiles [= {outputfile}
        - outputfile $= {analout}

analysis:
    type: subprocesskernel
    configuration: analyse -i {inputfiles} -o {outputfile}
```
And here is the inputs data file:
```
inputfile: start.crds
outputfile: minimised.crds
analout: analysis.out
replicates: 1 2
seeds: 12345 54321
```
This workflow begins with an execution kernel rather than an interface kernel - that's fine, whatever works. Notice the scatter operator ']=' and the gather operator '[=' in the interface configurations. If an interface contains one or more scatter operators then it is a scatter kernel, and will generate multiple outputs from a single input. The scatter operator sets the parameter on the left in each of the outputs to one of the space-separated items in the expression on the right. So in the example above, the interface kernel min2md takes a single input and produces two outputs, in one of which the parameter 'replicate' is '1' and in the other '2', while in one output the parameter 'seed' is 12345, and in the other it is 54321. 

If an interface contains a gather operator it is a gather kernel, and will take multiple inputs and produce a single output. The gather operator sets the parameter on the left to the space-separated list of the expression on the right, as defined in each of the inputs. Thus in the example above, the md2analysis interface kernel sets the parameter 'inputfiles' in the output to the space-separated values of 'outputfile' in each of the inputs.

The order of the commands in an interface kernel configuration list is important. Notice that in the min2md kernel the parameter 'replicate' is set before it is used later to set the name for the output file. 

Notice that nowhere is it explicitly stated that the md step will be run twice in parallel - this is inferred automatically when the workflow is analysed by *xflow-run*, which will also try to run the md steps in parallel, if there are enough resources to permit this.

As you might guess, it is not possible to have both gather and scatter operations in the same interface kernel.

### Debugging workflows

It's not hard to make a mistake when creating a workflow definition file. To aid debugging, you can set the 'dryrun' parameter in the workflow, e.g.:
```
# My complex workflow - set to do a dry run for now.
workflow:
    dryrun: True
    stages:
        - stage1
        - stage2

...(etc)...
```
When you run the workflow using *xflow-run*, each command that would have been executed is printed out, but not actually run.

Because the workflow definition files are designed to be re-usable - a new user should be able to use an existing workflow definition file by just writing their own inputs definition file - it's useful to be able to document and check exactly what parameters the inputs file needs to define. A workflow definition file can contain an optional 'inputs:' section to help with this, e.g.:
```
# A very simple workflow with one stage and one step.
workflow:
    stages:
        - stage1

stage1:
    steps:
        - step1

step1:
    type: subprocesskernel
    configuration: foo -i {inputfile} -o {outputfile}

inputs:
    - inputfile # The name of the input file for foo
    - outputfile # The name of the output file produced by foo
```
If a new user creates an inputs definition file that fails to include a required parameter, then when *xflow-run* is executed, it will quickly exit with an appropriate error message (even if not in 'dryrun' mode).