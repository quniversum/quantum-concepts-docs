# Quantum Tunneling: Mechanisms & Hardware Applications

**Module:** Core Physics <br>
**Prerequisites:** Wave-Particle Duality <br>
**Status:** Nobel-Winning Concept 🏆

## Overview

Quantum Tunneling is a quantum mechanical phenomenon where a subatomic particle passes through a potential energy barrier that it theoretically does not have enough energy to surmount.

In classical mechanics (Newtonian), a ball without enough energy to roll over a hill will roll back. In quantum mechanics, the ball has a non-zero probability of appearing on the other side of the hill.

## The Mechanism

Tunneling occurs because of the **Wave Function** ($\Psi$).

1.  A particle is not a discrete point but a probability wave.
2.  When this wave encounters a barrier, it does not abruptly end.
3.  The "tail" of the wave extends _through_ the barrier (evanescent wave).
4.  If the barrier is thin enough, a portion of the wave emerges on the other side, meaning the particle has "tunneled" through.

> **⚠️ System Limit:** As transistors shrink (7nm, 5nm, 3nm processes), quantum tunneling becomes a significant source of **current leakage**, leading to heat generation and power loss in modern CPUs.

## Real-World Application: Flash Memory (NAND)

While tunneling is a nuisance in CPU logic gates, it is the fundamental operating principle of Non-Volatile Memory (SSDs, USB Drives).

### How Data is Saved (The Write Cycle)

- **The Floating Gate:** A trap for electrons, isolated by an oxide barrier.
- **The Action:** A high voltage is applied, giving electrons enough energy to **tunnel** through the oxide barrier and get trapped in the gate.
- **The State:** Trapped electrons = `0`. Empty gate = `1`.

Without quantum tunneling, modern long-term storage (SSDs) would not exist.

## Future Implications

- **Scanning Tunneling Microscopes (STM):** Using tunneling current to map atomic surfaces.
- **Quantum Annealing:** Using tunneling to escape "local minima" in optimization problems (finding the best solution faster than classical algorithms).
