# Skill Demand in AI/ML Job Postings: Topic Models and Embeddings

Analyzing what employers actually mean by "AI/ML skills" — using NLP to turn
thousands of job postings into a map of the labor market.

See the [project poster](./skill-demand-poster.pdf) for a one-page visual
summary, or the full write-up below for the complete analysis.

## Overview

Large-scale AI/ML and data science job postings were analyzed to identify
in-demand technical and non-technical skills across industries, using NLP
and text-as-data methods. The goal was to move past simple keyword counts
and understand how skills cluster and relate to each other.

## Approach

- Applied **word embeddings** and clustering to uncover distinct skill
  ecosystems (Cloud/Platforms, MLOps/Infrastructure, Big Data, LLMs, Core
  Languages).
- Used **structural topic modeling (STM)** to identify latent themes across
  postings.
- Built a **supervised classification model** to predict whether a posting
  is tech-focused.

## Key findings

- The skill clusters point to **specialization rather than replacement** —
  AI/ML infrastructure roles are emerging alongside, not instead of,
  established data roles.
- The classifier separates tech-focused postings with **0.97 AUC**.
- **Cloud and MLOps terms** (AWS, Docker, Kubernetes) were stronger positive
  signals of a tech-focused posting than LLM-specific terms.
- Python and SQL remain central across nearly every cluster.

## Repository structure

```
├── skill-demand-poster.pdf                # one-page visual summary
├── skill-demand-ai-ml-job-postings.qmd    # full source code, analysis, and interpretation
├── skill-demand-ai-ml-job-postings.pdf    # rendered write-up with all output and visualizations
└── README.md
```

## How to run

This project was rendered to PDF from the accompanying `.qmd` file — see
**`skill-demand-ai-ml-job-postings.pdf`** for the full analysis with output
(word clouds, embedding neighbors, topic model results, classifier
performance).

To reproduce the analysis yourself, you'll need R with the following
packages: `tidyverse`, `tidytext`, `quanteda`, `quanteda.textplots`,
`quanteda.textstats`, `text2vec`, `caret`, `glmnet`, `randomForest`,
`stm`, `tm`, `pROC`, and `doParallel`. Update the file paths in the data
import chunk to point to your local copy of the dataset, then render with:

```bash
quarto render skill-demand-ai-ml-job-postings.qmd
```

**Note on compute:** several steps here are heavier than a typical free
cloud environment (e.g. Posit Cloud's free tier) can comfortably handle —
GloVe embedding training via `text2vec`, parallelized cross-validated
`glmnet`, and the `stm::searchK` sweep across multiple K values with 10
runs each, all on ~12,000 documents. These ran locally with more available
memory than most free tiers provide; expect to reduce sample size, lower
`runs`/`K` values, or use a machine with more RAM if reproducing from
scratch.

## Tools

R · quanteda · text2vec (GloVe embeddings) · stm (structural topic
modeling) · glmnet · Quarto

## Data source

[Data Science Job Postings & Skills (2024)](https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills)
via Kaggle — originally scraped from LinkedIn. ~12,200 postings after
preprocessing, spanning job titles, companies, locations, extracted skill
tags, and free-text summaries.

## Author

Anna Gutierrez — [Portfolio](https://annagtz1.github.io) · [LinkedIn](https://www.linkedin.com/in/anna-gutierrez-m-s/)
