Build a Large Language Model (From Scratch), by Sebastian Raschka, PhD, Assistant Professor of Statistics at UW-Madison focusing on machine learning and deep learning research.


# 1. Understanding Large Language Models

## 1.1 What is an LLM?
## 1.2 Applications of LLMs
## 1.3 Stages of Building and Using LLMs
## 1.4 Introducing the Transformer Architecture
## 1.5 Utilizing Large Datasets
## 1.6 A Closer Look at the GPT Architecture
## 1.7 Building a Large Language Model

# 2. Working with Text Data

## 2.1 Understanding Word Embeddings
## 2.2 Tokenizing Text
## 2.3 Converting Tokens into Token IDs
## 2.4 Adding Special Context Tokens
## 2.5 Byte Pair Encoding
## 2.6 Data Sampling with a Sliding Window
## 2.7 Creating Token Embeddings
## 2.8 Encoding Word Positions

# 3. Coding Attention Mechanisms

## 3.1 The Problem with Modeling Long Sequences
## 3.2 Capturing Data Dependencies with Attention Mechanisms
## 3.3 Attending to Different Parts of the Input with Self-Attention
## 3.4 Implementing Self-Attention with Trainable Weights
## 3.5 Hiding Future Words with Causal Attention
## 3.6 Extending Single-Head Attention to Multi-Head Attention

# 4. Implementing a GPT Model from Scratch to Generate Text

## 4.1 Coding an LLM Architecture
## 4.2 Normalizing Activations with Layer Normalization
## 4.3 Implementing a Feed Forward Network with GELU Activations
## 4.4 Adding Shortcut Connections
## 4.5 Connecting Attention and Linear Layers in a Transformer Block
## 4.6 Coding the GPT Model
## 4.7 Generating Text

---

# 5. Pretraining on Unlabeled Data

## 5.1 Evaluating Generative Text Models
## 5.2 Training an LLM
## 5.3 Decoding Strategies to Control Randomness
## 5.4 Loading and Saving Model Weights in PyTorch
## 5.5 Loading Pretrained Weights from OpenAI

---

# 6. Fine-Tuning for Classification

## 6.1 Different Categories of Fine-Tuning
## 6.2 Preparing the Dataset
## 6.3 Creating Data Loaders
## 6.4 Initializing a Model with Pretrained Weights
## 6.5 Adding a Classification Head
## 6.6 Calculating the Classification Loss and Accuracy
## 6.7 Fine-Tuning the Model on Supervised Data
## 6.8 Using the LLM as a Spam Classifier

# 7. Fine-Tuning to Follow Instructions

## 7.1 Introduction to Instruction Fine-Tuning
## 7.2 Preparing a Dataset for Supervised Instruction Fine-Tuning
## 7.3 Organizing Data into Training Batches
## 7.4 Creating Data Loaders for an Instruction Dataset
## 7.5 Loading a Pretrained LLM
## 7.6 Fine-Tuning the LLM on Instruction Data
## 7.7 Extracting and Saving Responses
## 7.8 Evaluating the Fine-Tuned LLM
## 7.9 Conclusions
