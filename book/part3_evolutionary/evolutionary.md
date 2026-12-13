# Evolutionary Computing

```{admonition} Class 3 · January 28, 2027
:class: note
**Related textbook chapter:** de Castro (2006), Chapter 3 (*Evolutionary Computing*).
**Notebook:** [NB03 Evolutionary algorithms](../notebooks/NB03_evolutionary_algorithms.ipynb) · **Chapter project:** CP2, assigned in Canvas.
```

## Learning objectives

By the end of this class, students should be able to:

1. Explain the principles of evolution by natural selection and the basics of genetics that inspired evolutionary algorithms.
2. Describe and implement hill climbing and simulated annealing as single-solution search methods.
3. Describe the standard evolutionary algorithm and implement a genetic algorithm (GA) with selection, crossover, and mutation.
4. Distinguish the main evolutionary algorithms: genetic algorithms, evolution strategies, evolutionary programming, and genetic programming.
5. Choose an appropriate representation and set of operators for a given problem, and compare algorithms fairly.

## Motivation

Evolutionary computing, also called evolutionary computation, is the field of research that draws ideas from evolutionary biology to develop search and optimization techniques. Its central insight is simple: a population of candidate solutions that varies and is subjected to selection will, over generations, tend to contain better solutions. Nature has used this process to produce organisms of astonishing complexity without any designer; evolutionary algorithms (EAs) use it to design antennas, schedules, neural network architectures, and, more recently, programs and prompts written with the help of large language models.

This class starts with two single-solution methods, hill climbing and simulated annealing, because they make clear what EAs add: a *population* that explores the search space in parallel and *recombination* that combines good partial solutions.

## Single-solution search

**Hill climbing.** Hill climbing starts from one candidate solution, generates a neighbor with a small perturbation, and replaces the current solution if the neighbor is better. It is simple and fast, but, as seen in NB01, it stops at the first local optimum it reaches. Two common remedies are *iterated hill climbing* (restarts from random points) and *stochastic hill climbing*, which accepts a neighbor with a probability that increases with its quality.

**Simulated annealing.** Simulated annealing (SA), proposed by Kirkpatrick, Gelatt, and Vecchi in 1983, takes its inspiration from statistical thermodynamics. When a metal is heated and then cooled slowly (annealed), its atoms settle into a low-energy crystalline structure; cooling too fast freezes defects. SA treats the objective function as energy and a control parameter $T$ as temperature. A worse neighbor, with an energy increase $\Delta E > 0$, is accepted with probability

$$
P = \exp\left(-\frac{\Delta E}{T}\right).
$$

At high temperature almost any move is accepted, and the search explores widely; as $T$ decreases according to a *cooling schedule* (for example, $T \leftarrow \alpha T$ with $\alpha$ slightly below 1), the search becomes greedy. With a sufficiently slow schedule, SA converges in probability to a global optimum, although such schedules are too slow for practical use.

| Statistical thermodynamics | Simulated annealing |
| --- | --- |
| State of the system | Candidate solution |
| Energy | Objective (cost) function |
| Temperature | Control parameter $T$ |
| Ground state (minimum energy) | Global optimum |
| Rapid cooling (quenching) | Greedy search, trapped in a local optimum |
| Slow cooling (annealing) | Gradual reduction of $T$ |

## Evolutionary biology in brief

Darwin's theory of evolution by natural selection rests on a few observations: individuals of a population vary; part of this variation is heritable; more individuals are produced than can survive; and individuals whose traits are better suited to the environment tend to leave more offspring. Over many generations, the heritable traits that improve survival and reproduction become more frequent.

Genetics explains the mechanism of heritability. The genetic information of an organism (its *genotype*) is encoded in DNA, organized in *chromosomes* that carry *genes*; the different forms of a gene are its *alleles*. The genotype, together with the environment, determines the observable traits of the organism (its *phenotype*). New variation arises from *mutation*, a change in the genetic material, and from *recombination* (crossover), in which the chromosomes of two parents are combined in sexual reproduction. The combination of Darwinian selection with Mendelian genetics is known as the *neo-Darwinian* synthesis, and it is the model behind most EAs.

## The standard evolutionary algorithm

All EAs share the same loop:

1. **Initialization:** create a population of candidate solutions (individuals), usually at random.
2. **Evaluation:** compute the fitness of each individual with the objective function.
3. **Selection:** choose parents, giving better individuals a higher chance of being chosen.
4. **Variation:** create offspring by applying recombination and mutation to the parents.
5. **Replacement:** form the next generation from parents and offspring.
6. **Termination:** repeat Steps 2 to 5 until a stopping criterion is met (number of generations, evaluation budget, or stagnation).

```{figure} ../images/ea_loop.png
:name: fig-ea-loop
:width: 90%

The standard evolutionary algorithm. Selection and variation (shaded) are where the different families of EAs differ most.
```


Designing an EA for a problem means choosing (1) a representation of individuals, (2) a fitness function, (3) selection and replacement schemes, and (4) variation operators suited to the representation.

