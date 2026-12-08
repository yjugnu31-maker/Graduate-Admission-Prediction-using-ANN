# 🎓 Graduate Admission Prediction Using Artificial Neural Networks (ANN)

## 📌 Project Overview

This project focuses on predicting the probability of graduate admission using an Artificial Neural Network (ANN) built with **TensorFlow and Keras**.

The model analyzes students' academic performance, examination scores, university ratings, and research experience to estimate their chances of admission to graduate programs.

The primary objective is to apply Deep Learning techniques to a regression problem and understand how neural networks can learn patterns from academic data to generate admission probability predictions.

## 🎯 Project Objectives

- Predict graduate admission chances using Artificial Neural Networks.
- Analyze the relationship between academic performance and admission probability.
- Implement data preprocessing and feature scaling.
- Build and train a neural network using TensorFlow and Keras.
- Evaluate model performance using the R² Score.
- Visualize training and validation loss.

## 📂 Dataset Information

The project uses the Graduate Admissions dataset containing **500 student records and 9 columns**.

### Features Used

| Feature | Description |
|---|---|
| GRE Score | Graduate Record Examination score |
| TOEFL Score | English proficiency test score |
| University Rating | Rating of the university |
| SOP | Statement of Purpose strength |
| LOR | Letter of Recommendation strength |
| CGPA | Undergraduate academic performance |
| Research | Research experience (0 or 1) |

**Target Variable:** `Chance of Admit`

The Serial Number column is removed because it does not contribute to admission prediction.

## ⚙️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras

## 🔍 Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Exploration:** Examined dataset structure, dimensions, data types, and duplicate records.
3. **Data Cleaning:** Removed the unnecessary Serial Number column.
4. **Feature Selection:** Separated independent variables (X) and target variable (Y).
5. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data.
6. **Feature Scaling:** Applied MinMaxScaler to normalize input features.
7. **Model Building:** Created an ANN using the Keras Sequential API.
8. **Model Training:** Trained the model for 100 epochs with a 20% validation split.
9. **Prediction:** Generated admission probability predictions on test data.
10. **Evaluation:** Evaluated the model using the R² Score and visualized training and validation loss.

## 🧠 ANN Architecture

The neural network consists of three Dense layers:

| Layer | Neurons | Activation Function |
|---|---:|---|
| Input Layer | 7 | ReLU |
| Hidden Layer | 7 | ReLU |
| Output Layer | 1 | Linear |

### Model Configuration

- Architecture: Sequential ANN
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Epochs: 100
- Validation Split: 20%
- Output: Continuous admission probability prediction

## 📊 Model Performance

The model achieved an **R² Score of approximately 0.729 (72.85%)** on the test dataset.

The training and validation loss curves were plotted to understand the model's learning performance over 100 epochs.

## 💡 Key Learnings

- Understanding Artificial Neural Networks.
- Implementing Deep Learning models using TensorFlow and Keras.
- Data preprocessing and feature scaling.
- Understanding regression-based prediction.
- Training and evaluating neural network models.
- Visualizing model learning through loss curves.

## 🚀 Future Improvements

- Experiment with different neural network architectures.
- Perform hyperparameter tuning.
- Improve prediction accuracy.
- Evaluate using MAE, MSE, and RMSE.
- Develop an interactive web application for admission prediction.

## 👨‍💻 Author

**Jugnu Yadav**

Computer Science & Engineering (AI & ML)

Interested in Artificial Intelligence, Machine Learning, and Deep Learning.
