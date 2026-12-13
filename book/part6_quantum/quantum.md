# Quantum Computing

```{admonition} Class 6 · February 18, 2027
:class: note
**Related textbook chapter:** de Castro (2006), Chapter 10 (*Quantum Computing*), extended with notes on quantum-inspired and variational algorithms that postdate the book.
**Notebook:** [NB06 Quantum and quantum-inspired algorithms](../notebooks/NB06_quantum_algorithms.ipynb) · **Chapter project:** CP5, assigned in Canvas.
```

## Learning objectives

By the end of this class, students should be able to:

1. Explain the principles of quantum mechanics used in computing: superposition, tensor products, entanglement, unitary evolution, measurement, and the no-cloning theorem.
2. Describe qubits, quantum gates, and quantum circuits using Dirac notation.
3. Explain quantum parallelism and how the Deutsch-Jozsa and Grover algorithms exploit interference.
4. Describe three ways in which quantum computing meets natural computing: quantum-inspired evolutionary algorithms, quantum annealing, and variational quantum algorithms such as QAOA.
5. Build and simulate small circuits in Qiskit.

## Motivation

Quantum computing belongs to the third branch of natural computing: it uses a natural medium, the physics of quantum systems, to process information. Two arguments made it a research field. First, miniaturization: as logic gates shrink toward the atomic scale, quantum effects can no longer be ignored, so they may as well be used. Second, and more fundamental, Richard Feynman observed in 1982 that classical computers seem unable to simulate quantum systems efficiently, and suggested that a computer built from quantum components could. David Deutsch formalized the universal quantum computer in 1985, and Peter Shor's 1994 algorithm for factoring integers in polynomial time showed that quantum computers could solve a problem believed to be hard for classical ones.

Quantum computing matters to this course for a second reason. Its concepts (superposition, interference, measurement, tunneling) have inspired new classes of natural computing algorithms that run on classical hardware, and current quantum devices are often used together with classical optimizers, including evolutionary and swarm algorithms. These hybrids are the subject of one of the two research tracks.

## Principles of quantum mechanics for computing

**Dirac notation and state vectors.** The state of a quantum system is a unit vector in a complex vector space, written as a *ket* $|\psi\rangle$. Its conjugate transpose is the *bra* $\langle\psi|$, and $\langle\phi|\psi\rangle$ is an inner product.

**Superposition.** If $|0\rangle$ and $|1\rangle$ are two basis states, any normalized combination is also a valid state:

$$
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1,
$$

where $\alpha$ and $\beta$ are complex *amplitudes*.

**Tensor products.** The state space of a composite system is the tensor product of the spaces of its parts. Two qubits live in a four-dimensional space with basis $|00\rangle, |01\rangle, |10\rangle, |11\rangle$, and $n$ qubits in a space of dimension $2^n$. This exponential growth is the source of both the power of quantum computers and the difficulty of simulating them.

**Entanglement.** Some states of a composite system cannot be written as a product of states of its parts. The Bell state $(|00\rangle + |11\rangle)/\sqrt{2}$ is an example: measuring one qubit immediately determines the result of measuring the other, whatever the distance between them.

**Evolution.** The state of a closed quantum system evolves by *unitary* transformations, $|\psi'\rangle = U|\psi\rangle$ with $U^\dagger U = I$. Unitary evolution is linear and reversible.

**Measurement.** Measuring a qubit in state $\alpha|0\rangle + \beta|1\rangle$ yields 0 with probability $|\alpha|^2$ and 1 with probability $|\beta|^2$, and the state *collapses* to the observed basis state. Measurement is irreversible and returns only one classical outcome, so a quantum algorithm must arrange, through *interference*, that useful answers have high amplitude before measurement.

**No-cloning.** There is no unitary operation that copies an arbitrary unknown quantum state. Quantum information therefore cannot be backed up or broadcast as classical information can.

## Quantum information

