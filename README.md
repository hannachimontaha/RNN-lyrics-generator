Lyrics Generator using LSTM

Character-Level Text Generation with Recurrent Neural Networks

Overview

This project implements a character-level text generation model using a Long Short-Term Memory (LSTM) neural network to generate song lyrics.
The objective is to explore the creative capabilities of Recurrent Neural Networks (RNNs) by learning character-level language patterns from a corpus of song lyrics and generating new, stylistically similar text.

The project covers the complete NLP deep learning pipeline: data exploration, text preprocessing, sequence modeling, training, evaluation, and inference.

Objectives

Build a character-level language model for text generation

Understand sequential dependencies in textual data

Apply LSTM networks for generative NLP tasks

Analyze model learning behavior and generated outputs

Demonstrate applied deep learning skills for NLP

Dataset

Custom dataset of 745 song lyrics

Columns include:

Artist

Song title

Lyrics text

Lyrics vary significantly in length, vocabulary, and style

Exploratory analysis shows:

Average song length of ~1400 characters

Strong stylistic repetition typical of musical lyrics

High frequency of emotional and thematic words (e.g., love)

Data Exploration & Feature Engineering

Analysis of:

Number of characters per song

Number of words

Number of lines

Visualization using:

Distribution plots

Word clouds for vocabulary inspection

This step provided insights into lyric structure and guided preprocessing decisions.

Text Preprocessing Pipeline

The model operates at character level, enabling fine-grained sequence learning.

Steps Performed

Corpus Construction

All lyrics concatenated into a single text corpus

Converted to lowercase for normalization

Character Cleaning

Removal of foreign characters, symbols, and noise

Retention of meaningful punctuation and formatting

Vocabulary Mapping

Creation of:

Character → Index mapping

Index → Character reverse mapping

Enables numerical encoding for neural network input

Sequence Generation

Fixed-length input sequences of 40 characters

Next-character prediction as target

Sliding window approach across the corpus

Encoding

Input normalized

Output labels one-hot encoded

Model Architecture

The model uses a Recurrent Neural Network with LSTM units:

LSTM Layer

256 hidden units

Captures long-term dependencies in text

Dense Output Layer

Softmax activation over character vocabulary

Loss Function

Categorical Cross-Entropy

Optimizer

Adamax

This architecture is well-suited for sequential text generation tasks.

Training

Batch size: 128

Epochs: 100

Training performed on full corpus sequences

Loss monitored across epochs to assess convergence

The trained model is saved for later inference and reuse.

Model Evaluation
Quantitative Evaluation

Training loss curves analyzed to confirm learning progression

No overfitting observed given generative objective

Qualitative Evaluation

Model evaluated by generating lyrics from seed text

Generated outputs show:

Consistent word formation

Reasonable punctuation patterns

Stylistic resemblance to song lyrics

Limited semantic coherence (expected for character-level models)

Text Generation

The trained model generates text by:

Accepting a seed sequence

Predicting next character probabilities

Sampling characters iteratively

Producing novel lyric-like sequences

This demonstrates how RNNs learn syntax and style, even without semantic understanding.

Technologies & Libraries

Python

Keras / TensorFlow

NumPy, Pandas

NLTK

Matplotlib, Seaborn

WordCloud
