# Problem Set 3
## Environment Setup – Installing & Configuring KNIME and the Anaconda Ecosystem

### Student Information

- **Name:** Saleh Ibrahim
- **Student ID:** 681431042
- **Course:** Artificial Intelligence Fundamentals
- **Instructor:** Ajarn KHOLED LANGSARI
- **Assignment:** Problem Set 3
- **Topic:** Environment Setup
- **Engineering Lifecycle:** Input → Process → Output (IPO)

---

# 1. Introduction

Artificial Intelligence and Machine Learning require different tools and environments to develop and test models.

In this assignment, we will set up two important platforms: Anaconda and KNIME Analytics Platform.

Anaconda provides a Python environment for programming and data analysis, while KNIME provides a visual platform for building data workflows.

The main goal is to install both platforms, configure them, connect them together, and test a simple workflow.

# 2. Part 1 – Installing & Configuring Anaconda

## 2.1 Installation and Verification

First, install Anaconda Distribution on the computer.

After installation, open Anaconda Prompt and check the Conda version using:

```bash
conda --version
```

**Expected Output:**

```text
conda 25.x.x
```

The version depends on the installed Anaconda release.

**Screenshot:** Add a screenshot showing the Conda version.

## 2.2 Create a Dedicated Environment

Create a new environment named `aiml_env` with Python 3.11.

```bash
conda create -n aiml_env python=3.11 -y
```

Activate the environment:

```bash
conda activate aiml_env
```

This environment will be used for Artificial Intelligence and Machine Learning projects.

## 2.3 Install Core Machine Learning Packages

Install the required libraries:

```bash
conda install numpy pandas scikit-learn matplotlib jupyterlab -y
```

These libraries have different purposes:

| Library | Purpose |
|---|---|
| NumPy | Numerical calculations |
| Pandas | Data analysis and manipulation |
| Scikit-learn | Machine Learning |
| Matplotlib | Data visualization |
| JupyterLab | Writing and running Python code |

## 2.4 Test the Installed Libraries

Launch JupyterLab:

```bash
jupyter lab
```

Create a new Python Notebook and run:

```python
import numpy as np
import pandas as pd
import sklearn
import matplotlib

print("NumPy:", np.__version__)
print("Pandas:", pd.__version__)
print("Scikit-learn:", sklearn.__version__)
print("Matplotlib:", matplotlib.__version__)

print("All libraries imported successfully!")
```

**Expected Output:**

The notebook should display the installed versions of the four libraries and the following message:

```text
All libraries imported successfully!
```

**Screenshot:** Add a screenshot of the executed JupyterLab cell.

## 2.5 Export Environment Configuration

Export the environment configuration:

```bash
conda env export --from-history > environment.yml
```

This command creates an `environment.yml` file containing the environment configuration.

The file helps reproduce the same environment on another computer.

**Deliverable:** `environment.yml`

---

# 3. Part 2 – Installing & Configuring KNIME Analytics Platform

## 3.1 Install KNIME

Download KNIME Analytics Platform from its official website:

https://www.knime.com/downloads

Install the software and open it.

Create a dedicated workspace folder named:

```text
KNIME_AIML_Workspace
```

This workspace will store the Machine Learning workflows.

**Screenshot:** Add a screenshot showing the KNIME home screen and workspace.

## 3.2 Install Essential Extensions

Open KNIME and navigate to:

Menu → Install Extensions

Install the following extensions:

1. KNIME Python Integration.
2. KNIME Statistics Nodes.
3. KNIME Machine Learning or Data Mining extensions if required.

Restart KNIME after installation.

**Screenshot:** Add a screenshot of the Installed Software dialog showing the installed extensions.

---

# 4. Part 3 – Integrating Anaconda with KNIME

## 4.1 Configure Conda in KNIME

Open KNIME Preferences.

Navigate to:

```text
Preferences → KNIME → Conda
```

Set the path to the Anaconda installation directory.

Configure KNIME to recognize the Conda environment:

```text
aiml_env
```

Check that the configuration is successful.

**Screenshot:** Add a screenshot showing the Conda configuration and successful status.

## 4.2 Build a Verification Workflow

Create a new KNIME workflow named:

```text
PS3_Setup_Check
```

The workflow will contain three connected nodes:

1. Table Creator
2. Python Script
3. Table View

### Step 1: Table Creator (Input)

Enter the following sample dataset:

