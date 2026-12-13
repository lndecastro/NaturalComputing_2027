# Swarm Intelligence

```{admonition} Class 4 · February 4, 2027
:class: note
**Related textbook chapter:** de Castro (2006), Chapter 5 (*Swarm Intelligence*).
**Notebook:** [NB04 Swarm algorithms](../notebooks/NB04_swarm_algorithms.ipynb) · **Chapter project:** CP3, assigned in Canvas.
```

## Learning objectives

By the end of this class, students should be able to:

1. Explain how social insects solve collective problems through self-organization and stigmergy.
2. Describe and implement ant colony optimization (ACO) for the traveling salesman problem.
3. Describe and implement the ant clustering algorithm (ACA).
4. Describe and implement particle swarm optimization (PSO) and explain the role of its parameters.
5. Discuss the principles of swarm robotics and the scope of swarm-based approaches.

## Motivation

The term swarm intelligence was coined in the late 1980s for cellular robotic systems and is now used for any attempt to design algorithms or distributed problem-solving devices inspired by the collective behavior of social organisms. An ant has a tiny brain and acts on local information, yet an ant colony finds short paths to food, sorts its brood, builds nests with climate control, and allocates workers to tasks as needs change. A flock of birds or a school of fish moves as a coherent whole without a leader. In all these cases, the intelligence lies in the group, not in the individual.

Swarm intelligence has two main lines: (1) algorithms based on social insects, chiefly ants, which give rise to ant colony optimization and ant clustering; and (2) algorithms based on the social adaptation of knowledge, which give rise to particle swarm optimization. A third line, swarm robotics, applies the same principles to groups of physical robots.

## Ant colonies

**How an ant society is organized.** An ant colony is a decentralized system: there is no central control, and the queen does not issue orders. Workers specialize in tasks (foraging, brood care, nest maintenance, defense), but the allocation of workers is flexible and responds to local stimuli. Communication relies heavily on chemicals called *pheromones*.

**Foraging and stigmergy.** Many ant species deposit pheromone while walking and tend to follow paths with higher pheromone concentration. This indirect communication through the environment is *stigmergy*. In the classic double-bridge experiments (simulated in NB01), ants offered two paths of different lengths to a food source end up using the shorter one. Ants on the shorter path return sooner, so pheromone accumulates faster there (positive feedback), while evaporation weakens unused trails (negative feedback). The colony thus solves a shortest-path problem that no individual ant understands.

## Ant colony optimization

Ant colony optimization, introduced by Marco Dorigo and colleagues in the early 1990s, turns foraging into an optimization method for combinatorial problems that can be represented as paths on a graph. Its first and best-known application is the traveling salesman problem (TSP): given $n$ cities and the distances $d_{ij}$ between them, find the shortest tour that visits every city once and returns to the start.

In the *Ant System*, each of $m$ artificial ants builds a complete tour. An ant at city $i$ chooses the next unvisited city $j$ with probability

$$
p_{ij} = \frac{\tau_{ij}^{\alpha}\, \eta_{ij}^{\beta}}{\sum_{l \in \mathcal{N}_i} \tau_{il}^{\alpha}\, \eta_{il}^{\beta}},
$$

where $\tau_{ij}$ is the pheromone on edge $(i, j)$, $\eta_{ij} = 1/d_{ij}$ is a heuristic desirability (closer cities are more attractive), $\mathcal{N}_i$ is the set of cities not yet visited, and $\alpha$ and $\beta$ weigh pheromone against heuristic information. After all ants complete their tours, pheromone evaporates and is reinforced:

$$
\tau_{ij} \leftarrow (1 - \rho)\,\tau_{ij} + \sum_{k=1}^{m} \Delta\tau_{ij}^{k}, \qquad \Delta\tau_{ij}^{k} = \begin{cases} Q / L_k & \text{if ant } k \text{ used edge } (i, j), \\ 0 & \text{otherwise,} \end{cases}
$$

where $\rho \in (0, 1]$ is the evaporation rate and $L_k$ is the length of ant $k$'s tour. Shorter tours deposit more pheromone, so good edges become more attractive over time. Successors of the Ant System, such as the Ant Colony System and the MAX-MIN Ant System, add elitist reinforcement, pheromone bounds, and local search, and are among the best heuristics for routing and scheduling problems.

| Natural ants | Ant colony optimization |
| --- | --- |
| Ant | Agent that builds a solution step by step |
| Path from nest to food | Candidate solution (a tour) |
| Pheromone trail | Value $\tau_{ij}$ stored on each edge |
| Pheromone deposit | Reinforcement proportional to solution quality |
| Evaporation | Decay factor $\rho$ that forgets poor choices |
| Visual or local cues | Heuristic information $\eta_{ij}$ |
| Shortest path emerging from the colony | Good tours emerging from the population of ants |

## Clustering of dead bodies and ant clustering

Some ant species gather corpses into piles, and others sort their brood by size. These behaviors can be modeled with two local rules: an unladen ant picks up an item with a probability that is *high* when few similar items are around it, and a laden ant drops its item with a probability that is *high* when many similar items are around it. Iterating these rules makes small piles grow into large, homogeneous clusters.

