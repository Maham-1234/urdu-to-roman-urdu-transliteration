# Urdu to Roman Urdu Transliteration – Poetry Project

This repository contains my NLP mini-project: a sequence-to-sequence model that transliterates **Urdu poetry** into Roman Urdu. The goal was to experiment with low-resource poetic text and build a working neural machine translation (NMT) pipeline from scratch using PyTorch.

---

## Project Overview

Transliterating Urdu poetry into Roman Urdu is challenging due to:

- Creative spellings and poetic expressions.
- Low-resource nature of poetic datasets.
- Maintaining meaning, rhythm, and flow.

To tackle this, I implemented:

- **Data preprocessing and normalization** for both Urdu and Roman Urdu.
- **Custom SentencePiece tokenizers** for subword-level representation.
- **Seq2Seq model with attention**: BiLSTM encoder and LSTM decoder.
- **Training pipeline** with teacher forcing, gradient clipping, and careful weight initialization.

---

## Dataset

I used the [urdu_ghazals_rekhta](https://github.com/amir9ume/urdu_ghazals_rekhta) dataset, which contains:

- Urdu poetry (Ghazals)
- English transliteration
- Hindi script

For this project, I extracted **Urdu → Roman Urdu pairs**, applying preprocessing and normalization.

---

## Features

- **Data preprocessing:** Normalized characters, removed diacritics, standardized Roman Urdu spellings.  
- **Tokenization:** SentencePiece BPE tokenizers for Urdu and Roman Urdu.  
- **Model:** BiLSTM encoder, LSTM decoder with additive (Bahdanau) attention.  
- **Training:** Teacher forcing, custom weight initialization, gradient clipping.  
- **Evaluation:** BLEU score, perplexity, and qualitative examples.

---

## Installation

Clone the repository and install required packages:

```bash
git clone https://github.com/yourusername/urdu-poetry-nmt.git
cd urdu-poetry-nmt
pip install -r requirements.txt
