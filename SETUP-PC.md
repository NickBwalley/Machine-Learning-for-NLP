# Setting Up the Conda Environment for Machine Learning for NLP

This guide provides step-by-step instructions for setting up a Conda environment called `ml-for-nlp` using two methods:

- **Method 1:** Creating the environment using the `-n` option (recommended for general use).
- **Method 2:** Creating the environment inside your project folder using the `-p` option (recommended for project-specific environments).

---

## Method 1: Creating the Environment Using `-n` (Recommended)

### Step 1: Open Anaconda Prompt (or Terminal)

### Step 2: Create the Environment

```bash
conda create -n ml-for-nlp python=3.11
```

### Step 3: Activate the Environment

```bash
conda activate ml-for-nlp
```

### Step 4: Install Jupyter Notebook and Jupyter Lab

```bash
conda install -c conda-forge notebook jupyterlab
```

### Step 5: Install Common NLP Libraries (Optional)

```bash
pip install numpy pandas scikit-learn matplotlib seaborn nltk spacy
```

### Step 6: Register the Environment as a Jupyter Kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name=ml-for-nlp --display-name "Python (ml-for-nlp)"
```

---

## Method 2: Creating the Environment Using `-p` (For Custom Folder Location)

### Step 1: Open Anaconda Prompt (or Terminal)

### Step 2: Create the Environment in the Project Folder

```bash
conda create -p D:/Machine-Learning-for-NLP/venv python=3.11
```

### Step 3: Activate the Environment

```bash
conda activate D:/Machine-Learning-for-NLP/venv
```

### Step 4: Install Jupyter Notebook and Jupyter Lab

```bash
conda install -c conda-forge notebook jupyterlab
```

### Step 5: Install Common NLP Libraries (Optional)

```bash
pip install numpy pandas scikit-learn matplotlib seaborn nltk spacy
```

### Step 6: Register the Environment as a Jupyter Kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name=ml-for-nlp --display-name "Python (ml-for-nlp)"
```

---

## Running Jupyter Notebook or Jupyter Lab

To launch Jupyter Notebook:

```bash
jupyter notebook
```

To launch Jupyter Lab:

```bash
jupyter lab
```

---

✅ Following these steps will ensure your Conda environment is correctly set up for working on NLP projects. 🚀
