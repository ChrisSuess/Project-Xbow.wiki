# An Introduction to Xbowflow Workflows

Workflows are a common feature of molecular simulation projects. A simple example would be:

1. Run a restrained energy minimisation of the system to relax the solvent.
2. Starting with the final coordinates from step 1, run an unrestrained minimisation.
3. Starting with the final coordinates from step 2, run the production MD.

While it's pretty trivial to write a bash script or similar for a case as simple as the above, once the workflow gets more complex, or you want to make it flexible enough to be used for any system, or you want to run it as efficiently as possible on your available computational resources, it can get more complicated.

**Xbowflow** (**xflow** for short) is a workflow system for use on **xbow clusters**. It enables you to construct complex but re-usable workflows that will run efficiently and reliably on the cluster resources.

## Xbowflow workflow concepts.

In its simplest form, a **workflow** is a series of linked **steps**, where the output from one feeds into the input for the next - e.g. the example above. The workflow makes one pass through each step, and there are no decision-making points. But some workflows may be more complex, for example:

1. Run initial equilibration of the system.
2. Run 1 ns of MD.
3. Calculate the RMSD of the final coordinates from the starting structure.
4. If the RMSD > 3 angstroms go back to step 2.
5. Energy minimise the final structure.

This workflow can be seen to consist of three **stages** that are run sequentially: the first stage is step 1, the second is the (looping) steps 2-4, and the third is step 5.

Another frequent feature of workflows is parallel execution of replicate jobs, e.g.:

1. Run initial equilibration of the system.
2. Run ten independent 1 ns MD simulations starting from the final structure, but with different random velocities.
3. Analyse all ten trajectory files to calculate the protein atom RMSFs.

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

In summary:

* The basic unit of execution in an xbowflow workflow is a **kernel**.
* The job a kernel is to do is defined by its **configuration**.
* Kernels take a single **input** object and produce a single **output** object.
* Kernels come in two types: **execution kernels** and **interface kernels**.
* Execution kernels do most of the heavy computational work.
* Interface kernels "rewire" the outputs from one execution kernel to function as inputs for the next.

## Creating workflow definition and input files.

To run a workflow on an xbow cluster, you use the *xflow-run* command:
```
% xflow-run my_workflow.xdf my_inputs.dat
```

The file `my_workflow.xdf` describes the architecture of the workflow, while `my_inputs.dat` defines the actual input data for this run of the workflow. In this section we outline how to write the files.

### A simple example - a one-step workflow.

Imagine we want to run the following simple command via an xbowflow workflow:
```
foo -o my_data.dat -o my_data.out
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


