# Welcome to the `ElectronNuclear_Coupling_Dynamics` wiki!

This repository was developed to  design quantum simulations of Electron-Nuclear coupling dynamics

***

## Detailed repository information

* [codes folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/codes): Here we can find specific codes and prototypes codes developed to understand quantum dynamics.
  * Study of variational properties of eigenvalue problem by finite element method
    * [01_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/01_Code.ipynb) Julia code to simulate eigenvalue problem of quantum harmonic oscillator 1D.
    * [02_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/02_Code.ipynb) Julia code to simulate eigenvalue problem of finite well potential 1D.
    * [03_Code.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code.ipynb) Julia code to simulate eigenvalue problem of finite well potential 2D.
    * [03_Code_auxiliary_tests.ipynb](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/codes/03_Code_auxiliary_tests.ipynb) Julia code to simulate eigenvalue problem of finite well potential 2D.


* [modules folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/modules): Here we can find auxiliary codes (also called modules codes) with specific functions and algorithms that we can use in different simulations. 
  * [module_eigen.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_eigen.jl): auxiliary code to create and resolve general eigenvalue problem.
  * [module_mesh_generator.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_mesh_generator.jl): auxiliary code to create different types of finite element mesh
  * [module_schrodinger_equation_eigenproblem.jl](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/blob/main/modules/module_schrodinger_equation_eigenproblem.jl): auxiliary code to resolve eigenvalue problem with specific quantum problem and function to calculate quantum properties.

* [gridap_makie folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/gridap_makie): Here we can find all of Julia packages related to Gridap Makie and other specifics useful packages.

* [outputs folder](https://github.com/mendzmartin/ElectronNuclear_Coupling_Dynamics/tree/main/outputs): Here we can find output data from specific simulations in general the sub directories were called with the same name of his generator code.

# Technical Report
**Información mutua y entropía de Von Neumann en la dinámica cuántica de un modelo de acoplamiento Electrón-Núcleo**
Martín, Méndez & Federico Manuel, Pont
_Grupo de Teoría de la Materia Condensada (GTMC), Instituto de Física Enrique Gaviola (IFEG)._
_Facultad de Matemática, Astronomía, Física y Computación (FaMAF), Universidad Nacional de Córdoba (UNC)._

## Abstract
La información mutua (MI) fue propuesta recientemente como un indicador de localización de partícula y correlación de partícula en un modelo simple de acoplamiento electrón-núcleo [1]. La MI puede computarse usando entropías diferenciales de Shannon calculadas a partir de densidades de probabilidad espaciales para el sistema global, para el electrón y para el núcleo. A pesar de algunos problemas conocidos en las interpretaciones de la entropía de Shannon, la información mutua es conocida por dar el limite continuo correcto de su contraparte discreta correspondiente [2]. Hemos hecho uso de una implementación novedosa del método de elementos finitos (FEM) [3] para resolver por primera vez los problemas de autovalores y evolución temporal asociados a una formulación débil [4] de la ecuación de Schrödinger. También, para comparar tanto los resultados de la información mutua como la evolución temporal cuántica obtenida mediante el FEM, la dinámica cuántica fue computada también usando el ya conocido y desarrollado paquete para dinámica cuántica MCTDH (Multi Configuration Time Dependent Hartree Method [5]). Además, la entropía de Von Neumann fue computada para el mismo sistema cuántico y comparada con la MI.

[1] Schürger, Peter, and Volker Engel. "Information Theoretical Approach to Coupled Electron–Nuclear Wave Packet Dynamics: Time-Dependent Differential Shannon Entropies." The Journal of Physical Chemistry Letters 14 (2023): 334-339.
[2] Cover, Thomas M. Elements of information theory. John Wiley & Sons, 1999.
[3] Gridap. “GitHub - Gridap/Gridap.jl: Grid-based Approximation of Partial Differential Equations in Julia.” GitHub, github.com/gridap/Gridap.jl.
[4] Larsson, Stig, and Vidar Thomée. Partial differential equations with numerical methods. Vol. 45. Berlin: Springer, 2003.
[5] Meyer, Hans-Dieter, Fabien Gatti, and Graham A. Worth, eds. Multidimensional quantum dynamics: MCTDH theory and applications. John Wiley & Sons, 2009.