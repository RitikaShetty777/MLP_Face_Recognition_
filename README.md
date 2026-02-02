Face Recognition using PCA, LDA & MLP
📌 Overview

This project implements a Face Recognition System using classical Machine Learning and Artificial Neural Networks.
The system identifies individuals from facial images by combining dimensionality reduction techniques with a Multi-Layer Perceptron (MLP) classifier.

The project demonstrates a complete end-to-end machine learning pipeline, including image preprocessing, feature extraction, model training, evaluation, and visualization.

🎯 Objective

To design an efficient face recognition system using machine learning techniques.

To reduce high-dimensional image data while preserving discriminative features.

To classify faces accurately using a neural network model.

🧠 Methodology

The project follows the steps below:

Dataset Preparation

Custom face dataset organized into folders (one folder per person).

Each folder contains multiple face images of the same individual.

Image Preprocessing

Read images using OpenCV.

Convert images to grayscale.

Resize images to a fixed resolution (300 × 300).

Flatten images into vectors for machine learning input.

Dimensionality Reduction (PCA)

Applied Principal Component Analysis (PCA) to reduce dimensionality.

Extracted Eigenfaces to represent facial features efficiently.

Reduced computational complexity and noise.

Feature Enhancement (LDA)

Applied Linear Discriminant Analysis (LDA) on PCA-reduced data.

Maximized class separability using Fisherfaces.

Classification (MLP)

Trained a Multi-Layer Perceptron (MLP) neural network.

Used fully connected layers to classify facial features.

Output layer predicts the identity of the person.

Evaluation & Visualization

Evaluated model performance using accuracy.

Visualized eigenfaces and predicted results with confidence scores.

⚙️ Algorithms Used

Principal Component Analysis (PCA) – Dimensionality reduction

Linear Discriminant Analysis (LDA) – Feature extraction

Multi-Layer Perceptron (MLP) – Neural network-based classification

🛠️ Technologies Used

Programming Language: Python

Libraries: NumPy, OpenCV, scikit-learn, Matplotlib

Tools: VS Code, Git, GitHub

📂 Dataset Structure
dataset/
└── faces/
    ├── Person_1/
    │   ├── img1.jpg
    │   ├── img2.jpg
    ├── Person_2/
    │   ├── img1.jpg
    │   ├── img2.jpg
    └── Person_N/

🚀 How to Run the Project
1️⃣ Clone the Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

2️⃣ Install Required Dependencies
pip install numpy opencv-python scikit-learn matplotlib

3️⃣ Update Dataset Path

In the code, update:

dir_name = "path_to_your_dataset/faces/"

4️⃣ Run the Program
python face_recognition_mlp.py

📊 Results

Achieved ~90% recognition accuracy on the custom face dataset.

Successfully visualized:

Eigenfaces (PCA components)

Predicted vs actual faces

Classification confidence scores

📸 Output Samples

Eigenface visualizations

Face prediction gallery with:

Predicted label

True label

Prediction probability

📈 Key Learnings

Hands-on understanding of machine learning pipelines.

Practical experience with dimensionality reduction techniques.

Implementing neural networks for classification.

Working with real-world image data using computer vision techniques.
