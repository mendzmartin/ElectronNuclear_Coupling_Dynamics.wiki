# Welcome to the `ElectronNuclear_Coupling_Dynamics` wiki!

This repository was developed to  design quantum simulations of Electron-Nuclear coupling dynamics

***

## Detailed repository information

* `code` folder: Here we can find specific codes and prototypes codes developed to understand quantum dynamics.
  * Study of variational properties of eigenvalue problem by finite element method
    * `01_Code.ipynb` Julia code to simulate eigenvalue problem of quantum harmonic oscillator 1D.
    * `02_Code.ipynb` Julia code to simulate eigenvalue problem of finite well potential 1D.
    * `03_Code.ipynb` Julia code to simulate eigenvalue problem of finite well potential 2D.
    * `[03_Code_auxiliary_tests.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code_auxiliary_tests.ipynb)` Julia code to simulate eigenvalue problem of finite well potential 2D.


* `modules` folder: Here we can find auxiliary codes (also called modules codes) with specific functions and algorithms that we can use in different simulations. 
  * `module_eigen.jl`: auxiliary code to create and resolve general eigenvalue problem.
  * `module_mesh_generator.jl`: auxiliary code to create different types of finite element mesh
  * `module_schrodinger_equation_eigenproblem.jl`: auxiliary code to resolve eigenvalue problem with specific quantum problem and function to calculate quantum properties.

* `gridap_makie`: Here we can find all of Julia packages related to Gridap Makie and other specifics useful packages.

* `outputs` folder: Here we can find output data from specific simulations in general the sub directories were called with the same name of his generator code.

***