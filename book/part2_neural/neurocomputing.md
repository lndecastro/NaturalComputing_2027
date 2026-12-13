# Neurocomputing

```{admonition} Class 2 · January 21, 2027
:class: note
**Related textbook chapter:** de Castro (2006), Chapter 4 (*Neurocomputing*).
**Notebook:** [NB02 Neural networks](../notebooks/NB02_neural_networks.ipynb) · **Chapter project:** CP1, assigned in Canvas.
```

## Learning objectives

By the end of this class, students should be able to:

1. Describe the features of the nervous system that inspired artificial neural networks (ANNs).
2. Define an artificial neuron and explain the role of its weights, bias, and activation function.
3. Distinguish the main network architectures and the three learning paradigms (supervised, unsupervised, and reinforcement learning).
4. Implement and explain the perceptron, Adaline (LMS), the multi-layer perceptron (MLP) with backpropagation, the self-organizing map (SOM), and the discrete Hopfield network.
5. Relate these classic networks to modern deep learning and to the transformers behind generative AI.

## Motivation

Artificial neural networks, also called neurocomputing or connectionist systems, are information processing systems designed with inspiration from the nervous system, with emphasis on problem solving. They are the oldest family of nature-inspired algorithms: the first mathematical model of a neuron, by McCulloch and Pitts, dates from 1943. They are also, today, the most influential, because the deep networks behind image recognition, speech recognition, and large language models are direct descendants of the networks studied in this class.

What makes the brain an attractive source of inspiration? The brain processes information with billions of slow and noisy units that work in parallel, store knowledge in the strength of their connections, learn from experience, and degrade gracefully when some units fail. No single neuron "knows" anything; knowledge is distributed over the connections. These are exactly the properties of agents, distributivity, and adaptation discussed in Part I.

## From biological to artificial neurons

A biological neuron receives signals through its *dendrites*, integrates them in the cell body, and, when the integrated signal exceeds a threshold, fires an electrical pulse along its *axon*. The axon connects to other neurons through *synapses*, whose efficiency can be strengthened or weakened by experience. Learning and memory are believed to depend largely on these changes of synaptic efficiency, a phenomenon known as *synaptic plasticity*.

An artificial neuron keeps three of these ideas: weighted inputs, integration, and a threshold-like nonlinearity. Given an input vector $\mathbf{x} \in \mathbb{R}^m$, a weight vector $\mathbf{w}$, and a bias $b$, the neuron computes

$$
u = \mathbf{w}^\top \mathbf{x} + b, \qquad y = f(u),
$$

where $u$ is the *net input* (or activation potential) and $f$ is the *activation function*. Typical choices for $f$ are the threshold (sign or step) function, the linear function, the logistic sigmoid $f(u) = 1/(1 + e^{-u})$, the hyperbolic tangent, and, in modern deep networks, the rectified linear unit $f(u) = \max(0, u)$.

```{figure} ../images/artificial_neuron.png
:name: fig-neuron
:width: 90%

An artificial neuron: weighted inputs are integrated into a net input, which an activation function transforms into the output.
```


The mapping between the biological and the artificial neuron is summarized below.

| Nervous system | Artificial neural network |
| --- | --- |
| Neuron | Processing unit (node) |
| Dendrites and synapses | Weighted connections $w_{ij}$ |
| Synaptic efficiency | Weight value |
| Integration in the cell body | Net input $u = \mathbf{w}^\top\mathbf{x} + b$ |
| Firing threshold | Bias and activation function |
| Synaptic plasticity | Learning rule (weight update) |
| Distributed memory | Knowledge stored across all weights |

## Network architectures

The way neurons are connected determines what a network can compute. Three architectures cover the networks of this class:

1. **Single-layer feedforward networks:** one layer of neurons connected to the inputs; signals flow in one direction (perceptron, Adaline).
2. **Multi-layer feedforward networks:** one or more *hidden* layers between inputs and outputs (MLP). Hidden layers allow the network to build intermediate representations of the data.
3. **Recurrent networks:** outputs are fed back as inputs, giving the network a state and a memory (Hopfield network). Some networks also have *lateral* connections within a layer, or a *topological* arrangement of neurons on a grid (SOM).

## Learning paradigms

Learning in ANNs means adjusting the weights so that the network performs a task better. Three paradigms are distinguished by the kind of information available to the learner:

1. **Supervised learning:** each input comes with a desired output, and the weights are adjusted to reduce the error between the network output and the desired output (perceptron, Adaline, MLP).
2. **Unsupervised (self-organized) learning:** no desired outputs are given; the network discovers structure in the data, such as clusters or correlations (Hebbian learning, SOM).
3. **Reinforcement learning:** the network receives only an evaluative signal (a reward) after acting, and learns to act so as to maximize the reward over time.

## Classic networks and learning algorithms

**Hebbian learning.** In 1949, Donald Hebb proposed that the connection between two neurons is strengthened when they are active at the same time. In its simplest form, $\Delta w_{ij} = \eta\, y_i\, x_j$, where $\eta$ is the learning rate. Hebbian learning is unsupervised and local (each weight changes using only the activity of the two neurons it connects), and it is the basis of associative memories such as the Hopfield network.

