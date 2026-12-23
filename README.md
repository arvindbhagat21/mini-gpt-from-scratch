# MiniGPT From Scratch

A character-level GPT-style language model built using Python and PyTorch.

## Project Overview

This project implements a Mini GPT language model from scratch, inspired by the Transformer architecture.

It is trained on the Tiny Shakespeare dataset to learn character patterns and generate Shakespeare-style text.

## Key Features

- Character-level tokenization
- Token and positional embeddings
- Causal self-attention
- Multi-head attention
- Feed-forward neural network
- Transformer blocks
- Residual connections and Layer Normalization
- Model training and validation
- Text generation
- Model checkpoint saving

## Technologies Used

- Python
- PyTorch
- Google Colab
- Tiny Shakespeare Dataset

## Model Configuration

| Parameter | Value |
|---|---:|
| Vocabulary Size | 65 |
| Embedding Dimension | 64 |
| Block Size | 64 |
| Attention Heads | 4 |
| Transformer Blocks | 4 |
| Dropout | 0.1 |
| Total Parameters | 2,117,777 |

## Training Results

- Training completed successfully.
- Validation Loss: 2.388
- Generated Shakespeare-style text using the prompt `ROMEO:`.

## Project Files

- `Mini_GPT_From_Scratch.ipynb` — Complete source code and training notebook.
- `improved_minigpt.pth` — Trained model checkpoint.
- `README.md` — Project documentation.

## Future Improvements

- Improve text generation quality.
- Train with longer context sequences.
- Build an interactive text-generation interface.
- Experiment with model hyperparameters.

## Author
**Name:** Arvind Bhagat

**GitHub:** [@arvindbhagat21](https://github.com/arvindbhagat21)
**Arvind Bhagat**

GitHub: [arvindbhagat21](https://github.com/arvindbhagat21)
