# Iris Flower Classification Project

## 📜 About the Project

This repository contains a comprehensive machine learning project that classifies Iris flower species based on their sepal and petal measurements. 
The project's goal is to provide a clear, step-by-step example of a typical data science workflow.
It is designed for both beginners and experienced practitioners who want to see a classic classification problem solved with Python and popular libraries.

## 🛠️ Technologies Used

-   **Python**: The core programming language for the project.
-   **Jupyter Notebook**: The interactive environment used for data exploration and model development.
-   **Pandas**: Utilized for data loading, manipulation, and analysis.
-   **NumPy**: The foundation for numerical operations and array manipulation.
-   **Matplotlib & Seaborn**: Employed for creating insightful visualizations, including pair plots, to understand data relationships.
-   **Scikit-learn**: The primary library for implementing the Support Vector Machine (SVM) classification model.
-   **Pickle**: Used to serialize and save the trained model for future use.

## 📁 Repository Contents

-   `Iris_project.ipynb`: The main Jupyter Notebook that documents the entire project, from data loading to model prediction.
-   `iris.data`: The raw dataset containing the measurements of Iris flowers.

## 📈 Analysis & Results

The project begins with a detailed data exploration phase, including a pair plot visualization that clearly shows the separation of the three Iris species. After splitting the data, an **SVC (Support Vector Classifier)** model is trained. The model's performance is then evaluated, demonstrating a high degree of accuracy on the test set. Finally, the trained model is saved to a `.pickle` file, which allows for quick loading and use without needing to retrain the model.
