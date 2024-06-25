## Quantum Mapper

In quantum computing, mapping fermionic operators to qubit operators is a crucial step in simulating quantum systems, particularly in quantum chemistry and materials science. This process is essential for representing the fermionic Hamiltonian on a quantum computer. Three common mappers are the Jordan-Wigner Mapper, Parity Mapper, and Parity Mapper with Tapering. Each has its unique approach to mapping and offers different advantages.

### 1\. Jordan-Wigner Mapper

The Jordan-Wigner transformation is one of the oldest and most straightforward methods to map fermionic operators to qubit operators. This mapper translates each fermionic mode directly into a qubit.

#### Characteristics:

- **Direct Mapping:** Each fermionic mode corresponds to a single qubit.
- **Complexity:** The number of qubits scales linearly with the number of fermionic modes.
- **Advantages:** Simple to understand and implement.
- **Disadvantages:** Can lead to long strings of Pauli operators, which may increase the circuit depth and complexity.

#### Circuit:

![JordanWignerMapper](uploads/6e5ee723f0c7b42b2fdb53c869eabc12/JordanWignerMapper.png)

### 2\. Parity Mapper

The Parity Mapper transforms fermionic operators to qubit operators while keeping track of the parity (even or odd) of the number of fermions. This method is beneficial in reducing the complexity of certain operations.

#### Characteristics:

- **Parity Representation:** Utilizes the parity of fermionic modes.
- **Complexity:** Reduces the number of Pauli strings compared to Jordan-Wigner but still scales linearly with the number of modes.
- **Advantages:** Can simplify certain types of interactions, potentially reducing circuit depth.
- **Disadvantages:** Requires more complex transformation rules compared to Jordan-Wigner.

#### Circuit:

![ParityMapper](uploads/45a0cfac08cddb6522b401cf37b9b931/ParityMapper.png)

### 3\. Parity Mapper with Tapering

This mapper builds on the Parity Mapper by incorporating a technique called tapering, which reduces the number of qubits required by leveraging symmetries in the hamiltonian (such as conserved quantities).

#### Characteristics:

- **Symmetry Utilization:** Uses symmetries to reduce qubit count.
- **Complexity:** Fewer qubits required, which can significantly reduce circuit complexity.
- **Advantages:** More efficient in terms of qubit usage and can lead to shallower circuits.
- **Disadvantages:** Requires identification of symmetries and more complex initial setup.

#### Circuit:

![TaperedParityMapper](uploads/b5fc7ccb52977a82cf55dff4d162411a/TaperedParityMapper.png)

### Conclusion

The Jordan-Wigner Mapper is straightforward but can lead to complex circuits. The Parity Mapper offers some complexity reduction, and the Parity Mapper with Tapering provides the most significant qubit reduction by exploiting symmetries.

Qiskit Nature has these mappers build in which allows for incredible ease of use. Applying the Parity Mapper with Tapering gives us a large increase in efficiency without losing accuracy.

> The below results are ran under normal circumstances.

### Jordan-Wigner Mapper
![Screenshot_2024-06-25_at_14.02.25](uploads/cc487b22a7ed889d0c4f280ea5e553af/Screenshot_2024-06-25_at_14.02.25.png)

### Parity Mapper
![Screenshot_2024-06-25_at_14.03.01](uploads/d79b1f9fd1f853a6fd12ecbc783b97f2/Screenshot_2024-06-25_at_14.03.01.png)

### Tapered Parity Mapper
![Screenshot_2024-06-25_at_14.03.27](uploads/0fa5a2d2b79622dcb63d9ddbee56af2c/Screenshot_2024-06-25_at_14.03.27.png)