---
sort: 10
---

# What Can the Model Learn from Eight Answers to One Question?

Suppose the answer in the passage is “Carolina Panthers.” In supervised fine-tuning I show the model those words. I can also let it answer the question eight times. “Panthers” earns partial credit, “Carolina Panthers” earns full credit, and another team's name earns none. Now the model has examples of its *own* choices to learn from. I wanted to know how much that would buy over another round of ordinary reading lessons.

## Giving both methods the same questions

I split the SQuAD training articles in half. For each of four random seeds I taught M2 to answer questions on the first half, then made two copies. Both copies saw the 39,408 distinct questions in the second half over 616 updates. One kept learning from the reference answers. The other sampled eight answers per question and shifted probability toward those that scored above the group average, with a penalty for moving too far from its starting model. This method is called Group Relative Policy Optimization, or GRPO. I selected each method's learning rate on separate development questions.

| Model (mean across four seeds) | SQuAD F1 | Six outside sources, mean F1 |
|---|---:|---:|
| After the first half | 69.61 | 37.01 |
| Continue with reference answers | 71.11 | 36.70 |
| Continue with rewards | 72.28 | 38.17 |

More supervised training improved answers on new SQuAD articles. Its gain disappeared when I changed sources. GRPO finished ahead of continued SFT on the outside sources in all four runs, by **1.47 F1 points** on average. The 95% interval across seeds was +0.81 to +2.13. I had chosen two points as the gain I wanted to see. Generating all those answers also took about ten times as much training time for the continuation. I can put a price on the measured gain, though I didn't test what ten times the supervised training budget could buy.

## What if the reader gets a second try?

For one seed I drew sixteen answers per question from each model. This time I counted a question as solved if any of the allowed attempts exactly matched a reference. That measures how often a correct answer is available to someone who can recognize it.

| Attempts on the six outside sources | Starting reader | More supervised training | GRPO |
|---|---:|---:|---:|
| 1 | 23.56% | 20.19% | 27.22% |
| 4 | 36.34% | 34.32% | 35.54% |
| 16 | 48.69% | 48.37% | 43.06% |

If I only had one try, I would use the reward-trained reader. With sixteen tries, its answers covered fewer questions. Across the 7,719 prompts there were 313 where only GRPO sampled a correct answer and 746 where only the starting reader did. That helped me interpret the one-try gain. The reward made a good answer easier to draw on some questions while other answers became hard to find.

## The answer that kept typing

I ran two deliberately awkward variants to see what the scoring rule allowed. When I rewarded only the fraction of reference words present, the model earned full credit as soon as it wrote “golden anniversary.” It went on to describe gold-themed initiatives and kept every point. Average output grew from about seven tokens to sixteen. F1 on the outside sources fell to 31.41.

When I skipped supervised fine-tuning and trained directly from M2, the model learned to write “Carolina Panthers” and fill the rest of its 32-token allowance with hash marks. The scorer strips punctuation, so that answer could earn full credit. I found the padding in 94% of its greedy answers. By comparison, changing the group size from four to sixteen gave smaller score differences than I saw from simply repeating my default run. Reading a few answers before normalization told me more about the reward than another small sweep would have. [Reward experiments](https://github.com/pancerZH/pinwheel-llm/blob/main/docs/stage-5-post-training.md) · [GRPO implementation](https://github.com/pancerZH/pinwheel-llm/blob/main/pinwheel/grpo.py)
