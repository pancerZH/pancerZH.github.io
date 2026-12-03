---
sort: 11
---

# What Did the Judge Like About a Six-Word Summary?

“A bridge has collapsed in Goa.” That was my model's entire summary of a news report. Two language models each gave it 7 out of 10 overall. When I asked them to grade how much of the news it conveyed, both gave it a 3. The difference helped explain what a small model had learned from a much larger judge.

## Two ways to grade the same homework

I used XSum, where the body of a news article is the input and its one-sentence lead is the reference. I trained M2 on 100,000 examples, then made two copies of that summarizer. Both saw the same fresh articles in the same order and wrote eight candidate summaries for each. For one copy I scored how many words it shared with the reference, using F1. For the other I had a language model read the article and score the candidates from 1 to 10. The judging quota limited the experiment to 150 updates, so I compared the two copies at that point.

I measured word overlap and length on 2,000 held-out articles. For the first 200, I shuffled the three models' outputs and the human reference for each article and hid their identities. I asked both the judge used during training and a second judge that had never supplied a training reward to score them.

| Summary | Word overlap, F1 | Mean words | Training judge, out of 10 | Second judge, out of 10 |
|---|---:|---:|---:|---:|
| Before reward training | 26.67 | 18.6 | 2.50 | 2.50 |
| Reward word overlap | 28.86 | 20.9 | 2.44 | 2.46 |
| Reward the judge's score | 24.58 | 13.0 | 3.56 | 3.60 |
| Human reference | — | 20.7 | 7.34 | 7.61 |

Each reward improved the score it paid for. The interesting cell for me was the 3.60. A fresh judge also preferred those summaries, even though they shared fewer words with the published lead. They were about 30% shorter than the starting model's summaries. Only 21% contained a name or number missing from the article, down from 55%. That last check is easy to automate, though a name present in an article can still be used incorrectly.

## Asking the judges two smaller questions

I graded the same summaries again. One score asked whether the article supported the claims. The other asked how well the sentence conveyed the main news, assuming its claims were true. The judge-trained model gained 1.93 and 1.84 points on support according to the two judges. On informativeness the changes were −0.12 and +0.04. The second judge returned usable scores for 190 of the 200 articles on this finer-grained test.

The Goa story shows how both judgments can be reasonable. The published lead reported deaths and people feared missing. The judge-trained reader committed only to a bridge collapse and its location. Both judges gave that sentence 10 for source support. The overlap-trained reader ventured a death toll of at least ten, earning some of the same words as the published lead while introducing an unsupported figure.

For this 50M model, I could buy a sentence with fewer unsupported details. The experiment gave me little evidence that I could buy a better choice of which details to include. Keeping those two scores beside the overall grade made the gap to the human reference easier to understand. [Summarization results](https://github.com/pancerZH/pinwheel-llm/blob/main/docs/stage-5-post-training.md) · [Judging code](https://github.com/pancerZH/pinwheel-llm/blob/main/pinwheel/judge.py)
