---
sort: 2
---

# Choosing a Learning Rate for a Billion Tokens

The learning rate controls how large a step the model takes when it updates its weights. We wanted to choose one for a billion-token run on English web pages. Training every candidate for that long sounded expensive, so we tried picking a winner after just 100 million tokens. Here are two candidates scored on the same held-out text. Lower bits per byte (BPB) is better.

| Learning rate | BPB at 100M tokens | BPB at 1B tokens |
|---|---:|---:|
| 0.001 | 1.668 | 1.1471 |
| 0.002 | 1.681 | 1.1212 |

At 100 million tokens we would have picked 0.001. At a billion, 0.002 led by about 0.026 BPB. We tried doubling the rate again to 0.004, and the score went back up to 1.1450. Even the way we started each run mattered. With only 20 warmup steps to bring the learning rate up to speed, the larger rates stalled early. Extending the warmup to 100 steps gave us the short-run results in the table. We kept **0.002** and used **1.1212 BPB** as our first baseline.

## How big a difference should we trust?

We repeated the billion-token run at 0.001 with three random seeds. A seed affects both the starting weights and the order in which the model sees the text. The scores were 1.1471, 1.1442, and 1.1445. Given that spread, we treated differences below about 0.005 between two individual runs as too small to act on for this recipe. The 0.026 gap between learning rates cleared that threshold comfortably.

We also tried models with roughly 5M, 10M, and 20M parameters, giving each about 20 tokens per parameter. All three smaller models did best at 0.004 among the rates we tested. When recording a learning rate, it pays to write down the model size and training budget beside it.

## How often should the model update its weights?

Batch size tells us how many tokens the model reads before making one update. In a billion-token run, a batch of about 524,000 tokens gives roughly 1,900 updates. A batch of about 131,000 gives roughly 7,600. Both processed text at about the same speed on our card. At the best learning rates we tested for each batch size, the large, medium, and small batches scored 1.1212, 1.1006, and 1.0996 BPB. The two smaller batches were close, and we chose the smaller of the two. The warmup lasted 100 steps in each case, so it covered different amounts of text. That limits how precisely this experiment can identify an ideal batch size.

We also changed the learning-rate schedule. We raised it at the start, held it steady for most of training, then lowered it to zero over the final fifth of the budget. This warmup, stable, decay schedule (WSD) made later experiments cheaper. We could save the model during the stable phase, let one copy cool down and finish, and keep training the other copy. We eventually used this trick to compare five token budgets.

With the smaller batch, WSD, and a learning rate of 0.002, three runs scored 1.0850, 1.0901, and 1.0919. Their mean of **1.0890** was about 0.032 below the first baseline. The variation between seeds had also grown. For this recipe we wanted a gap of about 0.01 BPB before calling a difference between two single runs meaningful. The trial that changed the schedule alone gained only about 0.008 and also changed the final learning rate, so we could say more about the recipe as a whole than about the shape of its cooldown. [Baseline and training recipe experiments](https://github.com/pancerZH/pinwheel-llm#milestones)
