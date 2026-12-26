# RSA
QAOA-Based Integer Constraint Optimization

Overview

This project explores the application of the Quantum Approximate Optimization Algorithm (QAOA) to a small integer constraint optimization problem using PennyLane.

The objective is to identify integer pairs ((k,n)) satisfying:

[
k(n+1)=21
]

The problem is encoded into a binary representation using six qubits and formulated as a cost Hamiltonian.

Mathematical Formulation

The objective function is defined as:

[
C(k,n) = [k(n+1)-21]^2
]

The goal is to minimize this cost function:

[
\min_{k,n} C(k,n)
]

where both integers are represented using three qubits:

[
0 \leq k,n \leq 7
]

The cost Hamiltonian is constructed using Pauli-Z and Identity operators.

Methodology

The implementation follows these steps:

1. Binary encoding of integer variables using qubits.
2. Construction of the cost Hamiltonian.
3. Definition of the QAOA cost and mixer layers.
4. Random initialization of variational parameters.
5. Classical optimization using the Adam optimizer.
6. Measurement of computational basis probabilities.
7. Identification of candidate solutions with minimum cost.

Technologies

- Python
- PennyLane
- NumPy
- Quantum Circuit Simulation
- QAOA
- Variational Optimization

Algorithm Configuration

Parameter| Value
Number of qubits| 6
QAOA depth (p)| 2
Optimizer| Adam
Optimization steps| 120
Simulator| default.qubit

Expected Feasible Solutions

Within the selected 3-bit encoding, the constraint has the following solutions:

- (k=3,\ n=6)
- (k=7,\ n=2)

These correspond to zero-cost solutions of the objective function.

Project Status

Experimental implementation and exploration of QAOA for integer constraint optimization.

Further work will investigate parameter initialization, optimization performance, circuit depth, and scalability.

Author

Parsa Maleki

GitHub: "parsa-maleki-1" (https://github.com/parsa-maleki-1)
