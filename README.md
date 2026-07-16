# Skill Demand in AI/ML Job Postings: Topic Models and Embeddings

Analyzing what employers actually mean by "AI/ML skills" — using NLP to turn
thousands of job postings into a map of the labor market.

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
├── data/               # raw and processed job posting data (or a data source note, if not included)
├── notebooks/           # exploratory analysis and modeling notebooks
├── src/                 # scripts for embeddings, topic modeling, classification
├── outputs/              # figures, tables, model artifacts
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/annagtz1/skill-demand-ai-ml-job-postings.git
cd skill-demand-ai-ml-job-postings
pip install -r requirements.txt
```

Then run the main notebook or script (e.g. `notebooks/01_topic_modeling.ipynb`)
to reproduce the embeddings, topic model, and classifier.

## Tools

Python · word embeddings · structural topic modeling (STM) · scikit-learn

## Data source

Dataset: “Data Science Job Postings & Skills (2024)” from Kaggle.

Source URL: https://www.kaggle.com/datasets/asaniczka/data-science-job-postingsand-skills

Data were originally scraped from LinkedIn and include job titles, companies, locations,
extracted skill lists, and free‑text job summaries.

## Author

Anna Gutierrez — [portfolio](https://annagtz1.github.io) · [LinkedIn](https://www.linkedin.com/in/anna-gutierrez-m-s/)
