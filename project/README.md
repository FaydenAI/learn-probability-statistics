# Is model A really better than model B?

You build a notebook that runs two sentiment models on the same 872 sentences, puts an error bar on each score and on the gap between them, runs the shuffle test, says whether the gap is real and how many sentences it would take to tell, then does the same for two models you pick. This is the project of *Probability and Statistics for AI* on [faydenai.com](https://faydenai.com/learn/probability-statistics/prob-project).

It takes about 3 hours. You need: your own computer, with uv; Windows, Linux or a Mac with Apple silicon, since PyTorch no longer ships for Intel Macs; about 2 GB of disk for the packages and the models; or Colab, which needs a Google account.

## How to do it

Work in `starter/`, one notebook a part, from the top. A cell under **Your turn** is yours to finish, and the cell after it checks your work. `solution/` is the finished project: read it when you are stuck, or afterwards, to compare.

On your own computer, these lines open the starter in Jupyter; Colab, from each part's link below, is the other way in.

```bash
git clone https://github.com/FaydenAI/learn-probability-statistics.git
cd learn-probability-statistics/project
uv sync
uv run jupyter lab
```

| Part | What you build | Open |
|---|---|---|
| 1. Two models, one test | Model A is DistilBERT, trained to say whether a sentence is positive or negative. Its page claims 91.06% right on SST-2's 872 test sentences, short lines from film reviews. Model B starts from BERT, the bigger model DistilBERT was made from, and was trained for the same job: 110 million weights to A's 67 million. Here you run both on the same sentences and see where each one is right. | [notebook](starter/01-two-models-one-test.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-probability-statistics/blob/main/project/starter/01-two-models-one-test.ipynb) |
| 2. An error bar on every score | Two scores, 1.49 points apart, from one test of 872 sentences. Here each score gets its error bar by the bootstrap, and then the gap gets its own, drawn on the same sentences for both models. Last, a second score, the surprise, gets one too, and it tells another story. | [notebook](starter/02-an-error-bar-on-every-score.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-probability-statistics/blob/main/project/starter/02-an-error-bar-on-every-score.ipynb) |
| 3. Luck, or a real gap? | On right answers, the gap's bar runs from about zero to three points. Here the shuffle test asks the same question another way: if the two models were equally good, how often would luck alone give a gap this big? Then you write the verdict, and work out how many sentences it would take to settle it. | [notebook](starter/03-luck-or-a-real-gap.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-probability-statistics/blob/main/project/starter/03-luck-or-a-real-gap.ipynb) |
| 4. Two models of your own | Now the whole comparison in one function, and two models you pick. You write `compare`, check it on the videos' 200 questions, and then run it on two sentiment models from the Hub. This part is yours: each cell starts empty. | [notebook](starter/04-two-models-of-your-own.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-probability-statistics/blob/main/project/starter/04-two-models-of-your-own.ipynb) |

Run on Python 3.12, PyTorch 2.15.0, transformers 5.25.0, datasets 5.2.0, NumPy 2.5.5, SciPy 1.18.1, matplotlib 3.11.2. Checked on 2026-12-01.