| Study Hours | Previous Score |
|---:|---:|
| 2 | 50 |
| 3 | 60 |
| 4 | 65 |
| 5 | 75 |
| 6 | 85 |
| 7 | 90 |

The Table Creator node provides the input data.

### Step 2: Python Script (Process)

Connect the Table Creator node to the Python Script node.

Select the configured Python environment and enter:

```python
import pandas as pd

df = input_table.copy()

df["Average"] = (
    df["Study Hours"] + df["Previous Score"]
) / 2

output_table = df
```

The Python script calculates the average of the two numeric columns and creates a new column called Average.

### Step 3: Table View (Output)

Connect the Python Script node to the Table View node.

The expected output is:

| Study Hours | Previous Score | Average |
|---:|---:|---:|
| 2 | 50 | 26 |
| 3 | 60 | 31.5 |
| 4 | 65 | 34.5 |
| 5 | 75 | 40 |
| 6 | 85 | 45.5 |
| 7 | 90 | 48.5 |

The Table View node displays the final processed data.

### IPO Lifecycle Summary

| Stage | Description |
|---|---|
| Input | Student study hours and previous scores |
| Process | Python calculates the average |
| Output | A new table containing the calculated average |

**Screenshots Required:**

- Complete KNIME workflow.
- All successfully executed nodes.
- Final output table.

**Deliverable:** `PS3_Setup_Check.knwf`

---

# 5. Part 4 – Conceptual Understanding & Troubleshooting

## Question 1: Environment Isolation

Why is it poor practice to install all Machine Learning packages directly into Anaconda's base environment? What problem does environment.yml solve?

**Answer:**

Installing all Machine Learning packages in the base environment is not a good practice because different projects may need different package versions. This can cause conflicts between libraries and make programs stop working. A separate environment keeps each project organized and independent. The environment.yml file helps other people install the same packages and reproduce the project environment.

## Question 2: Low-Code vs. Code-Based Tools

Compare KNIME and Python/JupyterLab. Describe one scenario where KNIME is better and one scenario where Python is preferable.

**Answer:**

KNIME is a visual tool that allows users to build workflows by connecting different nodes. Python and JupyterLab allow users to write code and have more control over data processing and Machine Learning models. KNIME is better for beginners and projects that need visual workflows. Python is preferable when building complex models or writing customized programs.

## Question 3: Troubleshooting Scenario

Suppose you run a Python Script node in KNIME and receive a ModuleNotFoundError for sklearn, even though scikit-learn works in your terminal. Explain the most likely cause and the steps to fix it.

**Answer:**

The most likely cause is that KNIME is using a different Python environment that does not have scikit-learn installed. Even if the package works in the terminal, KNIME may be connected to another environment.

To fix this problem:

1. Open Anaconda Prompt.
2. Activate the correct environment:

```bash
conda activate aiml_env
```

3. Install scikit-learn:

```bash
conda install scikit-learn
```

4. Open KNIME Preferences.
5. Navigate to KNIME → Python.
6. Select or configure the `aiml_env` environment.
7. Apply the changes and restart KNIME.
8. Run the Python Script node again.

---

# 6. Conclusion

In this assignment, we learned how to set up a Machine Learning development environment using Anaconda and KNIME Analytics Platform.

We created a separate Conda environment, installed important Python libraries, and tested them using JupyterLab.

We also learned how to configure KNIME and connect it with the Anaconda environment.

Finally, we created a simple workflow using Table Creator, Python Script, and Table View to understand the Input, Process, and Output lifecycle.

This setup provides a good starting point for future Artificial Intelligence and Machine Learning projects.

---

# 7. References

1. Anaconda Documentation: https://docs.anaconda.com/
2. KNIME Documentation: https://docs.knime.com/
3. Python Documentation: https://docs.python.org/3/
4. Pandas Documentation: https://pandas.pydata.org/docs/
5. Scikit-learn Documentation: https://scikit-learn.org/stable/
6. NumPy Documentation: https://numpy.org/doc/
7. Matplotlib Documentation: https://matplotlib.org/stable/

---

# 8. Submission Checklist

| Deliverable | File Name |
|---|---|
| PDF Report | PS3_Saleh_Ibrahim.pdf |
| Conda Environment | environment.yml |
| KNIME Workflow | PS3_Setup_Check.knwf |
| Screenshots | Installation, configuration, and workflow results |

**Note:** Screenshots and configuration files must be added after completing the practical tasks on the computer.
