# quantum-computing-week1

## Task 1
1. Differences between classical and quantum computing

| DIMENSION | CLASSICAL COMPUTING | QUANTUM COMPUTING |
| :--- | :--- | :--- |
| Basic Unit | Bit (0 or 1) | Qubit (α&#124;0⟩ + β&#124;1⟩) |
| State Representation | **Discrete binary values** | **Complex** vector in Hilbert space |
| Operations | Logic gates (AND, OR, NOT) | **Reversible** unitary gates (H, X, Z) |
| Readout / Output | **Deterministic** bit values | **Probabilistic** measurement outcomes |
| Key Physical Effects | **Voltage** / switch states | **Superposition**, **interference**, **entanglement** |
| When Amplitudes Meet | No phase cancellation | **Constructive** (same sign: amplitudes add, outcome becomes more likely) & **Destructive** (opposite sign: amplitudes cancel, outcome becomes impossible); goal is to cancel wrong answers and add the right answer |
| Why That Is Powerful (Parallelism & Bias) | Parallelism requires separate hardware/runs; you can read out the full state directly | **Parallel by default:** One gate on n qubits updates all 2<sup>n</sup> amplitudes in one step (the array is the parallelism). **Cannot read it out:** Measurement gives only one bit, so most of the work is invisible. **The work is interference:** |
| Best Suited For | Everyday apps, databases, UI | Simulation, factoring, structured search |

2. Definition of qubit and qubit vs. classical bit

A **qubit** is the basic unit of quantum information, physically realized by a two-level quantum system (like an electron spin, a superconducting transmon, or a trapped ion) whose state is described as a normalized superposition of two basis states, |ψ⟩ = α|0⟩ + β|1⟩ where |α|² + |β|² = 1

Where a classical bit is a **definite binary value** you can inspect without breaking it, a qubit is a **coherent state vector** whose complex amplitudes (α and β) carry both magnitude and relative phase—yet still funnels down to **1 classical bit** on measurement.

### Breaking Down the Slide

* **Basis states (|0⟩ and |1⟩):** The two discrete reference modes (analogous to classical `0` and `1`) that also serve as the discrete readout channels when measured in that basis.


* **Amplitudes (α and β):** Complex numbers—not just probabilities—so their relative timing/phase can interfere constructively or destructively before readout.


* **Normalization (|α|² + |β|² = 1):** Keeps the state on the unit sphere so total detection probability always equals $100\%$.



### Qubit vs. Classical Bit (In Physical Terms)

* **Storage & continuity:** A classical bit sits in one of two macroscopically distinct states (`0` or `1`). A qubit can be continuously rotated through a 2D complex state space (tilt and relative phase) before measurement.


* **Readout & back-action:** Reading a classical bit is passive and deterministic. Measuring a qubit is probabilistic, returns only one bit (`0` or `1`), and projects/disturbs the state.


* **How they combine:** Classical bits combine via Boolean logic and independent probability distributions. Qubits combine via reversible unitary gates, **interference** (amplitudes meeting), and **entanglement**, so computation works by shaping the odds before you look.

3. Superposition

Hadamard states:|+⟩ = (|0⟩ + |1⟩)/√2 and |−⟩ = (|0⟩ − |1⟩)/√2

4. 
