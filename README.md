# MeetingMind — Action-Item Extraction from Meeting Transcripts

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/REPO/blob/main/notebooks/MeetingMind_DS.ipynb)

MeetingMind turns English meeting transcripts into traceable action items (task, owner, deadline, priority, confidence and source sentence) plus a concise summary.

## Overview
The notebook compares rules + spaCy, word/character TF-IDF + Logistic Regression, optional zero-shot NLI, optional fine-tuned DistilBERT and a validation-tuned hybrid. It includes deadline/owner/priority extraction, evaluation plots, error analysis, a Gradio demo and export utilities.

## Results
Run the notebook to populate this table with measured values. No metrics are pre-filled.

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| B1 rules | — | — | — | — | — |
| B2 TF-IDF + Logistic Regression | — | — | — | — | — |
| B3 zero-shot NLI (if available) | — | — | — | — | — |
| DistilBERT fine-tuned (if available) | — | — | — | — | — |
| Hybrid | — | — | — | — | — |

## Run in Google Colab
1. Open the notebook with the badge (replace `USERNAME/REPO` after publishing).
2. Choose Runtime → Change runtime type. CPU supports the core workflow; a free T4 GPU can accelerate transformers when available.
3. Run Runtime → Run all. Keep `QUICK=True` for a smoke run; set it to `False` for longer training.
4. Restart the session if pip installation requires it, then run all cells again.
5. Review printed findings and saved `outputs/`, `artifacts/`, and `exports/`.

## Run locally
Python 3.10+:
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook notebooks/MeetingMind_DS.ipynb
```
Optional public-corpus and transformer branches need internet access and model downloads.

## Project structure
```text
MeetingMind/
├── notebooks/MeetingMind_DS.ipynb
├── data/
│   ├── synthetic_training.csv
│   ├── handwritten_evaluation.csv
│   └── generate_synthetic.py
├── src/helpers.py
├── outputs/       # generated
├── artifacts/     # generated checkpoints
├── exports/       # generated exports
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Dataset and evaluation notes
- Synthetic training examples are seeded templates, not real transcripts.
- The separate hand-written evaluation set contains at least 60 rows with owner and deadline gold labels for positive action items; meeting date is 2026-10-15.
- The optional public branch attempts `edinburghcstr/ami` and verifies its schema at runtime. Access, availability and license must be checked before reuse. Failure does not stop the notebook.
- Synthetic template overlap can inflate scores. The hand-written set is small and not a benchmark. Test metrics are computed once after validation-only tuning.

## Limitations
1. English-only and heuristic speaker attribution.
2. Synthetic training data and a small evaluation set limit generalization claims.
3. Free-tier GPU, model downloads and public dataset availability vary; optional branches skip when unavailable.

## Save to GitHub from Colab
1. Open the notebook in Colab.
2. Select File → Save a copy in GitHub.
3. Authorize GitHub, choose repository and branch, and save as `notebooks/MeetingMind_DS.ipynb`.
4. Add README, `data/`, `src/`, `requirements.txt`, `LICENSE` and `.gitignore` to the repository.
5. Replace `USERNAME/REPO` in the badge URL.
6. To run from the badge, open the README on GitHub and click Open in Colab, then choose Runtime → Run all.

## License
MIT. See LICENSE.
