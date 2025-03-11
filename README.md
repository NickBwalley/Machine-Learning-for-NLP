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
conda create -p venv python=3.11
```

### Step 3: Activate the Environment

```bash
conda activate venv
```

### Step 3.1: De-Activate the Environment

```bash
conda deactivate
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

# Other useful commands.

## To check which packages are installed in your current Conda environment, you can use the following command:

```
conda list
```

- This command will display a list of all the packages installed in the active Conda environment, along with their versions and build information.

## If you want to check the installed packages in a specific environment (without activating it), use:

```
conda list -n myenv
```

- Replace myenv with the name of your environment.

## Check if a specific package is installed:

#### To check if a specific package (e.g., numpy) is installed, use:

```
conda list numpy
```

## Export the list of installed packages to a file:

#### You can export the list of installed packages to a file (e.g., environment.txt) for sharing or recreating the environment:

```
conda list --export > environment.txt
```

## Check installed packages in pip (if used in the environment):

#### If you installed some packages using pip, you can check them with:

```
pip list
```
