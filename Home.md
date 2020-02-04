Welcome to the easySim wiki!
# Why easySim?
easySim is a MATLAB based spiking network simulator designed to be fast, flexible, and easy to use. 

It is fast because at run time, information about the defined network is used to compile a CUDA kernel which can then be run on an NVIDIA GPU. This results in simulation speeds that are only ~2-3x slower than real time (for realistic firing rates). 

It is flexible since for every neuron group one can define a mean and standard deviation for **each** parameter allowing for heterogeneity within and across groups. Additionally, one can use several built-in connection types (random, gaussian, clustered, or gradient) to connect groups of neurons together using simple object-oriented style coding.

It is easy to use because 1) creating a network is as simple as calling .addGroup and .connect methods for one of the network objects 2) Everything can be done in MATLAB, a standard coding environment for many research labs and 3) easySim uses standard single-compartment neuron models.

# Installation
So far easySim has only been tested with MATLAB 2019b including the MATLAB Coder and GPU Coder. MATLAB 2019b is only compatible with CUDA toolkit 10.1 so that should be installed as well (be careful to make sure your current NVIDIA Driver version is compatible with CUDA 10.1. If it is not then you should upgrade your driver as well if a newer driver for your GPU is available.)

# easySim Workflow
Running a network simulation in easySim consists of 2 distinct stages. The first stage is the network 'building' stage where you declare what type of neuron model you will be using and add groups and connections between groups to your network.
e.g. 
```
net = EVLIFnetwork()
net.addGroup('group1',1000,'excitatory',1)
net.addGroup('group2',1000,'excitatory',1)
net.connect(1,2,'random',connParams)
```