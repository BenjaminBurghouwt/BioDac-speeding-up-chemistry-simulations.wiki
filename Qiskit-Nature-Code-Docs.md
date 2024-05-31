This documentation provides an extensive overview of a Python script and associated Jupyter notebooks designed to perform quantum computing calculations on a hydrogen molecule (H₂) using Qiskit Nature. The primary goal is to evaluate the effectiveness of the Variational Quantum Eigensolver (VQE) algorithm in comparison to the exact solutions provided by the NumPyMinimumEigensolver.

The documentation is divided into three main sections:

- [Qiskit Nature Evaluation Script](#qiskit-nature-evaluation-script): Detailed explanations of the script’s functions, its execution, and performance evaluation metrics.
- [Ground State VQE Calculations Notebook](#ground-state-vqe-calculations): Step-by-step guide on calculating the ground state energy of H₂ using the VQE algorithm.
- [Excited State VQE Calculations Notebook](#excited-state-vqe-calculations): Instructions on computing the excited state energies of H₂ using VQE.

> Note: In the entire project we are using `qiskit version 1.0.2` and `qiskit-nature version 0.7.2`

---

# Qiskit Nature Evaluation Script

This section provides comprehensive documentation for the Qiskit Nature evaluation script, which uses quantum computing to calculate the ground state and excited states of a hydrogen molecule (H₂) at varying distances. The performance of the Variational Quantum Eigensolver (VQE) algorithm is compared with the exact solutions from the NumPyMinimumEigensolver.

## Overview

The script leverages the following key libraries:

- **Qiskit Nature**: For quantum computing tasks related to molecular simulations.
- **Qiskit Algorithms**: For implementing the VQE algorithm.
- **NumPy**: For numerical computations.
- **SciPy**: For optimization tasks required by the VQE algorithm.
- **psutil**: For retrieving system performance metrics such as CPU and memory usage.
- **tqdm**: For progress bar visualizations during computations.
- **os**: For interacting with the operating system.

## Key Functions

#### `calculate_pc_usage(process)`

This function retrieves the CPU and memory usage of the current process.

#### Parameters

- `process`: The current process.

#### Returns

- `cpu_usage`: The CPU usage of the current process.
- `total_cpu_usage`: The total CPU usage.
- `memory_usage_gb`: The memory usage of the current process in GB.

#### `numpy_eigensolver(distance)`

This function calculates the ground state energy of an H₂ molecule using the NumPyMinimumEigensolver.

#### Parameters

- `distance`: The distance between the two hydrogen atoms.

#### Returns

- `total_energy`: The total energy of the ground state at a given interatomic distance.

#### `vqe_calculation(distance)`

This function calculates the ground state energy of an H₂ molecule using the VQE algorithm.

#### Parameters

- `distance`: The distance between the two hydrogen atoms.

#### Returns

- `total_energy`: The total energy of the ground state at a given interatomic distance.

#### `run_vqe_calculations(num_iterations=3)`

This function runs the VQE calculations multiple times and compares the results with the exact solutions provided by the NumPyMinimumEigensolver.

#### Parameters

- `num_iterations`: The number of times to run the VQE calculations (default is 3).

#### Outputs

- Prints the largest deviation from the exact result (in terms of interatomic distance and energy).
- Prints the average computation time.
- Prints performance metrics such as average RAM usage, average Python CPU usage, and average total CPU usage.

Example results can be found [here](qiskit-nature#vqe-test-script-results).

## Execution

To execute the script, the `main()` function is called, which in turn calls the `run_vqe_calculations(num_iterations=50)` function to run the VQE calculations 50 times.

## Additional Documentation

Detailed documentation and examples can be found in the following Jupyter notebooks:

- **Ground State VQE Calculations**: `src/qiskit/qiskit_nature_ground_state_vqe.ipynb`
- **Excited State VQE Calculations**: `src/qiskit/qiskit_nature_excited_state_vqe.ipynb`

These notebooks contain in-depth explanations and implementations of VQE calculations for both ground and excited states, offering further insights and practical examples.

---

# Ground State VQE Calculations

(`src/qiskit/qiskit_nature_ground_state_vqe.ipynb`)

This notebook demonstrates how to perform VQE calculations to find the ground state energy of a hydrogen molecule (H₂) using Qiskit Nature.

## Key Sections

### Initialization

- **Import Libraries**: Import necessary libraries such as Qiskit Nature, Qiskit Algorithms, NumPy, and SciPy.
- **Molecule Definition**: Define the hydrogen molecule with the desired interatomic distance.

### VQE Algorithm Setup

- **Hamiltonian Construction**: Construct the Hamiltonian for the H₂ molecule.
- **Initial State**: Set up the initial state for the VQE algorithm.
- **Optimizer**: Choose an optimizer (e.g., COBYLA, SLSQP).
- **Variational Form**: Define the variational form (e.g., UCCSD).

### Execution

- **Run VQE**: Execute the VQE algorithm to find the ground state energy.
- **Result Analysis**: Analyze and print the results, comparing with the exact solution if available.

## Outputs

- **Ground State Energy**: The calculated ground state energy using VQE.
- **Exact Solution**: The exact ground state energy for comparison.

---

# Excited State VQE Calculations

(`src/qiskit/qiskit_nature_excited_state_vqe.ipynb`)

This notebook demonstrates how to perform VQE calculations to find the excited states of a hydrogen molecule (H₂) using Qiskit Nature.

## Key Sections

### Initialization

- **Import Libraries**: Import necessary libraries such as Qiskit Nature, Qiskit Algorithms, NumPy, and SciPy.
- **Molecule Definition**: Define the hydrogen molecule with the desired interatomic distance.

### VQE Algorithm Setup

- **Hamiltonian Construction**: Construct the Hamiltonian for the H₂ molecule.
- **Initial State**: Set up the initial state for the VQE algorithm.
- **Optimizer**: Choose an optimizer (e.g., COBYLA, SLSQP).
- **Variational Form**: Define the variational form (e.g., UCCSD).

### Excited State Calculation

- **Excited State Methods**: Implement methods for finding excited states (e.g., qEOM).
- **Run VQE**: Execute the VQE algorithm to find the excited state energies.
- **Result Analysis**: Analyze and print the results, comparing with the exact solution if available.

## Outputs

- **Excited State Energies**: The calculated excited state energies using VQE.
- **Exact Solution**: The exact excited state energies for comparison.

---