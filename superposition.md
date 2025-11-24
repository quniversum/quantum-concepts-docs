# Superposition: The Logic of Qubits

**Module:** Fundamentals
**Prerequisites:** Binary Logic (0/1)
**Key Concept:** State Vectors ($\Psi$)

## Introduction

In classical computing, the fundamental unit of information is the **Bit**, which exists in a deterministic state of either `0` or `1`. In quantum mechanics, the fundamental unit is the **Qubit**.

Unlike a bit, a qubit can exist in a state of **Superposition**, representing a linear combination of both `0` and `1` simultaneously until it is measured.

## Data Structure Comparison

| Feature            | Classical Bit            | Quantum Qubit                           |
| :----------------- | :----------------------- | :-------------------------------------- | ---------------- | --------- |
| **State**          | `0` **OR** `1`           | $\alpha                                 | 0\rangle + \beta | 1\rangle$ |
| **Determination**  | Deterministic            | Probabilistic                           |
| **Visual Analogy** | A coin flat on the table | A spinning coin (Heads & Tails at once) |

## The Measurement Problem (Observer Effect)

Superposition is fragile. Interaction with the environment (measurement) causes the wave function to **collapse** into a single definite state.

### Case Study: Schrödinger's Cat

This thought experiment illustrates the counterintuitive nature of macroscopic superposition.

1.  **System:** A cat in a sealed box with a radioactive atom and a poison mechanism.
2.  **State:** Until the box is opened (measured), the atom is _both_ decayed and not decayed.
3.  **Result:** Therefore, the cat is theoretically **Dead AND Alive** simultaneously.
4.  **Collapse:** Opening the box forces nature to choose one reality.

> **⚠️ Engineering Constraint:** In quantum computer architecture, this "collapse" is the primary challenge. Stray radiation, heat, or vibration can "observe" the qubits, causing them to collapse before the calculation is finished. This error is known as **Decoherence**.
