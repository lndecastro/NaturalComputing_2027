# Natural Computing 2027

Course materials for **CAI 6930 Advanced Topics in Natural Computing** (Florida Gulf Coast University, Spring 2027), by Leandro de Castro, Ph.D.

This repository holds a Jupyter Book with concept pages and Google Colab notebooks that implement the standard algorithms of natural computing: neural networks, evolutionary algorithms, swarm intelligence, artificial immune systems, and quantum and quantum-inspired computing, together with a part on generative AI and a research project guide.

**Live book:** `https://lndecastro.github.io/NaturalComputing_2027/` (after the first deployment).

## Conceptual reference and copyright

The conceptual basis of the course is:

> L. N. de Castro, *Fundamentals of Natural Computing: Basic Concepts, Algorithms, and Applications*. Chapman & Hall/CRC (Taylor & Francis), 2006.

All text, code, and figures in this repository are original course materials. They do not reproduce the text, figures, or exercises of the book, which remain the property of the publisher.

## Build locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter-book build book --all
```

Open `book/_build/html/index.html` in a browser.

## Publish

Every push to `main` builds the book and publishes it to GitHub Pages through `.github/workflows/deploy.yml`.
