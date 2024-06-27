## Table of Contents

1. [Overview](#overview)
2. [State Energy Calculations using VQE](#state-energy-calculations-using-vqe)
3. [VQE Test Results](#vqe-test-results)

---

> For detailed code examples check the julia folder in this project, additional documentation can be found [here](julia-code-docs).

> Note: In the entire project we are using `Julia Version 1.10.3 (2024-04-30)` with `Yao v0.9.0`.

## Overview
Julia is a open source programming language which is generally used for scientific computing and science. It has many packages available for many different purposes and is also able to use labraries from Python, R, C/Fortran, C++, and Java. 

Yao is an open source framework designed for quantum computation & quantum algorithm design. Yao is a tool for students and researchers to explore quantum computing and is mainly focused around extensibility and efficiency.

---

## State Energy Calculations using VQE
> For examples with detailed documentation check the .ipynb files in the julia folder <br>
> Ground state energy calculations: `src/julia/JuliaVQE.ipynb` <br>

Here we used a modified version of the Variational Quantum Eigensolver of QuantumBFS/QuAlgorithmZoo.jl found [here](https://github.com/QuantumBFS/QuAlgorithmZoo.jl/tree/master/examples/VQE_openfermion).

## VQE Test Results

> Exact measurements were done at: `src/qiskit/qiskit_nature_evaluation.py`. Comparisons were done manually.

### Summary

- **Total Runs:** 5
- **Computation Time per Run:** in ± 5 seconds

### Accuracy Metrics

- **Largest Deviation from Exact Result (Distance):** 1.37151469836e-05 Ångstrom
- **Largest Deviation from Exact Result (Energy):** 2.85392998123e-09 Hartree

### Best VQE Result

- **Interatomic Distance:**
  - Computed: 0.734851576192 Angstrom
  - Exact: 0.7348651644548676 Angstrom
- **Energy:**
  - Computed: -1.13730604836 Hartree
  - Exact: -1.1373060512221187 Hartree