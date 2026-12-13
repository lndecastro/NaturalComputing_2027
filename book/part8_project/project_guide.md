# Project Guide

```{admonition} Classes 8 to 15 · March 11 to April 29, 2027
:class: note
**Notebook:** [NB08 Benchmarking and statistics](../notebooks/NB08_benchmarking_statistics.ipynb) · **Deliverables:** see [Milestones and rubrics](milestones_rubrics.md); submissions in Canvas.
```

The research project is the core of the second half of the course. Each student, working alone, writes a short scientific paper with two contributions: (1) a **conceptual proposal** of how natural computing can be merged with a second field, and (2) a **preliminary experiment** that tests whether the proposal works. The paper does not need to beat the state of the art. It needs to state a clear idea, test it honestly, and report what was learned, including what did not work.

This page describes the two tracks, how to choose a topic, and what a good project looks like. The milestones and rubrics, the experimental design guidelines, the paper templates, and the peer review guide are on the following pages.

## The two tracks

**Track Q: Quantum natural computing.** Projects in this track combine natural computing with quantum computing. The quantum side can be *physical* (circuits run on a simulator or, optionally, on cloud hardware) or *inspired* (classical algorithms that borrow quantum concepts such as superposition, measurement, or rotation gates).

| Example topic | Feasible experiment |
|---|---|
| Quantum-inspired GA or PSO with qubit-encoded individuals | Classical simulation on knapsack, Max-Cut, or continuous benchmarks, compared with the standard algorithm |
| QAOA or a variational circuit whose parameters are tuned by an EA, ES, or PSO | Qiskit simulator, up to about 20 qubits, compared with a gradient-based or COBYLA optimizer |
| Clonal selection with quantum-inspired hypermutation | Multimodal optimization benchmarks, number of optima found |
| Simulated annealing versus (simulated) quantum annealing on a QUBO | Random Max-Cut or graph coloring instances, solution quality per evaluation |
| A variational quantum classifier trained by an evolutionary strategy | Small datasets (Iris, two moons), accuracy and number of circuit evaluations |

**Track G: GenAI and natural computing.** Projects in this track combine natural computing with generative AI, mainly large language models (LLMs). The LLM can act inside the natural computing algorithm, or the natural computing algorithm can optimize or organize the LLM.

| Example topic | Feasible experiment |
|---|---|
| An LLM as the mutation or crossover operator of a GA or GP | Symbolic regression or program synthesis tasks with a fixed evaluation and token budget |
| Evolutionary prompt optimization | A classification or reasoning set split into selection and test parts |
| An LLM that designs or refines heuristics for ACO or PSO | TSP or continuous benchmarks, comparison with the hand-designed heuristic |
| LLM agents organized as a swarm or an immune network | A small set of tasks, quality versus number of agents and messages |
| Immune-inspired detection of hallucinations or prompt injection | A labeled set of normal and anomalous outputs, detection and false alarm rates |
| Neuroevolution of small transformer components | A toy sequence task with a small model trained on a CPU or a free Colab GPU |

Students may propose topics outside these tables, provided the project merges a natural computing approach from Parts I to VI with one of the two second fields.

## Choosing a topic

A good topic passes four tests. Answer them in writing before the proposal is due.

1. **Is there a question?** "Apply PSO to QAOA" is a task; "Does PSO find better QAOA parameters than COBYLA for the same number of circuit evaluations on 3-regular graphs?" is a question.
2. **Is the mapping explicit?** The proposal must say what each field contributes and how they interact. Part VII presents examples of such mappings.
3. **Can it be tested in eight weeks with free resources?** Projects must run on Google Colab or a laptop. Track G projects must fix a token budget in advance; Track Q projects should use simulators.
4. **Is there a baseline?** Every experiment compares the proposed method with at least one simpler alternative, run under the same budget.

## Using AI in the project

LLMs and agents may be used at every stage: searching and summarizing literature, brainstorming, writing and debugging code, and revising text. Part VII explains how to do this well. Three rules apply. First, every reference cited must have been checked by the student; fabricated or unverified references are treated as a serious fault. Second, every result reported must come from code that the student ran. Third, the paper ends with an AI use statement that names the tools used, what they were used for, and how their output was verified.

## What a strong project looks like

A strong project has a one-sentence idea, a diagram or pseudocode that makes the merger of the two fields concrete, a small but careful experiment (several runs, a baseline, a fair budget, and a statistical test), and an honest discussion that says when the idea helps and when it does not. Scope matters more than size: a narrow question answered well is worth more than an ambitious one answered vaguely.
