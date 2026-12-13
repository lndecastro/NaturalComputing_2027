# Experimental Design and Benchmarking

```{admonition} Class 11 · April 1, 2027
:class: note
**Notebook:** [NB08 Benchmarking and statistics](../notebooks/NB08_benchmarking_statistics.ipynb)
```

Natural computing algorithms are stochastic: two runs with different random seeds can produce different results. A single run therefore says very little about an algorithm, and a comparison based on one run says almost nothing. This page summarizes the practices that make an experiment with stochastic algorithms credible. NB08 implements all of them on a small benchmark study.

## Seven rules for a fair experiment

1. **State a hypothesis before running anything.** For example: "On 3-regular graphs with 10 to 16 nodes, PSO reaches a higher QAOA approximation ratio than COBYLA within 300 circuit evaluations."
2. **Include baselines.** Compare the proposed method with at least one simpler alternative, such as the standard version of the algorithm, random search, or a classical method from outside natural computing. Note that natural computing approaches are not always the most suitable tools, and a baseline is how this is checked.
3. **Fix the budget.** Compare methods by number of fitness (or circuit, or LLM) evaluations, not by number of iterations, because one iteration of a population method may cost many evaluations. In Track G, report tokens and cost as well.
4. **Run several independent trials.** Use at least 15 to 30 seeds per method and problem, and report the seeds so that runs can be repeated.
5. **Report distributions, not only means.** Give median and interquartile range (or mean and standard deviation), and plot convergence curves with a band of variation.
6. **Test differences statistically.** Use nonparametric tests, since the results of stochastic algorithms are rarely normal. The **Wilcoxon signed-rank test** compares two methods on paired results (for example, the same seeds or the same instances); the **Mann-Whitney U test** compares two independent samples; the **Friedman test** compares three or more methods over several problems, using average ranks. Report an effect size alongside the *p*-value.
7. **Tune parameters fairly.** Every method gets the same tuning effort. If the proposed method was tuned and the baseline was not, the comparison is biased.

## Benchmark problems

| Kind | Examples | Where |
|---|---|---|
| Continuous optimization | Sphere, Rastrigin, Ackley, Rosenbrock, Griewank | Generated in code (NB03, NB04, NB08) |
| Combinatorial optimization | 0/1 knapsack, TSP, Max-Cut | NB03, NB04, NB06 |
| Classification and clustering | Iris, wine, breast cancer, digits, two moons, blobs | scikit-learn built-in datasets |
| Quantum | Max-Cut on small graphs, Deutsch-Jozsa, Grover | Qiskit (NB06) |
| LLM tasks | Small labeled sets built by the student, split into selection and test parts | NB07 |

## Threats to validity

Every paper should include a short paragraph on what could invalidate its conclusions: problems that are too few or too easy, a budget that favors one method, tuning that was not equal, data leakage between selection and test sets (common in prompt optimization), and, in Track G, the possibility that the LLM memorized the test problem.
