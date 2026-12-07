# 🤖 Transformer-Based Next-Token Prediction Using Self-Attention

### Deep Learning Mini Project

A Transformer-based next-token prediction project that uses the Self-Attention mechanism to understand relationships between words and predict the next token in a given sentence.

---

## 📌 Project Overview

This project focuses on developing a basic Transformer-based model for next-token prediction using Natural Language Processing (NLP) techniques.

The model learns from a text dataset and predicts the next token based on previously provided words. It uses Query, Key, and Value mechanisms in the Self-Attention layer to understand relationships between words.

The project is implemented using Python and PyTorch. Model performance is monitored using training loss, which is visualized through a graph.

## 🎯 Objectives

- Develop a Transformer-based next-token prediction model.
- Understand the basic Transformer architecture.
- Implement Query, Key, and Value mechanisms.
- Apply the Self-Attention mechanism.
- Train the model using a text dataset.
- Predict the next token in a given sentence.
- Visualize model training using a loss graph.

## ✨ Key Features

- **Text Processing:** Converts text sentences into numerical representations.
- **Tokenization:** Assigns unique numbers to words.
- **Word Embedding:** Converts tokens into vector representations.
- **Positional Embedding:** Adds information about word positions.
- **Self-Attention:** Identifies relationships between different words using Query, Key, and Value.
- **Feed-Forward Network:** Processes attention outputs to learn additional patterns.
- **Model Training:** Trains the Transformer model for 400 epochs.
- **Next-Token Prediction:** Predicts the next token based on the input sentence.
- **Training Visualization:** Displays the training loss using a line graph.
- **Model Saving:** Saves the trained model for future use.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| Torch.nn | Neural network development |
| NumPy | Numerical operations through PyTorch |
| Matplotlib | Training loss visualization |
| Jupyter Notebook | Development and execution environment |
| Google Colab | Cloud-based execution environment |

## 🧠 Transformer Architecture

The Transformer model contains the following components:

1. **Input Layer:** Accepts input text as a sequence of tokens.
2. **Tokenization:** Converts words into numerical IDs.
3. **Embedding Layer:** Converts token IDs into 32-dimensional vectors.
4. **Positional Embedding:** Adds positional information to the word embeddings.
5. **Query (Q):** Represents the information each token is searching for.
6. **Key (K):** Represents the information each token provides for matching.
7. **Value (V):** Contains the information passed through attention.
8. **Self-Attention Layer:** Calculates attention scores and identifies relationships between tokens.
9. **Causal Masking:** Prevents the model from accessing future tokens during prediction.
10. **Layer Normalization:** Helps stabilize model training.
11. **Feed-Forward Network:** Processes the attention output using linear layers and ReLU activation.
12. **Output Layer:** Generates scores for predicting the next token.

**Optimizer:** Adam  
**Loss Function:** Cross-Entropy Loss  
**Embedding Size:** 32  
**Block Size:** 4  
**Training Epochs:** 400  
**Learning Rate:** 0.003

## 📊 Model Training and Evaluation

The model is trained using a text dataset containing sentences related to Artificial Intelligence, Machine Learning, Deep Learning, and Natural Language Processing.

During training:

- Input sequences are provided to the Transformer model.
- The model predicts the next token at each position.
- Cross-Entropy Loss measures the prediction error.
- Backpropagation updates the model parameters.
- The Adam optimizer improves model learning.

Training performance is monitored using the loss value after every 50 epochs.

A line graph is generated using Matplotlib to visualize the training loss across all epochs.

## 🚀 How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Create a new Python notebook.
3. Install the required libraries if necessary.
4. Copy the project code into the notebook.
5. Run all notebook cells in order.
6. Allow the Transformer model to train for 400 epochs.
7. Test the model using different input sentences.
8. View the predicted next tokens and training loss graph.
9. Save the trained model.

### Required Libraries

```python
torch
matplotlib
```

Install the libraries using:

```bash
pip install torch matplotlib
```

## 📁 Project Structure

```text
Transformer-Next-Token-Prediction/
│
├── Transformer.ipynb
├── README.md
└── transformer_model.pth
```

- **Transformer.ipynb:** Contains the complete implementation and training code.
- **README.md:** Provides project information and documentation.
- **transformer_model.pth:** Stores the trained model parameters.

## 📈 Expected Results

After training, the notebook displays:

- Training progress for every 50 epochs.
- Training loss values.
- Predicted next tokens for input sentences.
- Transformer training loss graph.
- Saved trained model file.

### Example Predictions

**Input:**
```text
artificial intelligence is
```

**Predicted Next Token:**
```text
transforming
```

**Input:**
```text
machine learning helps
```

**Predicted Next Token:**
```text
computers
```

*Note: These are example predictions based on the training dataset. Actual predictions may vary depending on model training.*

## 🎓 Learning Outcomes

Through this project, we learn how to:

- Understand the basic Transformer architecture.
- Implement Self-Attention using PyTorch.
- Understand Query, Key, and Value mechanisms.
- Perform text tokenization and embedding.
- Train a neural network for next-token prediction.
- Apply causal masking to prevent future-token information leakage.
- Visualize training performance using a loss graph.
- Save trained model parameters.

## 🔮 Future Enhancements

- Train the model using a larger text dataset.
- Improve next-token prediction performance.
- Implement Multi-Head Self-Attention.
- Add multiple Transformer layers.
- Support longer input sequences.
- Develop a simple web interface for text prediction.
- Explore larger Transformer-based language models.

## 👩‍💻 Project Information

**Project Title:** Development of a Transformer-Based Next-Token Prediction Model Using Basic Self-Attention

**Project Type:** Deep Learning Mini Project

**Domain:** Artificial Intelligence, Deep Learning, and Natural Language Processing

**Framework:** PyTorch

**Environment:** Google Colab / Jupyter Notebook

---

⭐ *This project demonstrates the practical implementation of Transformer-based language modeling and next-token prediction using the Self-Attention mechanism.*
