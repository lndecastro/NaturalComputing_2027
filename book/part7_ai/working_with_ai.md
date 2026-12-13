# Working with AI in Research

```{admonition} Class 7 · February 25, 2027
:class: note
**Related material:** the AI Literacy 2027 program, Modules 6 (*Prompt Engineering*), 7 (*AI Agents and Agentic AI*), and 8 (*Context Engineering*), adapted here for graduate research.
**Notebook:** [NB07 GenAI meets natural computing](../notebooks/NB07_genai_natural_computing.ipynb) · **Assessment:** IA2, AI workflow exercise, in Canvas.
```

## Learning objectives

By the end of this class, students should be able to:

1. Write research prompts as briefs that state the task, the context, the constraints, and the form of the output.
2. Engineer the context a model works with: papers, data, code, and instructions, and know when to use retrieval.
3. Explain the agent loop and delegate a bounded research task to an AI agent with a clear brief, supervision, and verification.
4. Recognize the main failure modes of generative AI in research (invented citations, plausible but wrong code, overclaimed results) and apply checks against each.
5. Document AI use in a way that makes the work reproducible and honest.

## Why this class is here

The research projects of this course ask students to combine natural computing with generative AI or with quantum computing, and to do so in eight weeks. Large language models (LLMs) and AI agents can make that schedule realistic: they help to search and summarize literature, draft and debug code, design experiments, and revise writing. They can also make it fail, by producing references that do not exist, code that runs but computes the wrong thing, and fluent text that claims more than the evidence supports. This class gives a short, practical method for using these tools as a researcher, building on the modules of the AI Literacy 2027 program. Students who have not taken that program should read its Modules 6 to 8 before class.

## Prompt engineering for research

A prompt is more than a question: for research work it should be a *brief*. A useful brief has five elements:

1. **Task:** what the model must produce, stated as a verb and an object ("Compare the selection schemes used in these three papers").
2. **Context:** what the model needs to know: the project, the audience, the material it should rely on.
3. **Constraints:** what it must not do (invent references, change the algorithm, exceed a length).
4. **Output format:** a table, a JSON object, a function with a given signature, a paragraph of a given length.
5. **Verification:** what the model should show so that the answer can be checked: the assumptions, the calculation, the source of each claim, the tests that the code passes.

The common prompting techniques (zero-shot, few-shot, role, decomposition, and reasoning prompts) remain useful, but with current reasoning models the practical rule is different from a few years ago: do not ask for a long chain of thought for its own sake; ask for what you need in order to *check* the answer. Iterate: read the output critically, identify what is missing or wrong, and refine the brief rather than starting over.

**Research-specific rules.**

- **Citations can be invented.** Never cite a paper you have not opened. Ask the model for search terms and candidate papers, then find and read the papers yourself.
- **Code can be wrong in plausible ways.** Ask for tests and run them; compare a new implementation with a known result (for example, the optimum of a benchmark function or the output of a library).
- **Numbers must come from your experiments.** A model can help to analyze results, but every number in your paper must come from your own runs.

## Context engineering

Context engineering is the design of everything a model can see when it works: instructions, documents, data, examples, tool results, and memory. Three ways of giving a model knowledge are worth distinguishing:

1. **In the prompt:** paste or attach the material (a paper, a dataset sample, a code file). Simple and precise, limited by the context window and by attention to long inputs.
2. **Retrieval-augmented generation (RAG):** store the material in a searchable collection, retrieve the relevant passages for each question, and give only those to the model. Useful for a literature collection or a large code base.
3. **Persistent context:** project instructions, workspaces, and memory that apply to every conversation of a project (for example, a description of your research question, your notation, and your coding conventions).

For a research project, a practical setup is a workspace (or project) that holds your proposal, your key papers, your code repository, and a short instruction file with your research question, the algorithms involved, and the rules above. Keep this context *current* and *consistent*: an outdated draft or a superseded result in the context will be used as if it were true.

## AI agents

An AI agent is a system in which a model plans and executes a sequence of actions with tools (web search, code execution, file editing, connectors to services) in a loop: it observes, decides, acts, and observes the result, until the task is done or it needs help. Coding agents can read a repository, run experiments, and propose changes; research agents can search the literature and produce a structured report.

Delegating to an agent is effective when the task is bounded and checkable. A good **delegation brief** states the goal, the inputs, the allowed tools and permissions, the expected deliverable, how success will be checked, and when the agent must stop and ask. The researcher's job shifts from doing every step to **supervising**: reviewing the plan, inspecting intermediate results, and verifying the deliverable. Two risks deserve attention. *Prompt injection*: instructions hidden in content the agent reads (a web page, a PDF) may try to change its behavior. *Excessive agency*: giving an agent more permissions than the task needs increases the damage a mistake or an attack can do. Do not delegate decisions you cannot verify, such as the interpretation of your results or the claims of your paper.

## Documenting AI use

Every deliverable in this course includes an **AI use statement** with three parts: (1) the tools and models used (with version or date); (2) what they were used for (literature search, code drafting, debugging, editing); and (3) how their output was verified. In the research paper, this statement goes in the acknowledgments or in a short section before the references, following the policy of the target venue. When an LLM is part of the *method* (as in the GenAI track), it is not a tool to acknowledge but a component to describe: the model, version, prompts, parameters, number of calls, and cost must be reported so that the experiment can be reproduced.

## Check your understanding

1. Rewrite the prompt "Explain ACO" as a research brief for a specific purpose of your project.
2. What would you put in the persistent context of a project workspace for your research topic? What would you leave out, and why?
3. Write a delegation brief for an agent that must implement a baseline algorithm and report its results on three benchmark functions.
4. List three checks that would catch an invented reference, and two that would catch a subtly wrong implementation.
5. If an LLM is used as a mutation operator in your algorithm, which details must the paper report for the experiment to be reproducible?

## Further reading

- L. N. de Castro, *AI Literacy Program, 2027 Edition*, FGCU AI Academy, Modules 6 to 8 ([repository](https://github.com/lndecastro/AI_Literacy_2027)).
- Anthropic, "Prompt engineering overview" and "Building effective agents," documentation and engineering notes, 2024 to 2026.
- P. Lewis et al., "Retrieval-augmented generation for knowledge-intensive NLP tasks," *Advances in Neural Information Processing Systems*, 2020.
