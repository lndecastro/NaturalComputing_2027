# Foundations of Natural Computing

```{admonition} Class 1 · January 14, 2027
:class: note
**Related textbook chapters:** de Castro (2006), Chapter 1 (*From Nature to Natural Computing*) and Chapter 2 (*Conceptualization*).
**Notebook:** [NB01 Foundations](../notebooks/NB01_foundations.ipynb)
```

## Learning objectives

By the end of this class, students should be able to:

1. Define natural computing and distinguish its three branches.
2. Explain why natural computing relies on abstractions of natural phenomena, and choose an adequate level of abstraction for a given question.
3. Describe the general concepts that recur across bio-inspired algorithms: agents, parallelism, interactivity, adaptation, feedback, self-organization, emergence, and bottom-up design.
4. Formulate a problem as a search task, with a representation, an objective function, and a set of operators.
5. Decide when a natural computing approach is (and is not) a reasonable choice for a problem.

## What is natural computing?

Natural computing can be defined as the field of research that brings together three complementary activities: (1) the design of computational tools for problem solving that take inspiration from nature; (2) the use of computers to synthesize patterns, behaviors, and organisms that resemble natural ones; and (3) the use of natural media, such as biomolecules and quantum systems, to perform computation. These three activities are usually called *computing inspired by nature*, *the simulation and emulation of nature in computers*, and *computing with natural materials*.

```{figure} ../images/three_branches.png
:name: fig-three-branches
:width: 90%

The three branches of natural computing. This course covers the first and third branches and their combination with generative AI.
```


The first branch is the oldest and the most used in practice. Artificial neural networks draw on the nervous system, evolutionary algorithms on the theory of evolution, swarm intelligence on the collective behavior of social organisms, and artificial immune systems on the vertebrate immune system. In all of them the goal is the solution of problems (classification, optimization, control, and design, among others), not the faithful modeling of biology.

The second branch is mostly synthetic: it uses computers to reproduce natural forms and behaviors (artificial life is its best-known field), with the aim of understanding nature rather than solving problems. This course does not cover the second branch; it concentrates on bio-inspired computing, on quantum computing, and on their combination with generative AI.

The third branch looks for new computing substrates. Molecular (DNA) computing uses biomolecules and the techniques of molecular biology to store and process information; quantum computing uses superposition, entanglement, and interference to process information in ways that have no classical counterpart. Quantum computing is the subject of Part VI and one of the two research tracks of this course.

Note that the boundaries between the branches are porous. A swarm algorithm (first branch) may be studied in a simulation of collective behavior (second branch), and a quantum-inspired evolutionary algorithm runs on classical hardware while borrowing concepts from the third branch. This crossing of boundaries is precisely what the research projects of this course will explore.

## The philosophy: abstraction before implementation

Natural systems are far too complex to be copied in full. Every natural computing approach is therefore built on an *abstraction*, that is, a deliberately simplified description that keeps the features responsible for the behavior of interest and discards the rest. An artificial neuron keeps the idea of a weighted sum followed by a nonlinearity and ignores ion channels; a genetic algorithm keeps variation and selection and ignores most of molecular genetics.

Two questions guide the choice of an abstraction:

1. **What is the purpose?** A model built to explain a phenomenon must be faithful enough to make testable predictions. A model built to solve a problem only has to work well on that problem, and it may drift far from its biological source as it is improved.
2. **At which level should the system be described?** Nature can be observed at many levels: molecules, cells, organisms, populations, and ecosystems. The adequate level depends on the question asked. Ant colony optimization, for example, needs only the level of individual ants following a few local rules; it needs nothing about ant physiology.

A useful habit, which this course will reinforce in every part, is to make the mapping between the natural system and the computational system explicit. Each foundation part ends with a section *From nature to computing* that lists, side by side, the natural concepts and their computational counterparts.

```{admonition} Think about it
:class: tip
If an abstraction is so simplified that it no longer resembles its biological source, is it still "natural computing"? What is lost, and what is gained, when an algorithm drifts away from its inspiration?
```

## General concepts

Several concepts recur across all families of bio-inspired algorithms. They form a shared vocabulary for the rest of the course.

**Agents.** Many natural computing systems are composed of *agents*: entities that sense their environment, act on it, and may change their own state. An agent may be a neuron, a chromosome, an ant, a particle, or an antibody. What matters is that the global behavior of the system arises from many agents acting with local information.

**Parallelism and distributivity.** Natural systems process information in parallel (many units act at the same time) and in a distributed way (no single unit holds all information or control). A neural network stores knowledge across all of its weights; an ant colony stores its knowledge of good paths in the pheromone field. Distributivity makes these systems tolerant to the failure of individual units.

**Interactivity.** Agents interact, either directly (one ant touches another, one neuron excites another) or indirectly, through modifications of the environment. Indirect interaction through the environment is called *stigmergy*, and it is the mechanism behind ant trail formation and termite nest building.

**Adaptation.** Adaptation is the ability of a system to adjust itself to its environment. In natural computing it appears in two forms: *learning*, which changes an individual during its lifetime (the weights of a neural network), and *evolution*, which changes a population over generations (the chromosomes of a genetic algorithm). Artificial immune systems combine both.

**Feedback.** Feedback occurs when the output of a process is fed back as an input. *Positive feedback* amplifies a change (more pheromone attracts more ants, which deposit more pheromone); *negative feedback* counteracts a change and stabilizes the system (pheromone evaporation limits trail growth). Most self-organizing systems need both: positive feedback creates structure, and negative feedback keeps it under control.

