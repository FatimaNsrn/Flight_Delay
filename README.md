# ✈️ Flight Delay Airport Embeddings

This project explores how different airport encoding strategies can be used to model flight delay data. The dataset used is the 2015 U.S. domestic flight records (flights.csv), where each row represents a single flight.

### 📌 Project Steps

Load and inspect the flight dataset

Select relevant features: ORIGIN_AIRPORT and ARRIVAL_DELAY

Clean missing values

Compare three encoding methods:

Hashing method (custom MD5-based)

Label encoding (scikit-learn)

Learned embeddings (TensorFlow Embedding layer)

### 🧠 Why Embeddings?

Embeddings help convert categorical airport codes into dense numerical vectors that better capture similarity patterns between airports — useful for machine learning models.

### 🏗️ Model Demo

A lightweight TensorFlow model is built to:

Take airport IDs as input

Produce airport embedding vectors

Inspect and visualize learned embeddings

### 💻 Technologies Used

Python (Pandas, NumPy)

Scikit-Learn

TensorFlow / Keras
