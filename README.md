This project demonstrates how **pre-training and fine-tuning** improve performance in Natural Language Processing (NLP) tasks using **PyTorch**. The focus is on sentiment analysis, where labeled data is limited and transfer learning provides significant benefits.

The project compares:
- Training a neural network from scratch
- Fine-tuning only the last layer of a pre-trained model
- Fine-tuning the entire pre-trained model

---

## Objectives
- Understand the concept of **transfer learning** in NLP
- Implement **pre-training** and **fine-tuning** using PyTorch
- Analyze the performance benefits of reusing learned representations
- Compare different fine-tuning strategies

---

## Project Structure

The notebook includes:
- Data preprocessing
- Model definition
- Pre-training
- Fine-tuning strategies
- Training and evaluation loops

---

## Technologies Used
- Python 3
- PyTorch
- Jupyter Notebook
- NLP preprocessing tools

---

## Methodology

### 1. Data Preparation
Text data is tokenized, encoded, and loaded using PyTorch `Dataset` and `DataLoader` classes.

### 2. Model Architecture
The model consists of:
- Embedding layer
- Hidden layers
- Classification head

### 3. Pre-Training
The model is trained on a larger dataset to learn general language representations.

### 4. Fine-Tuning
Two approaches are explored:
- Fine-tuning only the final classification layer
- Fine-tuning all layers of the model

### 5. Evaluation
Model performance is evaluated and compared across different training strategies.

---

## Key Results
- Pre-trained models converge faster
- Fine-tuning improves accuracy on small datasets
- Full fine-tuning generally outperforms training only the last layer
