# Explainable Knowledge Tracing: Does Attention Show the Real Reason for Student Struggle?

IS 755 Advanced AI final project (UMBC) by Clay Girard and Pavithra Gottipati.

We test whether attention in knowledge tracing models (SAKT, AKT, AKT2) shows the
real reason for a prediction, using agreement with an expert skill hierarchy,
recency tests, deletion tests, and untrained / seed / held-out controls.

## Data
XES3G5M (kc_level): https://github.com/ai4ed/XES3G5M
Download it and set the path `D` in the notebook.

## Run
1. Install the packages in `requirements.txt`.
2. Open `knowledge_tracing_attention.ipynb` and run all cells (a GPU is recommended).
3. `report_figures_cell.py` regenerates the report figures from the printed results.

## Models
DKT, SAKT, AKT (simplified), AKT2 (with difficulty embeddings and encoder + retriever).
