---
sort: 7
---

# Pinwheel LLM

Our first language model could tell a story about a dog. Asked to finish “The capital of France is,” it told another story. We wanted to see how much further we could take that model with 50.7 million parameters and a graphics card with 16 GB of memory.

These seven posts follow the experiments from the first training run to the two models we kept for later work. We start with what the model reads and how we score a prediction. Then we change how it learns, try giving it more layers, and see what happens when it reads ten billion tokens. The last two posts look at what a smaller training run can learn from the finished model and how changing the reading material affects the skills it picks up.

{% include list.liquid all=true %}

The experiment tree gives the settings and scores for individual runs. The training walkthrough follows a piece of text through a single training step. [Experiment tree](https://wenzhe.one/pinwheel-llm/tree/) · [Training walkthrough](https://wenzhe.one/pinwheel-llm/) · [Source code](https://github.com/pancerZH/pinwheel-llm)
