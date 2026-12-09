# Problem Set 3: Setting Up KNIME & Anaconda

**Student:** Ali Omar  
**Course:** Artificial Intelligence Fundamentals  
**Date:** 9 December 2026

## Part 1: Anaconda setup

Open Anaconda Prompt and check the installation:

```bash
conda --version
```

Create and activate a separate environment:

```bash
conda create -n aiml_env python=3.11 -y
conda activate aiml_env
conda install numpy pandas scikit-learn matplotlib jupyterlab -y
```

Run `check_libraries.py` in the environment to confirm that the libraries can be imported.

Export the environment:

```bash
conda env export --from-history > environment.yml
```

## Part 2: KNIME setup

1. Install KNIME Analytics Platform.
2. Create a workspace folder named `KNIME_AIML_Workspace`.
3. Open **Install Extensions**.
4. Install **KNIME Python Integration** and the relevant **Statistics / Machine Learning** nodes.
5. Restart KNIME.

## Part 3: Connect Anaconda to KNIME

1. Open KNIME Preferences.
2. Find **KNIME → Conda**.
3. Select the Anaconda installation folder.
4. Select the `aiml_env` environment and verify that KNIME recognizes it.
5. Create a workflow named `PS3_Setup_Check`.
6. Connect **Table Creator → Python Script → Table View**.
7. Use the Python code below in the Python Script node.

```python
import knime.scripting.io as knio

df = knio.input_tables[0].to_pandas()
df["Average"] = df.mean(axis=1)
knio.output_tables[0] = knio.Table.from_pandas(df)
```

For the test table, create two numeric columns, for example `Number1` and `Number2`. The Average column should show the average of the two values in each row.

## Part 4: Short questions and answers

### 1. Why should we keep Python environments separate?
Different projects may need different library versions. Separate environments prevent version conflicts and keep each project organized. The `environment.yml` file also helps another person recreate the same setup.

### 2. What is the difference between KNIME and Python?
KNIME uses visual drag-and-drop nodes to build a workflow. Python uses written code and gives more flexibility. KNIME is useful for visual data workflows, while Python is useful for custom programming and AI models.

### 3. How can we fix a missing `sklearn` error?
First activate the correct environment and install scikit-learn:

```bash
conda activate aiml_env
conda install scikit-learn -y
```

Then check that KNIME is configured to use the same `aiml_env` environment, not another Python installation.

## Evidence still required before submission

- [ ] Screenshot 1: Anaconda Prompt showing `conda --version`.
- [ ] Screenshot 2: Successful library version/import test.
- [ ] Screenshot 3: KNIME workspace.
- [ ] Screenshot 4: Installed KNIME extensions.
- [ ] Screenshot 5: KNIME Conda settings showing `aiml_env`.
- [ ] Screenshot 6: Completed workflow and output table.
- [ ] Save the actual KNIME workflow as `PS3_Setup_Check.knwf`.

**Important:** Do not mark these evidence items as complete until you have performed the steps and captured your own screenshots.