**Qubits.** A quantum bit is a two-level quantum system. Unlike a bit, it can be in a superposition of 0 and 1, which can be pictured as a point on the surface of the *Bloch sphere*.

**Quantum gates.** Gates are unitary matrices acting on one or more qubits. Important single-qubit gates are the Pauli gates $X$ (quantum NOT), $Y$, and $Z$ (phase flip), the *Hadamard* gate

$$
H = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}},
$$

which creates equal superpositions, and rotation gates $R_y(\theta)$ and $R_z(\theta)$. The controlled-NOT (CNOT) gate flips a target qubit when a control qubit is $|1\rangle$; together with single-qubit gates, it forms a universal set.

**Quantum circuits and parallelism.** A quantum circuit is a sequence of gates applied to a register of qubits, followed by measurements. Applying a function $f$ through a unitary $U_f$ to a register in equal superposition evaluates $f$ on all $2^n$ inputs in a single application, a property called *quantum parallelism*. The catch is that a measurement reveals only one of these values; useful algorithms extract *global properties* of $f$ through interference.

## Quantum algorithms

**Deutsch-Jozsa.** Given a function $f: \{0,1\}^n \to \{0,1\}$ promised to be either constant or balanced, a classical deterministic algorithm may need $2^{n-1} + 1$ evaluations to decide which. The Deutsch-Jozsa algorithm decides with a single application of $U_f$: Hadamard gates create a superposition, $U_f$ marks each input with a phase $(-1)^{f(x)}$, and a second layer of Hadamards makes all amplitudes interfere so that the all-zeros outcome has probability 1 if $f$ is constant and 0 if it is balanced.

**Simon and Shor.** Simon's algorithm finds a hidden period of a function exponentially faster than any classical algorithm. Shor's algorithm builds on the same idea, using the *quantum Fourier transform* to find the period of modular exponentiation, which yields the factors of an integer in polynomial time and threatens public-key cryptography based on factoring.

**Grover.** Grover's algorithm searches an unstructured set of $N$ items for a marked one using about $\frac{\pi}{4}\sqrt{N}$ queries, a quadratic speedup over the $N/2$ queries expected classically. Each *Grover iteration* applies an oracle that flips the sign of the marked state's amplitude, followed by a *diffusion* operator that reflects all amplitudes about their mean. Repeating the iteration amplifies the marked amplitude, and too many iterations overshoot it, a behavior the notebook makes visible.

## Quantum meets natural computing

The book chapter ends with the classic algorithms above. Since then, three lines of work have connected quantum computing and natural computing; these notes introduce them as background for the research track.

**1. Quantum-inspired evolutionary algorithms (QIEA).** These algorithms run on classical computers but borrow quantum concepts. In the QIEA of Han and Kim (2002), each individual is a string of *Q-bits*, each described by an angle $\theta_j$ that defines the probabilities $\cos^2\theta_j$ and $\sin^2\theta_j$ of observing 0 or 1. At each generation, the Q-bit individuals are "observed" to produce binary solutions, these are evaluated, and a *rotation gate* turns each angle slightly toward the best solution found so far. A single Q-bit individual thus represents a probability distribution over many binary strings, which gives good diversity with small populations. Quantum-inspired versions of PSO, immune algorithms, and other metaheuristics follow the same idea.

**2. Quantum annealing.** Quantum annealing (Kadowaki and Nishimori, 1998) is the quantum counterpart of simulated annealing. The problem is encoded as the energy (Hamiltonian) of a system of qubits, usually in the form of a *quadratic unconstrained binary optimization* (QUBO) or Ising model. The system starts in the easy ground state of a transverse field and the field is slowly reduced; by the adiabatic theorem, the system ideally ends in the ground state of the problem Hamiltonian, that is, the optimal solution. Where simulated annealing escapes local minima by thermal jumps over barriers, quantum annealing can also *tunnel* through them. Commercial quantum annealers with thousands of qubits exist, and many combinatorial problems (Max-Cut, scheduling, portfolio selection) can be written as QUBOs.

