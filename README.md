# Digital Advertising Budget Optimizer

**Project 2, Big Data Analytics** by Shamraiz Shahbaz Cheema (F2023376245)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ShamraizShahbazCheema/ad-budget-optimizer/blob/main/notebooks/Project2_Ad_Budget_Optimizer.ipynb)

A company advertises on Facebook, Instagram, Google, TikTok and YouTube. **Where should it spend the next Rs. 1 million?** This project simulates a year of ad data, calculates the marketing metrics, recommends a split, and compares Pandas, MapReduce and Spark from 10,000 to 10 million records.

> All data is simulated from my own assumptions, as the brief asks. The results show the method. They are not facts about real platforms.

## Recommendation

![Recommended split of the next Rs. 1 million](charts/03_recommendation.png)

The engine expects about 3% more revenue than repeating the past split. It does not put everything on Google, although Google has the best ROAS, because each extra rupee there earns less as spend grows.

## Platform metrics

| Platform | CTR | CPC (Rs) | Conversion rate | CPA (Rs) | ROAS |
|---|---:|---:|---:|---:|---:|
| Google | 4.49% | 20.04 | 5.12% | 391 | 5.09 |
| Facebook | 1.20% | 14.95 | 3.03% | 493 | 4.06 |
| Instagram | 1.00% | 20.03 | 3.71% | 540 | 3.69 |
| TikTok | 0.90% | 12.21 | 1.64% | 743 | 2.67 |
| YouTube | 0.60% | 26.78 | 2.30% | 1,165 | 1.76 |

## How the engine works

1. Learn the link between daily spend and revenue for each platform: `revenue = k x spend^b`.
2. Split the budget into steps of Rs. 10,000.
3. Give each step to the platform where it adds the most revenue.
4. Keep every platform between 5% and 40%.

To try another budget, change `BUDGET` in the notebook.

## Pandas vs MapReduce vs Spark

| Records | File size | Pandas | MapReduce | Spark |
|---:|---:|---:|---:|---:|
| 10,000 | 0.8 MB | 0.01 s | 0.04 s | Run in Colab |
| 100,000 | 7.7 MB | 0.08 s | 0.12 s | Run in Colab |
| 1,000,000 | 77.2 MB | 0.70 s | 0.48 s | Run in Colab |
| 10,000,000 | 772.2 MB | 7.35 s | 4.41 s | Run in Colab |

Everything runs on one 2-core machine, and every engine must return the same answer. MapReduce is my own Python version of the map, shuffle and reduce steps, not a Hadoop cluster.

## Run it

Press the Colab badge, then **Runtime > Run all**. The data is created by the notebook, so there is nothing to download. The 10-million-record file needs about 1 GB of disk; set `RUN_10M = False` to skip it.

## Files

| Path | Content |
|---|---|
| `notebooks/` | Full project |
| `charts/`, `results/` | Charts and tables made by the notebook |
| `data/` | Sample of 1,000 records and the data dictionary |
| `docs/viva_notes.md` | Presentation and viva notes |

## Credit

Starting idea from the brief: [tmlarocq-lgtm/marketing-campaign-analytics](https://github.com/tmlarocq-lgtm/marketing-campaign-analytics) by Tahir Larocque. The code and data here were written separately.
