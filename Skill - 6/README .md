# GEN AI – Skill 6: Generative AI Programming Practical

## Objective
Evaluate the Llama 3.2 language model using a golden question set containing 30 questions with expected answers, keywords, and source references.

## Tools and Technologies
- Python
- Ollama
- Llama 3.2
- Google Colab
- Pandas
- Requests

## Project Files
- `main.py` – Main evaluation program
- `golden_set.json` – Golden question dataset
- `requirements.txt` – Python dependencies
- `baseline_results.csv` – Baseline evaluation results
- `GEN_AI_SKILL_6.ipynb` – Google Colab notebook

## Evaluation Summary

| Metric | Result |
|---|---:|
| Total Questions | 30 |
| Successful Responses | 30 |
| PASS | 13 |
| REVIEW | 17 |
| Errors | 0 |
| Average Keyword Coverage | 53.89% |

## Model Information
- Model: Llama 3.2
- Release: v0.1
- Evaluation Type: Baseline Run

## Evaluation Method
The program compares the model's generated answers against expected keywords.
A keyword coverage score of 60% or above is marked PASS. Scores below 60% are marked REVIEW.

## Result
The baseline evaluation was completed successfully for all 30 questions.
All responses were recorded in `baseline_results.csv`.

Note: Keyword coverage is a basic lexical evaluation metric and does not independently establish factual accuracy or semantic correctness.