**Self-organization.** A system self-organizes when a global pattern or structure appears from local interactions among its parts, without a central controller or an external template. Self-organization typically requires positive and negative feedback, a source of randomness (fluctuations that allow new structures to be found), and multiple interactions among agents.

**Complexity and emergence.** A complex system has many interacting parts whose collective behavior cannot be easily predicted from the behavior of each part. Properties of the whole that are not present in any of its parts are called *emergent*. A traffic jam emerges from cars that each follow simple driving rules; a flock emerges from birds that each react only to their neighbors. *Reductionism*, the strategy of understanding a system by studying its parts in isolation, is powerful but insufficient for emergent phenomena, because what matters lies in the interactions.

**Bottom-up versus top-down.** A *top-down* design starts from a global specification and decomposes it into parts. A *bottom-up* design starts from simple parts and rules and lets the global behavior emerge. Most natural computing approaches are bottom-up, which explains both their flexibility and the difficulty of predicting their behavior analytically.

## Problem solving as search

Most problems addressed by the first branch of natural computing can be formulated as *search problems*. A search problem has three components:

1. **A representation** (also called encoding) of candidate solutions: a bit string, a vector of real numbers, a permutation of cities, a tree, or the weights of a network. The representation defines the *search space*, the set of all candidate solutions.
2. **An objective function** (also called evaluation, fitness, or cost function) that assigns a quality value to each candidate solution. Note that if the objective function does not express what we actually want, the search will be very efficient at finding the right answer to the wrong problem.
3. **Operators** that generate new candidate solutions from existing ones, such as a small perturbation, a recombination of two solutions, or a move of a particle.

Together, the representation and the objective function define a *fitness landscape*: a surface over the search space whose peaks (for maximization) or valleys (for minimization) correspond to good solutions. A landscape with a single optimum is *unimodal*; one with many local optima is *multimodal*. Local search methods such as hill climbing move from a solution to a better neighbor and are easily trapped in local optima of multimodal landscapes. Natural computing algorithms address this trap in different ways: simulated annealing occasionally accepts worse solutions, evolutionary algorithms search with a population, swarm algorithms share information among agents, and immune algorithms keep a diverse repertoire. These strategies are the subject of Parts III to V.

The problem formulation is formalized below for a minimization problem:

$$
\mathbf{x}^{*} = \arg\min_{\mathbf{x} \in S} f(\mathbf{x}),
$$

where $S$ is the search space, $f$ is the objective function, and $\mathbf{x}^{*}$ is a global optimum. When $S$ is finite but very large (the permutations of a traveling salesman tour, for example), the problem is *combinatorial*; when $S \subseteq \mathbb{R}^n$, it is *continuous*.

## When to use natural computing

Natural computing approaches are not the only tools available for the problems discussed in this course, nor are they always the most suitable and efficient ones. Before choosing a nature-inspired algorithm, it is important to examine the problem carefully. A natural computing approach is usually a reasonable candidate when one or more of the following conditions hold:

- The problem is hard to solve exactly, for example an NP-hard combinatorial problem with a large search space, and good (not necessarily optimal) solutions are acceptable.
- No adequate mathematical model of the problem is available, or the model is not differentiable, so that classical methods cannot be applied.
- The problem is dynamic, noisy, or has multiple objectives, and an adaptive, population-based approach is helpful.
- The task requires robustness and graceful degradation, which distributed systems offer.

Conversely, when an efficient exact algorithm exists (shortest paths in a graph, linear programs, convex problems), it should be preferred. A useful rule in research is to compare any natural computing approach against a strong classical baseline, a rule we will apply in every notebook and in the research projects.

## From natural computing to the frontiers of this course

The concepts introduced here reappear throughout the semester. Search and fitness landscapes are the language of Parts III to V. Adaptation through learning is the subject of Part II, and the multi-layer networks studied there are the ancestors of the transformers behind today's large language models. Computing with natural materials leads to Part VI on quantum computing. Finally, Part VII brings these threads together by asking how generative AI and quantum computing can be combined with natural computing, which is the central question of the research projects.

## Notebook

[**NB01 Foundations**](../notebooks/NB01_foundations.ipynb) illustrates the concepts of this page with four short experiments: (1) a simulation of ants choosing between two bridges, in which positive and negative feedback through pheromone (stigmergy) produce a collective decision; (2) the formulation of two problems as search tasks (a bit-string problem and a continuous function), with representation, objective function, and operators; (3) random search versus hill climbing as a baseline comparison; and (4) hill climbing on a unimodal and a multimodal landscape, which shows why local search gets trapped.

## Check your understanding

1. Give one example of each branch of natural computing that is not mentioned on this page.
2. Choose a natural phenomenon (for example, the division of labor in a bee colony) and propose an abstraction of it at two different levels. Which level would you use to design an algorithm, and why?
3. Identify the positive and negative feedback loops in a system you know well, natural or artificial.
4. Explain the difference between emergence and self-organization. Can a system have one without the other?
5. Formulate the problem of scheduling final exams at a university as a search problem: propose a representation, an objective function, and one operator.
6. Name a problem for which a natural computing approach would be a poor choice, and explain why.

## Further reading

- L. N. de Castro, *Fundamentals of Natural Computing*, Chapman & Hall/CRC, 2006, Chapters 1 and 2.
- L. N. de Castro, "Fundamentals of natural computing: an overview," *Physics of Life Reviews*, vol. 4, no. 1, pp. 1–36, 2007.
- G. Rozenberg, T. Bäck, and J. N. Kok (eds.), *Handbook of Natural Computing*, Springer, 2012.
- A. Brabazon, M. O'Neill, and S. McGarraghy, *Natural Computing Algorithms*, Springer, 2015, Chapter 1.
