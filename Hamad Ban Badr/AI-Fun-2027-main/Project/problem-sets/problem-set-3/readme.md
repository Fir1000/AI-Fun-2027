# Problem Set 3: Environment Setup (KNIME & Anaconda)

**Student Name:** Hamad Ban Badr  
**Course:** Artificial Intelligence Fundamentals  
**University:** Fatoni University  

## Overview
This repository contains the deliverables for **Problem Set 3**, covering the installation and configuration of a reproducible Machine Learning workspace using **Anaconda** (Python 3.11) and **KNIME Analytics Platform**, along with their integration.

## Repository Contents
- **`PS3_Hamad_Ban_Badr.pdf`**: Complete report containing setup verification screenshots and written answers for Part 4.
- **`environment.yml`**: Conda environment specification exported from `aiml_env` (includes NumPy, pandas, scikit-learn, Matplotlib, and JupyterLab).
- **`PS3_Setup_Check.knwf`**: Exported KNIME verification workflow connecting a `Table Creator`, `Python Script` (using `aiml_env`), and `Table View` node.

## Reproducing the Conda Environment
To recreate the exact Python environment used in this assignment, run:
```bash
conda env create -f environment.yml
conda activate aiml_env
