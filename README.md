# Clinical Trial Search Engine

Information-retrieval pipeline that retrieves relevant clinical trials for a patient
description, evaluated on the **TREC 2021 Clinical Trials track** benchmark.
Course project (Information Retrieval and Recommender Systems, BSc Artificial
Intelligence, University of Pavia) by Samuele Pittore.

## Approach

- **Baseline:** BM25 over an index of the most relevant trial fields (brief title,
  brief summary, detailed description, eligibility inclusion criteria, condition).
- **Advanced pipeline:** BM25 → RM3 query expansion (brief titles) → BM25 → hard
  boolean filter on gender/age metadata, fused with a second BM25 run and a PL2
  model over the inclusion criteria.
- Fusion weights tuned on the benchmark; component ablation included in the notebook.
- A bi-encoder reranking trial is documented in the notebook, including why it
  underperformed query expansion here.

## Results

- **P(rel=2)@10 = 0.362** on the TREC 2021 Clinical Trials track
- Best **nDCG@10 = 0.541** during fusion tuning

## Usage

Open `Clinical-Trials-Search-Engine.ipynb` in Jupyter or Google Colab and run the
cells in order: the notebook downloads the benchmark (documents, queries, qrels),
builds the indexes, and evaluates baseline and advanced pipeline end to end.
