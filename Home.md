Welcome to the easySim wiki!
# Why easySim?
easySim is a MATLAB based spiking network simulator designed to be fast, flexible, and easy to use. 

It is fast because at run time, information about the defined network is used to compile a CUDA kernel which can then be run on an NVIDIA GPU. This results in simulation speeds that are only ~2-3x slower than real time (for realistic firing rates). 

It is flexible since for every neuron group one can define a mean and standard deviation for **each** parameter allowing for heterogeneity within and across groups. Additionally, one can use several built-in connection types (random, gaussian, clustered, or gradient) to connect groups of neurons together using simple object-oriented style coding.

It is easy to use because 1) creating a network is as simple as calling .addGroup and .connect methods for one of the network objects 2) Everything can be done in MATLAB, a standard coding environment for many research labs and 3) easySim uses standard single-compartment neuron models.