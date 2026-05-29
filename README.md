# BART Fine-tuning for Abstractive Text Summarization

Fine-tuned `facebook/bart-base` (~140M parameters) on the [ILSUM 1.0](https://huggingface.co/datasets/ILSUM/ILSUM-1.0) English dataset for abstractive text summarization.

## Overview
- Fine-tuned BART-base using HuggingFace Trainer API with gradient checkpointing for memory efficiency
- Preprocessing pipeline with tokenization, padding, and label masking (-100 for pad tokens)
- Evaluated using ROUGE-1, ROUGE-2, and ROUGE-L metrics

## Tech Stack
`PyTorch` `HuggingFace Transformers` `Datasets` `Evaluate` `ROUGE`

## Dataset
ILSUM 1.0 - English (Article → Summary pairs)
