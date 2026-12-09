# Problem 3: Resolving the Missing `sklearn` Error in KNIME

**Student Name:** Nawaf Naseer  
**Student ID:** 681431024  
**Course:** Artificial Intelligence Fundamentals  

---

## Explanation

The `ModuleNotFoundError: No module named 'sklearn'` error occurs when KNIME's Python integration points to a Python environment (such as `base` or a system installation) where `scikit-learn` is not installed, rather than the dedicated `aiml_env` workspace.

### Steps to Resolve the Issue:
1. Open **Preferences → KNIME → Conda** and verify that the Anaconda/Miniconda installation directory path is configured properly and detects `aiml_env`.
2. Add a **Conda Environment Propagation** node before the **Python Script** node in the workflow and select `aiml_env` as the active environment.
3. Configure the **Python Script** node settings/flow variables to use the propagated Conda environment so it executes with the libraries installed in `aiml_env`.
