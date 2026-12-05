# Week 7 – Generative AI Programming Practical

## Project Title
**Inspecting Next-Token Probabilities Using GPT-2 and Hugging Face Transformers**

## Objective
To inspect next-token probabilities from a small open-source language model using Hugging Face Transformers.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- GPT-2 (`openai-community/gpt2`)
- CSV

## Project Structure
```text
week7/
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
└── week7_probability_results.csv
```

## Implementation
1. Load the GPT-2 tokenizer and causal language model.
2. Define four text prompts.
3. Convert prompts into token IDs.
4. Obtain model logits for the next-token position.
5. Apply Softmax to convert logits into probabilities.
6. Extract the top 5 candidate tokens using Top-K.
7. Save the results into a CSV file.

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Execution

```bash
python main.py
```

## Output
The program generates:

`week7_probability_results.csv`

The CSV contains:
- Prompt
- Rank
- Candidate Token
- Token ID
- Probability

There are 20 candidate records generated from 4 prompts, with 5 candidates per prompt.

## Result
Successfully inspected GPT-2 next-token logits and probabilities using PyTorch and Hugging Face Transformers. The top 5 candidate tokens were extracted for each prompt and saved into a CSV file.

## Conclusion
This practical demonstrates how a language model calculates probability distributions over possible next tokens and how Top-K selection identifies the most probable candidates.
