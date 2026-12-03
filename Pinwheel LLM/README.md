---
sort: 7
---

# Pinwheel LLM

My first language model could tell a story about a dog. Asked to finish “The capital of France is,” it told another story. I wanted to see how far I could take it with 50.7 million parameters and a graphics card with 16 GB of memory.

The first seven posts follow pretraining, from that first story to the two models I kept after ten billion tokens. I tried different training recipes, changed the layers, and measured what a smaller run could learn from a finished model.

The next five posts follow post-training. I taught the model to answer from a passage, then tried asking in lower case and asking for facts the passage left out. I compared learning from examples with learning from a reward, tried using a second model to grade news summaries, and measured how long a reader actually waits for an answer in a browser. [Try the reading model](https://wenzhe.one/pinwheel-llm/demo/)

{% include list.liquid all=true %}

The experiment tree gives the settings and scores for individual runs. The training walkthrough follows a piece of text through a single training step. [Experiment tree](https://wenzhe.one/pinwheel-llm/tree/) · [Training walkthrough](https://wenzhe.one/pinwheel-llm/) · [Source code](https://github.com/pancerZH/pinwheel-llm)
