
# MiniGPT From Scratch

## Project Overview
MiniGPT is a small character-level language model
built from scratch using Python and PyTorch.

It learns text patterns from the Tiny Shakespeare dataset
and generates Shakespeare-style text.

## Technologies Used
- Python
- PyTorch
- Google Colab
- Tiny Shakespeare Dataset

## Model Architecture
- Character-level tokenization
- Token Embeddings
- Positional Embeddings
- Multi-Head Self-Attention
- Feed Forward Neural Network
- Transformer Blocks
- Layer Normalization
- Dropout
- Language Modeling Head

## Model Configuration
- Vocabulary Size: 65
- Embedding Dimension: 64
- Attention Heads: 4
- Transformer Blocks: 4
- Block Size: 64
- Total Parameters: 2,117,777

## Training
The model was trained for 1,000 iterations.

## Evaluation
Validation Loss: 2.388

## Model Output
The model generates text character by character
based on a user-provided starting prompt.

## Model File
improved_minigpt.pth

## Limitations
This is an educational experimental model.
It does not generate consistently correct English
or guarantee meaningful sentences.

## Learning Outcomes
- Understanding Transformer architecture
- Implementing self-attention
- Training a language model
- Evaluating model performance
- Saving and loading model checkpoints