The ant clustering algorithm (ACA), developed from the work of Deneubourg and of Lumer and Faieta, applies these rules to data. Data objects are scattered on a two-dimensional grid; ants move at random, picking up and dropping objects according to the similarity between an object and its neighbors on the grid. Over time, similar objects are placed close together, producing a two-dimensional map of the data in which clusters can be seen. ACA does not require the number of clusters in advance, but it is slow and sensitive to its parameters, so it is used mainly for exploratory analysis and visualization.

## Swarm robotics

Swarm robotics designs groups of relatively simple robots that accomplish tasks through local interactions, in the way social insects do. Examples include collective foraging, the clustering of objects, and cooperative transport of large items (collective prey retrieval). The appeal is robustness (the loss of a robot does not stop the task), scalability, and low cost per robot; the difficulty is to design local rules that reliably produce the desired global behavior.

## Particle swarm optimization

Particle swarm optimization, proposed by James Kennedy and Russell Eberhart in 1995, is inspired by the movement of bird flocks and by the way individuals in a society adapt their beliefs by combining their own experience with that of others. Each *particle* has a position $\mathbf{x}_i$ (a candidate solution in $\mathbb{R}^n$), a velocity $\mathbf{v}_i$, a memory of the best position it has found ($\mathbf{p}_i$), and access to the best position found by its neighbors ($\mathbf{g}$). At each iteration:

$$
\mathbf{v}_i \leftarrow w\,\mathbf{v}_i + c_1 \mathbf{r}_1 \odot (\mathbf{p}_i - \mathbf{x}_i) + c_2 \mathbf{r}_2 \odot (\mathbf{g} - \mathbf{x}_i), \qquad \mathbf{x}_i \leftarrow \mathbf{x}_i + \mathbf{v}_i,
$$

where $\mathbf{r}_1, \mathbf{r}_2$ are vectors of uniform random numbers in $[0, 1]$, $w$ is the *inertia weight*, and $c_1$ and $c_2$ are the *cognitive* and *social* coefficients. The three terms represent momentum, the particle's own experience, and the experience of the group. A large inertia favors exploration and a small one favors exploitation; a common choice is $w = 0.7298$ and $c_1 = c_2 = 1.49618$, values derived from the *constriction factor* analysis of Clerc and Kennedy, which guarantees convergence of the swarm.

The neighborhood defines who shares information with whom. In the *global best* (gbest) version, every particle sees the best position of the whole swarm, which converges fast but may converge prematurely. In the *local best* (lbest) version, each particle sees only a few neighbors (for example, on a ring), so information spreads slowly and diversity is preserved longer.

```{figure} ../images/pso_update.png
:name: fig-pso
:width: 80%

The PSO velocity update combines three tendencies: keep moving (inertia), return to one's own best position (cognitive term), and move toward the neighborhood's best position (social term).
```

| Social behavior | Particle swarm optimization |
| --- | --- |
| Individual | Particle (candidate solution) |
| Belief or attitude | Position in the search space |
| Change of belief | Velocity |
| Own past experience | Personal best $\mathbf{p}_i$ (cognitive term) |
| Influence of peers | Neighborhood best $\mathbf{g}$ (social term) |
| Social network | Neighborhood topology (gbest, lbest ring) |

## Scope of swarm intelligence

ACO is well suited to combinatorial problems that can be represented as paths or assignments on a graph, such as routing, scheduling, and sequencing, especially when the problem changes over time (pheromone adapts to new conditions). PSO is a simple and effective optimizer for continuous problems of moderate dimension; it has few parameters and no gradients, but it can converge prematurely on highly multimodal functions. Ant clustering is useful for exploratory data visualization. As with evolutionary algorithms, swarm methods should be compared with specialized heuristics (such as 2-opt for the TSP) and with other black-box optimizers on the same evaluation budget.

## Notebook

[**NB04 Swarm algorithms**](../notebooks/NB04_swarm_algorithms.ipynb) implements: (1) the Ant System for the TSP on a 30-city instance, compared with a nearest-neighbor tour improved by 2-opt; (2) the ant clustering algorithm on a dataset of four Gaussian clusters; (3) PSO with global and local (ring) neighborhoods on the Sphere, Rastrigin, and Ackley functions, with snapshots of the swarm moving over a two-dimensional landscape; and (4) an exercise on the inertia weight.

## Check your understanding

1. What would happen to ACO without evaporation ($\rho = 0$)? And with $\rho = 1$?
2. Explain the role of $\beta$ in ACO. What does the algorithm become when $\alpha = 0$?
3. Why does ant clustering not need the number of clusters in advance? What does it need instead?
4. Interpret each of the three terms of the PSO velocity update as a social behavior.
5. Compare the gbest and lbest versions of PSO in terms of exploration and exploitation.
6. Propose a swarm robotics task for a warehouse and the local rules each robot would follow.

## Further reading

- L. N. de Castro, *Fundamentals of Natural Computing*, Chapman & Hall/CRC, 2006, Chapter 5.
- M. Dorigo and T. Stützle, *Ant Colony Optimization*, MIT Press, 2004.
- J. Kennedy, R. C. Eberhart, and Y. Shi, *Swarm Intelligence*, Morgan Kaufmann, 2001.
- M. Clerc and J. Kennedy, "The particle swarm: explosion, stability, and convergence in a multidimensional complex space," *IEEE Transactions on Evolutionary Computation*, vol. 6, no. 1, pp. 58–73, 2002.
