Here are detailed descriptions of our Julia script that performs quantum computing calculations on a hydrogen molecule (H₂) and our implementation of the Variational Quantum Eigensolver (VQE) algorithm. 

> Note: In the entire project we are using `Julia Version 1.10.3 (2024-04-30)`.

---

## Overview

The script uses the following packages:

Julia:
- **Yao**: The main framework for our implementation.
- **Flux**: Provides the classical part of the VQE.
- **PyCall**: Used for calling Python functions from the Julia language.
- **Optim**: Provides the classical optimizer used for finding the ground state. 
- **Plots**: Used for plotting the energy curve. 

Python:
- **numpy**: For numerical computations.
- **openfermion**: For molecule & hamiltonian creation.
- **openfermionpyscf**: For molecule creation. 

## Key Functions

#### `vqe_calculation(bond_len)`
Performs the VQE to find the minimum energy of the molecule at the `bond_len` distance. 

#### Parameters

- `bond_len`: The distance between the 2 hydrogen atoms.

#### Returns

- `emin_vqe`: the minimum energy at the given `bond_len`. 

#### `vqe(iter=1)`
The function that finds the gound state energy of the molecule.

#### Parameters

- `iter`: The amount of iterations the VQE will perform. `vqe()` will average the results from all the iterations. 

## Execution

To execute the code you simply have to call `vqe()` (with the number of iterations you want to perform). `vqe(5)` will run the script 5 times. 

## Key Sections

### Initialization

- **Import Packages**: Import the [packages](#overview).
- **Molecule Definition**: Define the hydrogen molecule. 

> Note: Make sure you are able to run [PySCF](https://pyscf.org/install.html) on your machine (See install requirements).
> Make sure you correctly install [PyCall](https://github.com/JuliaPy/PyCall.jl) and link your python executable. 

### VQE setup
- **Optimizer**: Choose a optimizer. (Currently `Optimise.ADAM()`)
- **Search function**: Choose a classical search function. (Currently `GoldenSection()`)
- **`niter`**: `niter` (default = 2500) will change the amount of iterations the VQE will perform per measurement. Increasing will result in more accurate results but longer computation times. 
- **`isapprox`**: `isapprox` is a comparison to see if the results are within tolerance (Currently 1e-3). Changing this will change the "strictness" of the VQE making it more accurate but might result in errors. Increasing the `niter` might resolve these errors. 

---

## Versions

Here is a list of the used package versions:

Julia:
- **Yao**: v0.9.0
- **Flux**: v0.14.15
- **Optim**: v1.9.4
- **Plots**: v1.40.4
- **PyCall**: v1.96.4

Python:
- **openfermion**: v1.6.1
- **openfermionpyscf**: v0.5
- **numpy**: v1.26.4