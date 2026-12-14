# CS640 3D Atlas

An interactive study companion for a full artificial intelligence course. The atlas contains 24 browser-based 3D maps, one per lecture, with guided walkthroughs and exam-style practice questions.

[Explore the atlas](https://kuromi1kow.github.io/cs640-3d-atlas/)

## Course topics

- **Search** — state-space search, constraint satisfaction, rule-based systems, and adversarial search.
- **Planning** — sequential decisions, Markov decision processes, Monte Carlo methods, and reinforcement learning.
- **Learning** — hidden Markov models, neural networks and their training, convolutional and recurrent networks, and generative models.
- **Reasoning** — language structure, machine translation, transformers, large language models, and neurosymbolic reasoning.

## Using the maps

Open a lecture from the atlas, follow its walkthrough, or explore the model by rotating and zooming. Select cells to inspect computed values, try the interactive controls, and use the practice questions to check your understanding. The atlas includes light and night themes.

## Run locally

Serve the repository root with a static HTTP server. No build step is required.

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) in your browser.
