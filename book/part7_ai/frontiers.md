# Frontiers: Natural Computing with GenAI and Quantum Computing

```{admonition} Class 7 · February 25, 2027 · Project launch
:class: note
This page maps the two research tracks of the course. It is the starting point for choosing a project topic; the list of references is a seed for each student's own literature review, not a complete survey.
```

## Two directions of combination

Natural computing can be combined with another field in two directions, and a useful first step in defining a project is to decide which direction it takes:

1. **The other field serves natural computing.** An LLM or a quantum device becomes a component of a natural computing algorithm: an operator, a representation, an evaluator, or a source of solutions.
2. **Natural computing serves the other field.** A natural computing algorithm optimizes, designs, tests, or protects an LLM or a quantum system.

Projects in this course must state their direction explicitly, describe the mapping between the two fields (what each contributes and how they interact), and validate the proposal with a preliminary experiment against a fair baseline.

## Track A: GenAI and natural computing

**LLMs inside evolutionary algorithms.** Several lines of work use an LLM as a variation operator. Because LLMs are trained on vast amounts of code and text, they can propose meaningful changes to programs and prompts that random mutation would rarely find.

- *Evolution through large models* (Lehman et al., 2022) uses an LLM as the mutation operator of a genetic programming system for code.
- *Language model crossover* (Meyerson et al., 2023) shows that an LLM prompted with a few parent solutions produces offspring that combine their features, which works as a general crossover operator for text-represented solutions.
- *FunSearch* (Romera-Paredes et al., *Nature*, 2024) evolves programs with an LLM and an automatic evaluator, and found new constructions in combinatorics and better heuristics for bin packing. Later systems, such as *AlphaEvolve* (Google DeepMind, 2025), extend the idea to larger code bases and algorithm discovery.
- *Evolution of heuristics* (EoH, Liu et al., 2024), *ReEvo* (Ye et al., 2024), and *LLaMEA* (van Stein and Bäck, 2024) use LLMs to generate and refine metaheuristics and heuristics for combinatorial optimization: the LLM designs the algorithm, and evolution selects the designs.

**Evolutionary optimization of prompts and models.**

- *EvoPrompt* (Guo et al., 2024) and *PromptBreeder* (Fernando et al., 2023) evolve populations of prompts with genetic or differential-evolution operators implemented by the LLM itself, with fitness measured on a development set.
- *Large language models as optimizers* (OPRO, Yang et al., 2024) asks the LLM to propose new solutions from a history of solutions and scores, an approach close to an estimation-of-distribution algorithm.
- *Evolutionary model merging* (Akiba et al., 2025) uses evolutionary search to combine the weights and layers of existing open models into new ones.
- Neuroevolution and evolutionary neural architecture search remain active for small and specialized networks.

**Swarm and immune ideas for LLM systems.** Multi-agent LLM systems raise questions that swarm intelligence has studied for decades: how many agents, with which local rules and which communication, produce reliable collective behavior? Immune concepts (self/nonself discrimination, danger signals, diversity of detectors) are natural candidates for detecting anomalous inputs and outputs, such as prompt injection or harmful generations.

**Typical experiments.** Small open models running on Colab, or an API with a fixed budget of calls; benchmark problems with known optima or established baselines (TSP and bin packing instances, symbolic regression, small classification tasks for prompt optimization); comparisons with the same evolutionary algorithm using classical operators, on the same number of evaluations.

## Track B: Quantum natural computing

**Quantum-inspired natural computing.** Algorithms that run on classical hardware but use quantum concepts as representation or operators: the quantum-inspired evolutionary algorithm (Han and Kim, 2002) and its variants, quantum-behaved particle swarm optimization (Sun et al., 2004), and quantum-inspired immune and ant algorithms. These are the most accessible projects, because they need no quantum hardware; they must be compared with their classical counterparts on the same budget.

**Natural computing for quantum computing.**

- *Optimizing variational circuits.* The angles of QAOA and of the variational quantum eigensolver (VQE) define noisy, multimodal landscapes; evolutionary strategies, PSO, and immune algorithms are candidates for the classical optimizer.
- *Designing circuits.* Evolutionary algorithms and genetic programming can search for circuit structures (ansatz architectures) that are shallow and expressive, an approach related to neural architecture search.
- *Problem encoding.* Natural computing can help to formulate and decompose problems as QUBOs for quantum annealers, or to post-process their samples.

**Quantum computing for natural computing.** Quantum annealing as an alternative to simulated annealing; quantum sampling to generate initial populations or offspring; quantum neural networks and their training. Claims of advantage in this direction must be stated with care and tested on simulators at small scale.

**Typical experiments.** Qiskit simulators with up to about 20 qubits, or classical simulations of quantum-inspired algorithms; standard combinatorial problems (Max-Cut, knapsack, small TSP) and continuous benchmarks; comparisons with the classical algorithm the proposal extends.

## From topic to proposal

A good project proposal answers six questions in two pages:

1. **Problem:** what gap does the project address?
2. **Direction:** which field serves which?
3. **Mapping:** what does each field contribute, and how do they interact? (a diagram helps)
4. **Hypothesis:** what result would show that the combination is useful?
5. **Experiment:** which problems, baselines, metrics, budget, and number of runs?
6. **Feasibility:** what computing resources, models, and time are needed, and what is the fallback if they are not available?

The [Research Project](../part8_project/project_guide.md) part of this book gives the milestones, templates, and rubrics.

## References

- J. Lehman et al., "Evolution through large models," arXiv:2206.08896, 2022.
- E. Meyerson et al., "Language model crossover: variation through few-shot prompting," arXiv:2302.12170, 2023.
- B. Romera-Paredes et al., "Mathematical discoveries from program search with large language models," *Nature*, vol. 625, pp. 468–475, 2024.
- F. Liu et al., "Evolution of heuristics: towards efficient automatic algorithm design using large language model," *International Conference on Machine Learning (ICML)*, 2024.
- H. Ye et al., "ReEvo: large language models as hyper-heuristics with reflective evolution," *Advances in Neural Information Processing Systems*, 2024.
- N. van Stein and T. Bäck, "LLaMEA: a large language model evolutionary algorithm for automatically generating metaheuristics," *IEEE Transactions on Evolutionary Computation*, 2024.
- Q. Guo et al., "Connecting large language models with evolutionary algorithms yields powerful prompt optimizers," *International Conference on Learning Representations (ICLR)*, 2024.
- C. Fernando et al., "Promptbreeder: self-referential self-improvement via prompt evolution," arXiv:2309.16797, 2023.
- C. Yang et al., "Large language models as optimizers," *International Conference on Learning Representations (ICLR)*, 2024.
- T. Akiba et al., "Evolutionary optimization of model merging recipes," *Nature Machine Intelligence*, 2025.
- K.-H. Han and J.-H. Kim, "Quantum-inspired evolutionary algorithm for a class of combinatorial optimization," *IEEE Transactions on Evolutionary Computation*, vol. 6, no. 6, 2002.
- J. Sun, B. Feng, and W. Xu, "Particle swarm optimization with particles having quantum behavior," *Proceedings of the IEEE Congress on Evolutionary Computation*, 2004.
- E. Farhi, J. Goldstone, and S. Gutmann, "A quantum approximate optimization algorithm," arXiv:1411.4028, 2014.
- A. Peruzzo et al., "A variational eigenvalue solver on a photonic quantum processor," *Nature Communications*, vol. 5, 4213, 2014.

```{admonition} A note on these references
:class: warning
Students must open and read every paper they cite. Several of these works have later versions in journals or conferences; cite the version you read.
```
