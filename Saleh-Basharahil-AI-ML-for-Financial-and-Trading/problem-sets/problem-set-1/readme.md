# Artificial Intelligence Fundamentals
## Problem Set 1 – Week 1

**Name:** [Saleh Ibrahim Basharahil]  
**Student ID:** [681431042]  
**Course:** Artificial Intelligence Fundamentals  
**Instructor:** Ajarn KHOLED LANGSARI  
**Module:** Introduction to Artificial Intelligence  
**Learning Approach:** Self-Learning and Hands-on Practice  
**Engineering Lifecycle:** Input → Process → Output (IPO)

---

# 1. Introduction

Artificial Intelligence (AI) is a technology that allows computers to perform tasks that normally require human intelligence.

AI can help computers understand information, recognize patterns, solve problems, and make predictions.

Today, AI is used in many fields, such as education, healthcare, transportation, and business.

The purpose of this week is to understand the basic concepts of AI and learn how Machine Learning can solve simple real-life problems.

# 2. Learning Objectives

By the end of this week, students should be able to:

1. Understand the meaning of Artificial Intelligence.
2. Explain the difference between AI, Machine Learning, and Deep Learning.
3. Identify AI applications in daily life.
4. Understand the Input, Process, and Output (IPO) lifecycle.
5. Build a simple Machine Learning model using Orange Data Mining.

# 3. Basic Concepts

**Artificial Intelligence (AI):**

AI is a field of computer science that allows machines to perform tasks that usually require human intelligence.

**Machine Learning (ML):**

Machine Learning is a part of AI that allows computers to learn from data and make predictions.

**Deep Learning (DL):**

Deep Learning is a part of Machine Learning that uses neural networks to learn complex patterns.

### Common AI Applications

- Education: Helping students learn and understand lessons.
- Healthcare: Analyzing medical information.
- Transportation: Improving navigation systems.
- Business: Answering customer questions using chatbots.
- Entertainment: Recommending movies and music.

# 4. IPO Engineering Lifecycle

IPO stands for Input, Process, and Output.

It describes how a system receives data, processes it, and produces a result.

### 4.1 Input

Input is the information entered into a computer system.

Examples:
- Student grades.
- Study hours.
- Attendance records.
- Previous exam results.

### 4.2 Process

Process means analyzing the input data using algorithms and Machine Learning models.

The system learns patterns from previous student records.

### 4.3 Output

Output is the final result produced by the system.

Examples:
- Predicted student score.
- Expected performance level.
- Student performance classification.

### Example: Student Performance Prediction

- **Input:** Study hours, attendance, and previous grades.
- **Process:** A Machine Learning model analyzes student information.
- **Output:** Predicted student performance.

# 5. Hands-on Practical Project

## Project Title: AI-Based Student Performance Prediction

### Project Description

In this project, we will create a simple Machine Learning model that predicts student academic performance.

The system uses information such as study hours, attendance, and previous exam scores.

The model analyzes the data and predicts the expected final score of a student.

We will use Orange Data Mining to build the model without writing programming code.

### Tools Required

- Computer or laptop.
- Orange Data Mining.
- Student dataset (CSV file).

## 5.1 Input

The system uses the following student information:

1. Study Hours: Number of hours spent studying.
2. Attendance: Student attendance percentage.
3. Previous Score: Student's previous exam score.
4. Final Score: The actual final score used as the target for training.

## 5.2 Process

The project follows these steps:

1. Prepare a student dataset in CSV format.
2. Open the dataset using Orange Data Mining.
3. Select the input features and target variable.
4. Choose a Machine Learning algorithm.
5. Train the model using the student data.
6. Test the model to evaluate its performance.
7. Use the trained model to predict a new student's score.

## 5.3 Output

The system produces:

- Predicted final student score.
- Model performance results.
- A comparison between actual and predicted scores.

For example:

A student studies 5 hours, has 90% attendance, and has a previous score of 75.

The model uses this information to estimate the student's final score.

*Note: The prediction is an estimate based on the training data, not a guaranteed result.*

## 5.4 Practical Implementation

### Step 1: Prepare the Dataset

Create a CSV file named:

`student_performance.csv`

Example dataset:

| Study Hours | Attendance | Previous Score | Final Score |
|---:|---:|---:|---:|
| 2 | 60 | 50 | 55 |
| 3 | 70 | 55 | 60 |
| 4 | 75 | 60 | 65 |
| 5 | 80 | 65 | 70 |
| 6 | 85 | 70 | 75 |
| 7 | 90 | 75 | 82 |
| 8 | 95 | 85 | 90 |
| 3 | 65 | 50 | 58 |
| 5 | 75 | 60 | 68 |
| 6 | 90 | 80 | 85 |

### Step 2: Open Orange Data Mining

Open Orange Data Mining and create a new workflow.

### Step 3: Import the Dataset

Use the File widget to import the CSV file.

### Step 4: Select the Data

Use the Select Columns widget.

- Input variables: Study Hours, Attendance, Previous Score.
- Target variable: Final Score.

### Step 5: Train the Model

Choose a Linear Regression or Random Forest algorithm.

Connect the dataset to the selected model.

### Step 6: Test the Model

Use the Test & Score widget to evaluate the model.

### Step 7: View the Results

Use the Predictions widget to see the predicted student scores.

The final result shows how Machine Learning can use student information to make predictions.

# 6. Weekly Problem Set (PSET 1)

**Problem 1:** What is Artificial Intelligence? Give three examples of AI in everyday life.

**Problem 2:** Explain the difference between Artificial Intelligence, Machine Learning, and Deep Learning.

**Problem 3:** Mention three industries that use AI and explain how they use it.

**Problem 4:** Choose an AI application and explain its Input, Process, and Output.

**Problem 5:** Explain how a Machine Learning model can predict student academic performance.

**Problem 6:** Write two advantages and two challenges of using Artificial Intelligence.

# 7. Expected Outputs

At the end of this week, students should have:

1. Basic knowledge of Artificial Intelligence.
2. An understanding of the IPO engineering lifecycle.
3. Knowledge of common AI applications.
4. A prepared student performance dataset.
5. A basic Machine Learning model.
6. An understanding of how AI makes predictions.

# 8. Performance Evaluation

| Assessment | Percentage |
|---|---:|
| Understanding AI Fundamentals | 20% |
| IPO Engineering Lifecycle | 20% |
| Weekly Problem Set | 25% |
| Practical Project | 25% |
| Documentation | 10% |
| **Total** | **100%** |

# 9. Conclusion

In this week, we learned the basic concepts of Artificial Intelligence and its applications in everyday life.

We also studied the IPO engineering lifecycle and how data is used to produce results.

Through the Student Performance Prediction project, we learned how Machine Learning can analyze student information and estimate academic performance.

This practical project gives us a basic understanding of how AI can help solve real-world problems.

# 10. References

1. Russell, S. J., & Norvig, P. (2021). Artificial Intelligence: A Modern Approach. Pearson.
2. IBM. Artificial Intelligence.
3. Orange Data Mining Documentation.
4. Scikit-learn Documentation.
