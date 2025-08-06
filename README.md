# Wekeza PAL Reasoning

This project combines the strengths of **Program-Aided Language Models (PAL)** with the **Wekeza LLM**, a fine-tuned financial assistant for the Kenyan market.

Instead of letting the LLM perform calculations internally (which can lead to errors), this notebook delegates computation to a Python interpreter. The LLM focuses on interpreting user questions and generating executable code — enabling accurate, verifiable answers to financial queries.

## 🔍 What’s Inside

- Minimal PAL-style implementation using `distilgpt2-wekeza-finetuned_v5_cot_lora`
- Real-time execution of LLM-generated Python code
- Example queries related to savings, investment goals, and interest calculations

## 🤖 Model Used

- `distilgpt2-wekeza-finetuned_v5_cot_lora` — fine-tuned on Kenyan financial Chain-of-Thought instruction data

## 📈 Why PAL?

Inspired by the paper [Program-Aided Language Models (PAL)](https://arxiv.org/abs/2211.10435), this approach enhances:
- Arithmetic accuracy
- Logical reliability
- Domain specificity for finance use cases

## 🚀 Use Cases

- Personal savings planning  
- Target-based investment returns  
- Compound interest projections  
- Budget allocation calculations

## 🛠️ Requirements

- Python 3.10+
- `transformers`, `torch`, `peft`  
- Jupyter Notebook


