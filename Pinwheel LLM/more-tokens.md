---
sort: 5
---

# What Happens When a 50M Model Reads Ten Billion Tokens?

Our first baseline read a billion tokens, or about 20 tokens per parameter. How much more could a model that size learn if we kept feeding it text? An early test with our AdamW recipe gave us a reason to keep going. At 1B, 2.5B, and 4B tokens, validation bits per byte (BPB) fell from 1.0850 to 1.0430 to 1.0250. We took our improved v1 model, opened up the full FineWeb-Edu sample, and set the budget at ten billion tokens.

## Giving every model a chance to finish

A model's score usually improves during the final stretch when we lower the learning rate. Simply taking a snapshot halfway through a long run would put it at a disadvantage against a shorter run that had already cooled down. We saved checkpoints while the learning rate was steady, then gave each branch the last fifth of its budget to cool down. For instance, to measure the 4B result we took the 3.2B checkpoint and trained a copy for another 800M tokens while the main run continued.

| Total training tokens | Final validation BPB | HellaSwag accuracy |
|---:|---:|---:|
| 1B | 1.0609 | 28.14% |
| 2B | 1.0311 | 28.53% |
| 4B | 1.0075 | 29.27% |
| 8B | 0.9886 | 30.21% |
| 10B | 0.9836 | 30.81% |

Doubling the budget from 1B to 2B improved BPB by about 0.030. The next two doublings gained about 0.024 and 0.019. The gains were getting smaller, but we could still measure an improvement at 10B. The main run took about 17.1 hours, with additional time for the cooldown branches. Those branches share part of their training history, so the five results describe one training trajectory.

There is a second detail hidden in the token count. The data loader picks random stretches of text and can pick the same stretch more than once. In the earlier 4B AdamW run, we estimate that the model visited about 2.53 billion distinct positions in the training file. A larger budget buys both more weight updates and more previously unseen text. This experiment changed both.

## Where did we catch GPT-2?

We had set ourselves a target on HellaSwag. Each question gives the model an everyday situation and four possible continuations. We score each continuation and check whether the model prefers the plausible one. Random guessing gets about 25%. We ran the published GPT-2 124M weights through the same evaluation and got **29.89%**. Pinwheel went from below that mark at 4B to above it at 8B, reaching **30.81%** at 10B.

A separate comparison shows why it helps to name the test when reporting a result. The earlier 4B AdamW model scored 1.0250 BPB on held-out educational web pages, while GPT-2 scored 1.0287 on the same text. FineWeb-Edu is familiar territory for Pinwheel. After we removed evaluation windows with exact 64-token matches in our 4B training file, the scores became 1.0361 for Pinwheel and 1.0352 for GPT-2, enough to reverse the order. The two models were close on those pages. Grammar, practical knowledge, and predicting the last word of a passage each needed their own test. [Training budgets and evaluation results](https://github.com/pancerZH/pinwheel-llm#milestones)