**3. Variational quantum algorithms.** Current quantum devices are noisy and small. Variational algorithms use them as subroutines inside a classical optimization loop: a parameterized circuit (the *ansatz*) prepares a state, the quantum device estimates a cost, and a classical optimizer updates the parameters. The *Quantum Approximate Optimization Algorithm* (QAOA, Farhi, Goldstone, and Gutmann, 2014) alternates a problem layer $e^{-i\gamma C}$ and a mixing layer $e^{-i\beta B}$, $p$ times, and optimizes the $2p$ angles $(\gamma, \beta)$ to minimize the expected cost. The classical optimizer is a natural place for evolutionary and swarm algorithms, because the cost landscape over the angles is noisy and multimodal.

```{figure} ../images/variational_loop.png
:name: fig-variational
:width: 90%

The hybrid quantum-classical loop of variational algorithms such as QAOA. The classical optimizer can be a gradient method or a natural computing algorithm.
```

| Quantum concept | Use in natural computing |
| --- | --- |
| Superposition | Probabilistic representation of a population (Q-bit individuals) |
| Measurement | Sampling binary solutions from Q-bit individuals |
| Unitary rotation | Update operator that moves probabilities toward good solutions |
| Tunneling | Escape from local minima in quantum annealing |
| Parameterized circuits | Search spaces for evolutionary and swarm optimizers (QAOA, VQE) |

## Scope of quantum computing

Quantum computers offer proven speedups for specific problems (factoring, unstructured search, simulation of quantum systems), not for every computation. Current hardware is noisy and limited to tens to a few thousand qubits, so most practical work in 2027 uses simulators, small devices, or annealers, often in hybrid loops. Quantum-inspired algorithms, in contrast, run on classical hardware today and should be judged as any other metaheuristic: against strong baselines, on the same budget. Claims of quantum advantage should always be examined carefully.

## Notebook

[**NB06 Quantum and quantum-inspired algorithms**](../notebooks/NB06_quantum_algorithms.ipynb) uses Qiskit (installed in the first cell on Colab) to build: (1) single-qubit states and gates, with Bloch sphere plots; (2) a Bell state and its measurement statistics; (3) the Deutsch-Jozsa algorithm for constant and balanced functions; and (4) Grover search on three qubits, showing how the success probability rises and falls with the number of iterations. It then implements (5) a quantum-inspired evolutionary algorithm on the knapsack instance of NB03, (6) QAOA for Max-Cut on a small graph, with the angles optimized classically, and (7) the QUBO formulation of Max-Cut solved by simulated annealing, the classical counterpart of quantum annealing.

## Check your understanding

1. Why does a measurement of a register in equal superposition not give us all the values of $f$ at once?
2. Write the state produced by applying $H$ to the first qubit of $|00\rangle$ and then a CNOT. Is it entangled? Why?
3. Explain why Grover's algorithm must stop after about $\frac{\pi}{4}\sqrt{N}$ iterations.
4. In what sense is a Q-bit individual of a QIEA "quantum"? What is the role of the rotation gate?
5. Compare simulated annealing and quantum annealing: what plays the role of temperature in each?
6. Propose a natural computing algorithm to optimize the angles of QAOA and justify your choice.

## Further reading

- L. N. de Castro, *Fundamentals of Natural Computing*, Chapman & Hall/CRC, 2006, Chapter 10.
- M. A. Nielsen and I. L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary ed., Cambridge University Press, 2010.
- K.-H. Han and J.-H. Kim, "Quantum-inspired evolutionary algorithm for a class of combinatorial optimization," *IEEE Transactions on Evolutionary Computation*, vol. 6, no. 6, pp. 580–593, 2002.
- E. Farhi, J. Goldstone, and S. Gutmann, "A quantum approximate optimization algorithm," arXiv:1411.4028, 2014.
- T. Kadowaki and H. Nishimori, "Quantum annealing in the transverse Ising model," *Physical Review E*, vol. 58, no. 5, 1998.
