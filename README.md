# Next Word Prediction using LSTM

A Deep Learning based Next Word Prediction system built using **TensorFlow/Keras** and **LSTM (Long Short-Term Memory)** networks. The model learns language patterns from Shakespeare's _Hamlet_ and predicts the most likely next word for a given input sentence.

The project also includes a simple and interactive **Streamlit web application** where users can enter a sequence of words and instantly receive the predicted next word.

---

## Project Overview

Predicting the next word is one of the fundamental tasks in Natural Language Processing (NLP). It is widely used in applications such as:

- Text Auto-Completion
- Smart Keyboards
- Search Suggestions
- Chatbots
- AI Writing Assistants
- Email and Message Prediction

This project demonstrates how an LSTM network can learn contextual information from text and generate the most probable next word.

---

## Dataset

The model is trained on:

**Shakespeare's Hamlet**

Dataset Source:

- NLTK Gutenberg Corpus

The text is converted into training sequences, tokenized, padded, and then used to train the LSTM model.

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- NLTK
- Pickle
- Streamlit

---

## Project Structure

```
Next-Word-Prediction/
│
├── app.py                 # Streamlit application
├── lstm_model.keras       # Trained LSTM model
├── tokenizer.pickle       # Saved tokenizer
├── hamlet.txt             # Dataset
├── notebook.ipynb         # Model training notebook
├── requirements.txt
├── README.md
```

---

## Model Workflow

1. Load the Hamlet dataset.
2. Convert text to lowercase.
3. Tokenize the text.
4. Generate input sequences.
5. Pad all sequences to equal length.
6. Train an LSTM model.
7. Save the trained model and tokenizer.
8. Load them in Streamlit.
9. Predict the next word from user input.

---

## How It Works

Example:

**Input**

```
To be or not to
```

**Prediction**

```
be
```

The application converts the input sentence into numerical tokens, pads the sequence, feeds it into the trained LSTM model, and returns the word with the highest predicted probability.

---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/Next-Word-Prediction.git
```

Move into the project directory

```bash
cd Next-Word-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app.py
```

---

## Features

- Deep Learning based next-word prediction
- LSTM architecture for sequence learning
- Interactive Streamlit interface
- Trained on Shakespeare's Hamlet dataset
- Simple and easy-to-use application

---

## Future Improvements

- Train on larger datasets for improved accuracy.
- Predict multiple next words instead of only one.
- Add Beam Search for better sequence generation.
- Deploy the application online using Streamlit Cloud.
- Support custom datasets uploaded by users.

---

## Learning Outcomes

Through this project, I learned:

- Text preprocessing for NLP
- Tokenization and sequence generation
- Padding sequences
- LSTM architecture
- Training sequential deep learning models
- Saving and loading trained models
- Building NLP applications using Streamlit

---

## Author

**Vedanshi Shrivastava**

GitHub: https://github.com/Vedanshi25686

LinkedIn: https://www.linkedin.com/in/vedanshishrivastava/
