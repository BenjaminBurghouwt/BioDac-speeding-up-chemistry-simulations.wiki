# WIP

### Overview
In this chapter, we detail our experience and findings from integrating our quantum computing project with Quantum Inspire (QI). This section provides insights into the differences between local simulations and using QI backends, code adjustments needed for compatibility, and how to run on Starmon-5.

### Adjusting Code for Quantum Inspire
Due to the inability in Qiskit Nature to select and transpile for specific backends, as well as the inability to isolate the classical solver, we cannot run Qiskit Nature code directly on a Quantum Inspire backend. Therefore, we created a manual VQE script that can be executed on a Quantum Inspire backend. We still leverage certain features from Qiskit Nature, namely the driver (for creating the Hamiltonian from a molecule) and ansatz, which significantly simplifies our workflow.

- The manual VQE script can be found here: `qiskit/qiskit_manual_vqe.ipynb`
- Additional information on the manual VQE: [IMB Learning VQE](https://learning.quantum.ibm.com/tutorial/variational-quantum-eigensolver#step-1-map-classical-inputs-to-a-quantum-problem)
- Useful documentation for using Qiskit Nature code and Qiskit code alongside each other: [Qiskit Nature Migration Guides](https://qiskit-community.github.io/qiskit-nature/migration/index.html)

Instructions for running this code on a QI backend are provided in the `qiskit/qiskit_quantum_inspire.ipynb` file.

The manual VQE is noticeably slower and less accurate than the Qiskit Nature VQE, despite using an identical ansatz. This highlights the significant optimizations that Qiskit Nature performs under the hood. A comparison between the two VQEs is illustrated in the image below.

![Screenshot_2024-06-23_at_11.27.36](uploads/36e368ae9b78af81398a0988af0ad0c9/Screenshot_2024-06-23_at_11.27.36.png)

Due to its variational nature, the manual VQE shows virtually no difference in results between running on a local simulator versus a QI (simulator) backend.

Using the tapered Parity Mapper, a single calculation on the QI (simulator) backend took approximately 0.082 seconds, with an average of 42 calculations totaling 3.444 seconds. However, due to API overhead and queues, the total time could range from 30 to 120 seconds, even when utilizing the IBM Runtime Sessions function designed for such problems.

## Starmon-5
Starmon-5 is a real quantum computer available on QI backends, featuring 5 qubits arranged in a star pattern.
Availability of the Starmon-5 backend is quite limited, often unavailable for use. When using this quantum computer, users are placed in a queue with throttling that allows only two calculations every 3-6 minutes. This severely impacts algorithms requiring a minimum of 40 calculations.

Furthermore, the Starmon-5 backend mandates exactly 5 qubits, necessitating modifications to the Hamiltonian to fit within a 5-qubit circuit. Consequently, we are unable to use the Qiskit Nature ansatz and instead employ `EfficientSU2` from `qiskit.circuit.library` to create the ansatz. These changes significantly reduce optimization in the ansatz, resulting in a higher circuit depth compared to the single-gate circuit seen in `qiskit/qiskit_manual_vqe.ipynb`. A single calculation on QI's Starmon-5 takes approximately 1 second (average of 42 calculations with tapered parity mapper).

For instructions on adapting the code to accommodate 5 qubits in the circuit, refer to `qiskit/qiskit_quantum_inspire.ipynb`.

Primarily due to throttling on the Starmon-5 backend, it is not well-suited for VQE.

![Screenshot_2024-06-27_at_07.32.35](uploads/f9917bc196fc8e59f50a7d08df167d7a/Screenshot_2024-06-27_at_07.32.35.png)

Running the circuit suited for Starmon-5 highlights a new major problem, the complexity and added parameters greatly increases the amount of iterations required before the cost function returns. Using the tapered Parity Mapper, 1 qubit, around 20 iterations is enough. Adding qubits to the hamiltonian extends this to around 350. Making the VQE even less suitable for the Quantum Inspire backends.

![Screenshot_2024-06-27_at_07.49.18](uploads/22c68e7e2f4a6b014fa20a652a991aac/Screenshot_2024-06-27_at_07.49.18.png)
![output_unhappy](uploads/078b4f5ec1779f539c96ca7c59fa6f93/output_unhappy.png)

When sufficient results from Starmon-5 are in they will be placed here.

---


Manual VQE results with bond length 0.735 Ångström (local simulator)
![SIM_tapered_result](uploads/df98ef034b491efa51744a49f635a46d/SIM_tapered_result.png)
![Screenshot_2024-06-23_at_21.53.31](uploads/39ac349ed7999220a27539dc88a78d3a/Screenshot_2024-06-23_at_21.53.31.png)


---


Manual VQE results with bond length 0.735 Ångström (Quantum Inspire simulator)

1.
![QI_tapered_results](uploads/b900e965474370067347e0a54ec968da/QI_tapered_results.png)
![QI_tapered_result](uploads/030a898b8f3b4cf2e5cf30d589f08b79/QI_tapered_result.png)

---

2.
![QI_tapered_results2](uploads/29012dda9c8da38d0b4f21f18996f2c0/QI_tapered_results2.png)
![QI_tapered_result2](uploads/cdbaa84eb6ea38c55d410fe69a3d66d6/QI_tapered_result2.png)