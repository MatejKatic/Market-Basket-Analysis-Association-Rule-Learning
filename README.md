# Market Basket Analysis — Association Rule Learning

> Discovering which products are bought together in **7,501 retail transactions**, using the **Apriori** and **Eclat** approaches to association rule learning.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![apyori](https://img.shields.io/badge/apyori-1.1.2-4B8BBE)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Overview

Market basket analysis looks for rules of the form *"customers who buy A also tend to buy B"*. Retailers use such rules for product placement, bundles, cross-selling and recommendations.

This project mines pairwise product rules from a log of shop transactions in two ways:

| Approach | What it reports | Files |
|---|---|---|
| **Apriori** | Rules ranked by **lift**, with support and confidence | `apriori.ipynb` / `.py` |
| **Eclat** | Product pairs ranked by **support** only | `eclat.ipynb` / `.py` |

## Dataset

`Market_Basket_Optimisation.csv` holds **7,501 transactions**. Each row is one basket, with up to 20 product names per row and no header line.

## Key metrics

| Metric | Meaning |
|---|---|
| **Support** | Share of all baskets that contain the product pair |
| **Confidence** | Share of baskets containing product A that also contain product B |
| **Lift** | How much more likely B is bought when A is in the basket, compared with B's overall popularity (lift > 1 means a positive association) |

## Method

1. **Preprocessing** — the CSV is converted into a list of transactions, each a list of product names.
2. **Rule mining** — both scripts use the [`apyori`](https://pypi.org/project/apyori/) package with these thresholds:

   | Parameter | Value | Effect |
   |---|---:|---|
   | `min_support` | 0.003 | the pair must appear in at least 0.3 % of all baskets (about 23 transactions) |
   | `min_confidence` | 0.2 | the rule must hold in at least 20 % of the baskets containing product A |
   | `min_lift` | 3 | only clearly positive associations are kept |
   | `min_length` / `max_length` | 2 | rules relate exactly two products |

3. **Presentation** — the raw output is reshaped into a pandas DataFrame and sorted.

The Eclat script reuses the same `apyori` call and keeps only the support of each product pair. It is therefore a simplified, support-only view of the same rules rather than a separate tid-list implementation of Eclat.

## Results

Output recorded in the notebooks. Nine product pairs pass the thresholds.

### Apriori — rules sorted by lift

| # | Customers who buy… | …also tend to buy | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | fromage blanc | honey | 0.33 % | 24.5 % | 5.16 |
| 2 | light cream | chicken | 0.45 % | 29.1 % | 4.84 |
| 3 | pasta | escalope | 0.59 % | 37.3 % | 4.70 |
| 4 | pasta | shrimp | 0.51 % | 32.2 % | 4.51 |
| 5 | whole wheat pasta | olive oil | 0.80 % | 27.1 % | 4.12 |
| 6 | tomato sauce | ground beef | 0.53 % | 37.7 % | 3.84 |
| 7 | mushroom cream sauce | escalope | 0.57 % | 30.1 % | 3.79 |
| 8 | herb & pepper | ground beef | 1.60 % | 32.3 % | 3.29 |
| 9 | light cream | olive oil | 0.32 % | 20.5 % | 3.11 |

### Eclat — product pairs sorted by support

| # | Product 1 | Product 2 | Support |
|---:|---|---|---:|
| 1 | herb & pepper | ground beef | 1.60 % |
| 2 | whole wheat pasta | olive oil | 0.80 % |
| 3 | pasta | escalope | 0.59 % |
| 4 | mushroom cream sauce | escalope | 0.57 % |
| 5 | tomato sauce | ground beef | 0.53 % |
| 6 | pasta | shrimp | 0.51 % |
| 7 | light cream | chicken | 0.45 % |
| 8 | fromage blanc | honey | 0.33 % |
| 9 | light cream | olive oil | 0.32 % |

**Reading the results:** the strongest association is *fromage blanc → honey* (customers who buy fromage blanc are about five times more likely to buy honey than the average customer), while *herb & pepper + ground beef* is by far the most frequent pair. The two rankings answer different questions — "which link is strongest?" versus "which pair is most common?".

## Project structure

```text
.
├── Market_Basket_Optimisation.csv   # 7,501 transactions, one basket per row
├── apriori.ipynb                    # Apriori, notebook version
├── apriori.py                       # Apriori, script version
├── eclat.ipynb                      # Eclat, notebook version
└── eclat.py                         # Eclat, script version
```

## Getting started

**Requirements:** Python 3 with NumPy, pandas, Matplotlib and apyori.

```bash
git clone https://github.com/MatejKatic/Market-Basket-Analysis-Association-Rule-Learning.git
cd Market-Basket-Analysis-Association-Rule-Learning
pip install numpy pandas matplotlib apyori
```

The result tables are displayed as DataFrames, so the notebooks (`apriori.ipynb`, `eclat.ipynb`) are the most convenient way to run the analysis — open them in Jupyter or Google Colab and keep the CSV next to the notebook. The `.py` files contain the same code for use in an interactive Python session.

## About this project

This is a study project from a series of hands-on machine-learning exercises. The notebooks follow a guided course format and are kept here as a reference implementation.

## Related repositories

| Repository | Topic |
|---|---|
| [Data_Preprocessing_Tools](https://github.com/MatejKatic/Data_Preprocessing_Tools) | Data preprocessing: imputation, encoding, splitting, scaling |
| [Regression-Modeling-for-Business-Data-Prediction](https://github.com/MatejKatic/Regression-Modeling-for-Business-Data-Prediction) | Six regression techniques |
| [Social-Network-Ads-Classification](https://github.com/MatejKatic/Social-Network-Ads-Classification) | Seven classification models compared |
| [Mall-Customer-Segmentation](https://github.com/MatejKatic/Mall-Customer-Segmentation) | K-Means and hierarchical clustering |
| **Market-Basket-Analysis-Association-Rule-Learning** (this repository) | Apriori and Eclat association rules |
| [Ad-Optimization-Bandit-Algorithms](https://github.com/MatejKatic/Ad-Optimization-Bandit-Algorithms) | UCB and Thompson Sampling |
| [Deep-Learning-Neural-Networks](https://github.com/MatejKatic/Deep-Learning-Neural-Networks) | ANN and CNN with TensorFlow / Keras |

---

Maintained by [MatejKatic](https://github.com/MatejKatic)
