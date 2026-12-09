
**Name** Umar Wataelee
**ID Student** 671431012
**Course:** Artificial Intelligence Fundamentals
**INSTRUCTOR** AjarnKHOLED LANGSARI   
**Module:** Introduction to Artificial Intelligence  
**Learning Approach:** Self-Learning and Hands-on Practice  
**Engineering Lifecycle:** Input → Process → Output (IPO)


## 1. Introduction

Artificial Intelligence (AI) is a technology that allows computers to perform tasks that normally require human intelligence, such as learning, problem-solving, recognizing images, and making decisions.

Today, AI is used in many areas, including healthcare, education, transportation, and business.

The goal of this week is to understand the basics of AI, explore its applications, and build a simple Machine Learning model.

## 2. Learning Objectives

By the end of this week, students should be able to:

1. Understand the meaning of Artificial Intelligence.
2. Explain the difference between AI, Machine Learning, and Deep Learning.
3. Identify common AI applications.
4. Understand the Input → Process → Output (IPO) lifecycle.
5. Build and test a basic Machine Learning model using Python.

## 3. Basic Concepts

**Artificial Intelligence (AI):** A field of computer science that focuses on creating systems that can perform tasks requiring human intelligence.

**Machine Learning (ML):** A part of AI that allows computers to learn from data and make predictions.

**Deep Learning (DL):** A part of Machine Learning that uses neural networks to learn complex patterns.

### Common AI Applications

- Healthcare: Helping doctors analyze medical information.
- Education: Personalized learning systems.
- Transportation: Self-driving technologies.
- Business: Customer service chatbots.
- Entertainment: Movie and music recommendations.

## 4. IPO Engineering Lifecycle

The IPO model explains how a system works through three main stages:

**Input:**
Data entered into the system, such as text, images, or numerical information.

**Process:**
The system analyzes the input data and performs operations using algorithms or a trained Machine Learning model.

**Output:**
The final result produced by the system, such as a prediction, classification, or recommendation.

**Example: Email Spam Detection**

- Input: An email message.
- Process: A Machine Learning model analyzes the message.
- Output: Spam or Not Spam.

## 5. Hands-on Practical Project

### Project Title: Iris Flower Classification Using Machine Learning

**Project Description:**

In this project, we will build a simple Machine Learning model that can identify the type of an Iris flower based on its measurements.

We will use the Iris dataset and the K-Nearest Neighbors (KNN) algorithm to train the model.

**Tools Required:**

- Python 3
- Visual Studio Code
- Scikit-learn

### 5.1 Input

The model receives four measurements:

- Sepal length
- Sepal width
- Petal length
- Petal width

### 5.2 Process

1. Load the Iris dataset.
2. Divide the data into training and testing sets.
3. Train a KNN Machine Learning model.
4. Test the model using new data.
5. Calculate the model's accuracy.

### 5.3 Output

The model predicts the flower category:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

It also displays the model's accuracy.

### 5.4 Python Code

First, install Scikit-learn:

```bash
pip install scikit-learn
```

Create a Python file named `iris_ai.py` and add this code:

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# INPUT: Load the dataset
iris = load_iris()
X = iris.data
y = iris.target

# PROCESS: Split the dataset
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the Machine Learning model
model = KNeighborsClassifier(n_neighbors=3)
model.fit(X_train, y_train)

# Test the model
predictions = model.predict(X_test)
accuracy = accuracy_score(y_test, predictions)

# OUTPUT: Make a new prediction
new_flower = [[5.1, 3.5, 1.4, 0.2]]
result = model.predict(new_flower)

print("Predicted Flower:", iris.target_names[result[0]])
print("Model Accuracy:", accuracy * 100, "%")
```

## 6. Weekly Problem Set (PSET 1)

**Problem 1:** Explain Artificial Intelligence in your own words and give three examples from everyday life.

**Problem 2:** What is the difference between AI, Machine Learning, and Deep Learning?

**Problem 3:** Choose three industries and explain how AI is used in each one.

**Problem 4:** Choose an AI application and explain its Input, Process, and Output.

**Problem 5:** Run the Iris Flower Classification program. Change the flower measurements and observe how the predictions change.

**Problem 6:** Explain two advantages and two challenges of using Artificial Intelligence.

## 7. Expected Outputs

At the end of this week, students should have:

1. Basic knowledge of Artificial Intelligence.
2. An understanding of the IPO lifecycle.
3. Answers to the weekly problem set.
4. A working Machine Learning classification model.
5. A basic understanding of how models learn from data and make predictions.

## 8. Performance Evaluation

- Understanding AI Fundamentals: 20%
- IPO Lifecycle: 20%
- Problem Set Answers: 25%
- Practical Machine Learning Project: 25%
- Documentation: 10%

**Total: 100%**

## 9. Conclusion

This week introduced the basic concepts of Artificial Intelligence and its applications in everyday life.

Through the Iris Flower Classification project, we learned how to prepare data, train a Machine Learning model, and use it to make predictions.

This practical activity provides a good starting point for learning more advanced AI and Machine Learning techniques in the coming weeks.

## 10. References

1. Russell, S. J., & Norvig, P. (2021). Artificial Intelligence: A Modern Approach. Pearson.
2. IBM – Artificial Intelligence: https://www.ibm.com/think/topics/artificial-intelligence
3. Scikit-learn Documentation: https://scikit-learn.org/stable/