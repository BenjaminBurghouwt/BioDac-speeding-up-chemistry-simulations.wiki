## Table of Contents

1. [Overview](#overview)
2. [State Energy Calculations using VQE](#state-energy-calculations-using-vqe)
3. [VQE Test Script Results](#vqe-test-script-results)

---

> [Official Qiskit Nature documentation](https://qiskit-community.github.io/qiskit-nature/)

> For detailed code examples check the qiskit folder in this project, additional documentation can be found [here](qiskit-nature-code-docs).

> Note: In the entire project we are using `qiskit version 1.1.0` and `qiskit-nature version 0.7.2`

## Overview
**Qiskit Nature** is an open-source framework which supports solving quantum mechanical natural science problems using quantum computing algorithms. This includes finding ground and excited states of electronic and vibrational structure problems, measuring the dipole moments of molecular systems, solving the Ising and Fermi-Hubbard models on lattices, and much more.

This Python framework is designed for generic users — ranging from quantum computing experts to more applied, domain expert researchers — to investigate and simulate problems in natural sciences using quantum algorithms. Qiskit Nature’s modularity and its wide composition of different modules ensures its extensive capabilities to address complex problems in physics, chemistry and biology. 

> From the wide range of applications Qiskit offers we only focussed on finding states of electronic and vibrational structure of the hydrogen molecule. 

Here follow some points we noticed when working with Qiskit Nature:

1. **Open-source:** Qiskit is an open-source software development framework with a large and active community and has all the benefits that come with.

2. **Documentation:** Qiskit Nature boasts comprehensive documentation, making it easy for users to understand its functionalities, features, and how to integrate them into their projects. The documentation is also being updated regularly and many examples on how to get started are provided.

3. **Ease of use:** Due to the comprehensive documentation and large emphasis on user experience, Qiskit Nature offers intuitive interfaces and APIs. The framework is also designed to seamlessly integrate into Python projects, allowing for effective hybrid solutions.

4. **Limited availability on real Quantum Computers:** Access to real quantum hardware is currently limited, and most users must rely on simulators to test and develop their programs.

---

<br>

## State Energy Calculations using VQE

> For examples with detailed documentation check the .ipynb files in the qiskit folder <br>
> Ground state energy calculations: `src/qiskit/qiskit_nature_ground_state_vqe.ipynb` <br>
> Excited states energy calculations: `src/qiskit/qiskit_nature_excited_state_vqe.ipynb` <br>

One of the best aspects of using Qiskit Nature for state energy calculations is its ease of use, particularly with the Variational Quantum Eigensolver (VQE). The initial step in finding either the ground or excited energy states of a molecular system is defining the system by creating a Hamiltonian. This is a complex mathematical challenge, especially when mapping it to qubits for quantum computation.

In Qiskit Nature, you can define the molecular structure and the ansatz you want to use in a programmatically intuitive and straightforward way. This simplifies the setup of VQE calculations or any other algorithm you wish to apply to your Hamiltonian, Qiskit Nature has many build in you could use. Examples are, creating Lattice models or finding binding energies between protons and neutrons. 

With some programming experience and a basic understanding of mathematics, physics, and chemistry, you will find the documentation helpful and be able to determine the ground or excited energy states of a system with relative ease.

---

<br>

## VQE Test Script Results

This test script runs the Variational Quantum Eigensolver (VQE) algorithm multiple times to evaluate average efficiency and accuracy.

> Test/evaluations script: `src/qiskit/qiskit_nature_evaluation.py`

### Summary

> Note: The Jordan-Wigner mapper is used here. For more information on mappers and their impact go to [Qiskit Nature Mappers](Qiskit-Nature-Mapper-Optimization).

- **Total Runs:** 50
- **Average Computation Time per Run:** 5.057327847480774 seconds

### Accuracy Metrics

- **Largest Deviation from Exact Result (Distance):** 6.066532103332634e-07 Angstrom
- **Largest Deviation from Exact Result (Energy):** 5.735789621041931e-11 Hartree

### Best VQE Result

- **Interatomic Distance:**
  - Computed: 0.7348645578016573 Angstrom
  - Exact: 0.7348651644548676 Angstrom
- **Energy:**
  - Computed: -1.1373060511647608 Hartree
  - Exact: -1.1373060512221187 Hartree

### Performance Metrics

- **Average RAM Usage:** 0.20318027776 GB
- **Average Python CPU Usage:** 100.7061224489796%
- **Average Total CPU Usage:** 15.054%

### Findings

1. **Accuracy of Results:**
   - The deviations from the exact values for both interatomic distance and energy are extremely small. Specifically, the largest deviation in distance is on the order of \(10^{-7}\) Angstrom, and the largest deviation in energy is on the order of \(10^{-11}\) Hartree. This indicates that the VQE algorithm is highly accurate in finding the ground state properties of the molecular system tested.

2. **Performance Metrics:**
   - The average computation time per run is approximately 5.06 seconds. This is reasonable given the complexity of VQE calculations and it being a simulation.
   - The average RAM usage is around 0.203 GB, which is efficient and suggests that the algorithm is not excessively memory-intensive.
   - The average Python CPU usage is over 100%, indicating that the script likely utilizes multiple CPU cores effectively. However, the average total CPU usage is 15.054%, suggesting that while the Python process is heavily using its allocated CPU time, the overall system load remains moderate.

3. **Impact of Monitoring Tools:**
   - The computation time is higher due to the overhead from printing the progress bar and tracking CPU usage. Without these monitoring features, the computation time could be lower.

### Conclusion

The VQE algorithm implemented in the script shows excellent accuracy and efficient performance. The minor deviations from exact results confirm the reliability of Qiskit Nature for quantum chemistry simulations. The resource usage is within acceptable limits, making it suitable for practical applications on standard computational hardware. The findings support the effectiveness of VQE for accurate molecular energy calculations.

> The below results are ran under optimized circumstances (enough power, few background processes, etc.)

![Screenshot_2024-05-14_at_14.48.16](uploads/5a3d68ce73ffd69cea83e2439c83d4aa/Screenshot_2024-05-14_at_14.48.16.png)
