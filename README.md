# Setting Up a `.ipynb` File on Jupyter Notebook with Anaconda

This guide provides step-by-step instructions for setting up a `.ipynb` (Jupyter Notebook) file and creating a dedicated environment to run it using Anaconda.

---

## **Step 1: Install Anaconda**

1. Download and install Anaconda from the official website: [https://www.anaconda.com/products/distribution](https://www.anaconda.com/products/distribution).
2. Follow the installation instructions for your operating system (Windows, macOS, or Linux).

---

## **Step 2: Launch Anaconda Navigator**

1. Open **Anaconda Navigator** from your applications menu or by searching for it.
2. From the Anaconda Navigator dashboard, click the **Launch** button under the Jupyter Notebook icon.

---

## **Step 3: Create a New Environment (Optional but Recommended)**

## Creating a dedicated environment ensures that your dependencies are isolated.

## 1. Open **Anaconda Prompt** (Windows) or **Terminal** (macOS/Linux).

## 2. Create a new environment using the following command:

```bash
conda create -n myenv python=3.x
```

## 3. Activate the environment:

```
conda activate myenv
```

### Install Jupyter Notebook in the environment:

```
conda install jupyter
```

## 4. Launch Jupyter Notebook

```
jupyter notebook
```

## 5. Activate your environment:

```
conda activate myenv
```

## 6. Deactivate the Environment (Optional)

```
conda deactivate
```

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
