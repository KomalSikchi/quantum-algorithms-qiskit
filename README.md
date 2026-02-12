##  Implementation and Analysis of Fundamental Quantum Algorithms using Qiskit

###  Overview

This project implements and analyzes foundational quantum algorithms using the Qiskit framework. The objective is to demonstrate core quantum mechanical principles such as superposition, entanglement, phase kickback, and amplitude amplification through practical simulation.

The following algorithms were implemented:

* Superposition & Measurement
* Bell State (Entanglement)
* Deutsch–Jozsa Algorithm
* Grover’s Search Algorithm (2-qubit)

All simulations were performed using Qiskit Aer simulator in Google Colab.

---

## 1. Superposition

A Hadamard gate was applied to a single qubit initialized in |0⟩:

[
H|0⟩ = \frac{|0⟩ + |1⟩}{\sqrt{2}}
]

Measurement results confirmed approximately 50–50 probability distribution, validating the Born rule.

---

##  2. Bell State (Entanglement)

Using a Hadamard + CNOT gate:

[
\frac{|00⟩ + |11⟩}{\sqrt{2}}
]

Measurement results showed strong correlation between qubits, confirming quantum entanglement.

---

## 3. Deutsch–Jozsa Algorithm

Implemented for a 2-qubit input system.

Objective:
Determine whether a Boolean function is constant or balanced using a single quantum query.

Results:

* Output |00⟩ → Constant
* Output ≠ |00⟩ → Balanced

This demonstrates quantum parallelism and deterministic classification.

Classical complexity:
[
O(2^{n-1}+1)
]

Quantum complexity:
[
O(1)
]

---

##  4. Grover’s Search Algorithm (2-Qubit System)

Database size: 4 states
Target state: |11⟩

Steps:

1. Initialize uniform superposition
2. Apply phase oracle
3. Apply diffusion operator
4. Measure

Result:
Probability amplification observed for target state after one Grover iteration.

Theoretical optimal iterations:

[
\frac{\pi}{4}\sqrt{N}
]

For N = 4 → 1 iteration

Measurement results showed near 100% probability for the marked state.

---

##  Tools Used

* Python
* Qiskit
* Qiskit Aer
* Matplotlib
* Google Colab

---

##  Key Concepts Demonstrated

* Superposition
* Entanglement
* Quantum Parallelism
---

##  Notebook

Google Colab Notebook:
[(https://colab.research.google.com/drive/1-4KiRTAtDgSV7TIplzhLFG53XXcvwqIN?usp=sharing)]

---

## Future Extensions

* Extension to 3-qubit Grover search
* Noise analysis using real IBM hardware
* Comparison of simulator vs real quantum device
* Quantum Fourier Transform implementation

---

## Abstract

This project presents the implementation and analysis of fundamental quantum algorithms using Qiskit. By simulating superposition, entanglement, Deutsch–Jozsa, and Grover’s search algorithm, the study demonstrates how quantum computation leverages interference and amplitude amplification to outperform classical approaches.

---

## Introduction

Quantum computation utilizes quantum mechanical phenomena such as superposition and entanglement to perform computational tasks more efficiently than classical systems. This project explores foundational algorithms that highlight these advantages.

---

## Mathematical Background

A qubit state is represented as:

[
|\psi⟩ = \alpha|0⟩ + \beta|1⟩
]

where:

[
|\alpha|^2 + |\beta|^2 = 1
]

Unitary operations evolve quantum states:

[
|\psi'⟩ = U|\psi⟩
]

Measurement collapses the state according to the Born rule.

---

## Deutsch–Jozsa Algorithm

The algorithm exploits quantum parallelism by evaluating a Boolean function over all inputs simultaneously. Using interference patterns, it determines whether the function is constant or balanced in a single query.

---

## Grover’s Algorithm

Grover’s algorithm amplifies the probability amplitude of a marked state using iterative reflections:

1. Phase inversion of target
2. Reflection about mean (diffusion)

After optimal iterations:

[
O(\sqrt{N})
]

complexity is achieved, providing quadratic speedup over classical search.

---

## Results

Simulations confirmed:

* Equal probability distribution in superposition
* Correlation in entangled states
* Deterministic classification in Deutsch–Jozsa
* Probability amplification in Grover’s algorithm

---