**Perceptron.** Rosenblatt's perceptron (1958) is a single neuron with a threshold activation, trained by an error-correction rule: when the output $y$ differs from the desired output $d$, the weights move in the direction of the input, $\mathbf{w} \leftarrow \mathbf{w} + \eta (d - y)\mathbf{x}$. The *perceptron convergence theorem* guarantees that the rule finds a separating hyperplane in a finite number of steps whenever the classes are linearly separable. When they are not, as in the exclusive-or (XOR) problem, a single perceptron cannot solve the task; this limitation, highlighted by Minsky and Papert in 1969, slowed research in the field for over a decade.

**Adaline and the LMS rule.** Widrow and Hoff's Adaline (1960) uses a linear output during training and minimizes the mean squared error by gradient descent. The resulting *least mean squares* (LMS) or *delta* rule, $\mathbf{w} \leftarrow \mathbf{w} + \eta (d - u)\mathbf{x}$, follows the negative gradient of a quadratic *error surface*. Visualizing this surface is a useful way to understand learning as search, the subject of Part I: training a network is moving over a landscape in weight space.

**Multi-layer perceptron and backpropagation.** Adding hidden layers with nonlinear activations overcomes the limitation of single-layer networks: an MLP with one sufficiently large hidden layer can approximate any continuous function on a compact domain (the *universal approximation* property). The difficulty is how to assign error to hidden neurons, whose desired outputs are unknown. The *backpropagation* algorithm, popularized by Rumelhart, Hinton, and Williams in 1986, solves this by applying the chain rule of calculus: the output error is propagated backwards through the network, and each weight is updated in proportion to its contribution to the error. Training alternates two phases: a *forward pass* that computes the outputs, and a *backward pass* that computes the gradients. Note that backpropagation is a local search on a multimodal error surface, so the initial weights, the learning rate, and the number of hidden units influence the result.

```{figure} ../images/mlp_backprop.png
:name: fig-mlp
:width: 90%

A multi-layer perceptron with one hidden layer. Training alternates a forward pass and a backward pass.
```


**Self-organizing map.** Kohonen's SOM (1982) is an unsupervised network whose neurons are arranged on a grid. For each input, the neuron with the closest weight vector (the *winner* or best-matching unit) is found, and the winner and its grid neighbors move their weights toward the input. The size of the neighborhood and the learning rate shrink over time. As a result, neighboring neurons come to represent similar inputs, and the map becomes a topology-preserving projection of high-dimensional data onto two dimensions, in the spirit of the topographic maps of the cerebral cortex.

**Discrete Hopfield network.** Hopfield's network (1982) is a recurrent network of binary neurons with symmetric connections. Patterns are stored by a Hebbian rule, $\mathbf{W} = \frac{1}{N}\sum_{p} \mathbf{x}_p \mathbf{x}_p^\top$ with zero diagonal, and recalled by updating neurons until the network reaches a stable state. Each update never increases an *energy function*, so the network descends to a local minimum of energy; stored patterns are (ideally) such minima. The network thus works as a *content-addressable memory*: a corrupted pattern is restored to the closest stored one. Its capacity is limited to about $0.14N$ patterns for $N$ neurons before recall degrades.

## Scope of neurocomputing

Neural networks are the method of choice when large amounts of data are available, the input-output relation is complex and poorly understood, and the task is to recognize patterns, classify, predict, or approximate functions. They are less suitable when data are scarce, when an interpretable model is required, or when a simple linear or rule-based model is sufficient. A well-tuned linear model or decision tree should always be included as a baseline.

## From classic networks to generative AI

The networks of this class contain, in small form, every ingredient of modern deep learning: weighted sums and nonlinearities, layers that build representations, gradient-based training by backpropagation, unsupervised learning of structure, and associative memory. Deep learning added scale (many layers, millions to billions of weights), new architectures (convolutional and recurrent networks), and better training methods. The *transformer*, introduced in 2017, replaced recurrence with an *attention* mechanism that lets every element of a sequence weigh every other element. Interestingly, the attention mechanism of transformers has been shown to be closely related to modern (continuous) Hopfield networks with exponential storage capacity. Large language models are transformers trained by self-supervised learning on very large text corpora, a topic we return to in Part VII.

## Notebook

[**NB02 Neural networks**](../notebooks/NB02_neural_networks.ipynb) implements, from scratch in NumPy: (1) the perceptron on logic gates and on two Iris species; (2) Adaline with the LMS rule, together with its error surface; (3) an MLP with backpropagation on XOR and on the two-moons dataset, compared with scikit-learn's `MLPClassifier`; (4) a self-organizing map trained on the Iris data; and (5) a discrete Hopfield network that restores corrupted binary patterns. All data come from scikit-learn or are generated in code.

## Check your understanding

1. Why can a single perceptron not solve XOR? Draw the four points and argue geometrically.
2. What is the difference between the perceptron rule and the LMS rule, and why does it matter when the classes are not linearly separable?
3. Explain in words why backpropagation needs differentiable activation functions.
4. What would happen to a SOM if the neighborhood size were kept at zero from the start?
5. Store three random patterns in a Hopfield network of 100 neurons and then store 30. What do you expect to happen to recall, and why?
6. Identify one idea from this class that survives unchanged in transformers and one that was abandoned.

## Further reading

- L. N. de Castro, *Fundamentals of Natural Computing*, Chapman & Hall/CRC, 2006, Chapter 4.
- S. Haykin, *Neural Networks and Learning Machines*, 3rd ed., Pearson, 2009.
- I. Goodfellow, Y. Bengio, and A. Courville, *Deep Learning*, MIT Press, 2016.
- H. Ramsauer et al., "Hopfield networks is all you need," *International Conference on Learning Representations (ICLR)*, 2021.
