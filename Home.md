# Welcome to the `Electron Nuclear Coupling Dynamics` wiki!

This repository was developed to  design quantum simulations of Electron-Nuclear coupling dynamics



***

## Detailed repository information

* [codes folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/codes): Here we can find specific codes and prototypes codes developed to understand quantum dynamics.
  * Study of variational properties of eigenvalue problem by finite element method
    * [01_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/01_Code.ipynb) Julia code to simulate eigenvalue problem of quantum harmonic oscillator 1D.
    * [02_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/02_Code.ipynb) Julia code to simulate eigenvalue problem of finite well potential 1D. (see [report](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/references/FiniteWellPotential.pdf))
    * [03_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code.ipynb) Julia code to simulate eigenvalue problem Electron Nuclear Coupling Dynamics 1D and 2D.
    * [03_Code_auxiliary_tests.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code_auxiliary_tests.ipynb) Julia code to prove different ways to resolve eigenvalue problem Electron Nuclear Coupling Dynamics 2D, and calculation of information theory properties.
    * [03_Code_JuliaPure.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code_JuliaPure.jl) similar to `03_Code.ipynb` and `03_Code_auxiliary_tests.ipynb` but in Julia pure language to run into cluster.
    * [03_Code_JuliaPure_data_post_processing.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code_JuliaPure_data_post_processing.ipynb) Julia script to post processing results from `03_Code_JuliaPure.jl`.

* [modules folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/modules): Here we can find auxiliary codes (also called modules codes) with specific functions and algorithms that we can use in different simulations. 
  * [module_eigen.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_eigen.jl): auxiliary code to create and resolve general eigenvalue problem.
  * [module_mesh_generator.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_mesh_generator.jl): auxiliary code to create different types of finite element mesh
  * [module_schrodinger_equation_eigenproblem.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_schrodinger_equation_eigenproblem.jl): auxiliary code to resolve eigenvalue problem with specific quantum problem and function to calculate quantum properties.

* [gridap_makie folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/gridap_makie): Here we can find all of Julia packages related to Gridap Makie and other specifics useful packages.

* [outputs folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/outputs): Here we can find output data from specific simulations in general the sub directories were called with the same name of his generator code.

***
## Auxiliary information
You can check the [report](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/references/Mendez_Pont_Informe_Cuantos2023.pdf) of the research work about Electron-Nucleus Coupling Model.