| Evolutionary biology | Evolutionary computing |
| --- | --- |
| Individual | Candidate solution |
| Chromosome (genotype) | Encoding of a solution (bit string, real vector, permutation, tree) |
| Gene / allele | Position in the encoding / value at that position |
| Phenotype | Decoded solution |
| Fitness (survival and reproduction) | Value of the objective function |
| Natural selection | Selection operator |
| Recombination (crossover) | Crossover operator |
| Mutation | Mutation operator |
| Generation | Iteration of the algorithm |

## Genetic algorithms

Genetic algorithms, introduced by John Holland in the 1960s and 1970s, are the best-known family of EAs. The classic GA uses:

- **Representation:** fixed-length bit strings.
- **Selection:** fitness-proportional (*roulette wheel*) selection, in which the probability of selecting individual $i$ is $f_i / \sum_j f_j$. *Tournament selection*, in which the best of $k$ randomly chosen individuals is selected, is widely used today because it does not depend on the scale of the fitness values.
- **Crossover:** with probability $p_c$, two parents exchange segments at one or more cut points (one-point, two-point, or uniform crossover).
- **Mutation:** each bit is flipped with a small probability $p_m$, typically $1/L$ for a string of length $L$.
- **Replacement:** the offspring replace the parents (generational GA), often with *elitism*, which copies the best individual unchanged into the next generation.

Crossover and mutation play complementary roles. Crossover *exploits* the population by combining building blocks found in different individuals; mutation *explores* by introducing new genetic material and preventing the loss of diversity. Selection pressure that is too strong leads to *premature convergence*, in which the population loses diversity before finding good regions; pressure that is too weak turns the search into a random walk.

## The other main evolutionary algorithms

**Evolution strategies (ES).** Developed by Rechenberg and Schwefel in Germany in the 1960s for continuous parameter optimization. Individuals are real-valued vectors, mutation adds Gaussian noise, and selection is deterministic: in a $(\mu, \lambda)$-ES, the best $\mu$ of $\lambda$ offspring become parents; in a $(\mu + \lambda)$-ES, parents compete with offspring. The defining feature of ES is *self-adaptation*: the mutation step sizes are part of the individual and evolve with it. The modern descendant, CMA-ES (covariance matrix adaptation), is one of the most effective black-box optimizers for continuous problems.

**Evolutionary programming (EP).** Proposed by Lawrence Fogel in the 1960s to evolve finite-state machines for prediction tasks. EP uses mutation only (no recombination), with each parent producing one offspring, and it emphasizes the behavioral link between parents and offspring rather than genetic operators.

**Genetic programming (GP).** Popularized by John Koza in the early 1990s, GP evolves computer programs, usually represented as syntax trees built from a set of functions (such as $+$, $\times$, $\sin$) and terminals (variables and constants). Crossover swaps subtrees between parents and mutation replaces a subtree with a random one. GP is used for symbolic regression, the automatic design of heuristics, and the discovery of formulas. Large language models now offer a new way of generating and varying programs, which is one of the research directions of Part VII.

## Scope of evolutionary computing

EAs are general-purpose, gradient-free search methods. They are a reasonable choice when the search space is large and poorly understood, the objective function is not differentiable, noisy, or expensive to model analytically, several objectives must be balanced (multi-objective EAs), or a population of diverse good solutions is useful. Their cost is the number of fitness evaluations they need; when evaluations are expensive, surrogate models or other methods should be considered. When the problem has a known structure (a convex function, a linear program, a shortest path), a specialized algorithm will be faster and more reliable. As in every part of this course, an EA should always be compared with simple baselines on the same evaluation budget.

## Notebook

[**NB03 Evolutionary algorithms**](../notebooks/NB03_evolutionary_algorithms.ipynb) implements: (1) hill climbing and simulated annealing on the 0/1 knapsack problem; (2) a genetic algorithm with tournament selection, one-point crossover, bit-flip mutation, and elitism, applied to OneMax and to the knapsack problem; (3) a $(\mu, \lambda)$ evolution strategy with self-adaptive step size on the Sphere and Rastrigin functions; and (4) a small genetic programming system for symbolic regression. A final cell compares hill climbing, simulated annealing, and the GA on the same budget.

## Check your understanding

1. Why does simulated annealing accept worse solutions, and what happens when the temperature is lowered too fast?
2. For a GA on bit strings, what do crossover and mutation each contribute? What would happen with crossover only?
3. Why is tournament selection preferred to roulette-wheel selection when fitness values can be negative or very close to each other?
4. What is self-adaptation in an evolution strategy, and why is it useful?
5. Propose a representation and two variation operators for evolving the timetable of a university department.
6. Give an example of a problem for which a GA would be a poor choice, and name a better method.

## Further reading

- L. N. de Castro, *Fundamentals of Natural Computing*, Chapman & Hall/CRC, 2006, Chapter 3.
- A. E. Eiben and J. E. Smith, *Introduction to Evolutionary Computing*, 2nd ed., Springer, 2015.
- A. Brabazon, M. O'Neill, and S. McGarraghy, *Natural Computing Algorithms*, Springer, 2015, Part I.
- N. Hansen, "The CMA evolution strategy: a tutorial," arXiv:1604.00772, 2016.
