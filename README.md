# LoMar – A Local Defense Against Poisoning Attacks on Federated Learning

## Project Overview

LoMar is a Python-based machine learning project that demonstrates a defense approach against data poisoning attacks in Federated Learning.

Federated Learning allows multiple clients to train machine learning models locally and share model updates with a centralized server without sharing their original datasets.

However, malicious clients may manipulate their training data and send poisoned models to the server. This project demonstrates a server-side approach to identifying suspicious model updates using Kernel Density Estimation (KDE).

## Objectives

- Understand Federated Learning and data poisoning attacks.
- Train a CNN model using the MNIST handwritten digit dataset.
- Simulate a poisoning attack by modifying selected training labels.
- Analyze submitted models on a centralized server.
- Demonstrate KDE-based model analysis.
- Compress model files using Python's zlib library.
- Compare model accuracy and compressed model sizes.

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy and Pandas
- Scikit-learn
- Tkinter
- Matplotlib
- Socket Programming
- Kernel Density Estimation
- zlib Compression

## Project Architecture

The project consists of two main modules:

### 1. Client Module (Main.py)

- Loads the MNIST dataset.
- Preprocesses and normalizes the data.
- Trains a Convolutional Neural Network.
- Generates a genuine model.
- Simulates a poisoning attack by changing selected labels from 1 to 0.
- Compresses model files before transmission.
- Sends models to the centralized server.
- Displays accuracy and model-size comparison graphs.

### 2. Server Module (Server.py)

- Starts a centralized TCP server.
- Receives compressed model files.
- Decompresses the submitted models.
- Evaluates model accuracy.
- Extracts CNN features.
- Applies Kernel Density Estimation for model analysis.
- Demonstrates acceptance or rejection of model updates.

## Dataset

The project uses the MNIST handwritten digit dataset.

- 60,000 records
- 784 pixel features per image
- 28 × 28 grayscale images
- 10 digit classes (0–9)

The CSV dataset is not included in this repository because of its size. Place the dataset at `Dataset/mnist.csv` before running the application.

## How to Run

1. Clone the repository.
2. Set up a compatible Python environment and install the project dependencies.
3. Place the MNIST CSV file inside the Dataset folder.
4. Start the server using:

   `python Server.py`

5. Open another terminal and start the client:

   `python Main.py`

6. Follow the buttons in the client application to preprocess the dataset, train genuine and poisoned models, and view the comparison graphs.

## Project Results

The application demonstrates:

- Genuine and poisoned model submission.
- Server-side model evaluation.
- KDE-based model analysis.
- Model compression using zlib.
- Accuracy comparison between genuine and poisoned models.
- Model-size comparison before and after compression.

Note: Actual results depend on the dataset, environment, training configuration, and implementation.

## Future Improvements

- Implement a more robust and reproducible KDE-based detection threshold.
- Support multiple independent clients.
- Improve model aggregation and global model management.
- Add secure communication between clients and server.
- Improve model compression and communication efficiency.
- Update the implementation to modern TensorFlow and Keras versions.

## Learning Outcomes

This project provides practical exposure to deep learning, CNNs, Federated Learning concepts, data poisoning, statistical anomaly detection, client-server communication, and model compression.

## License

Add an appropriate license after confirming the source code's ownership and permission to redistribute it.
