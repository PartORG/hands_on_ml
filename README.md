# Hands on Machine Learning

This repo contains notebooks explaining different machine learning techniques every Data Scientist should know. 

Notebook [Scaling & Hyperparameter Tuning](1_Scaling_Hyperparameter_Tuning.ipynb) will show you two different ways to scale your data and tune the hyperparameters of your models. Furthermore, it will introduce the concept of cross-validation.

In the notebook [Exercise_Machine_Learning](2_Exercise_Machine_Learning.ipynb), you will have the chance to practice what you have seen in the previous notebooks. Before you start, make sure to download the data from the database.

The BONUS notebook [Feature Engineering](3_BONUS_Feature_Engineering.ipynb) provides an example of the most common feature engineering techniques and their usage (imputation, one-hot encoding, binning, scaling, feature creation).

## Table of Contents
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Limitations](#limitations)
- [License](#license)

## Features

### Scaling & Hyperparameter Tuning
- **What it does:** Demonstrates how to scale data and tune hyperparameters using different techniques.
- **Why it exists:** Essential for building robust machine learning models that generalize well.
- **Why it is useful:** Improves model performance by optimizing both feature scaling and hyperparameter settings.

### Exercise_Machine_Learning
- **What it does:** Provides hands-on practice with the concepts learned in previous notebooks.
- **Why it exists:** Reinforces understanding through practical application.
- **Why it is useful:** Enhances learning and retention of machine learning techniques.

### Feature Engineering
- **What it does:** Explains various feature engineering techniques to improve model performance.
- **Why it exists:** Crucial for creating meaningful features that capture the underlying patterns in data.
- **Why it is useful:** Leads to better model accuracy and generalization.

## How It Works

The repository consists of a series of Jupyter notebooks designed to teach different machine learning techniques. Each notebook covers specific topics, from scaling and hyperparameter tuning to feature engineering and classifier calibration. The workflow involves setting up the environment, installing dependencies, downloading data, and running the notebooks.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Jupyter Notebook** | Interactive computing environment for creating and sharing documents that contain live code, equations, visualizations, and narrative text. |
| **Matplotlib** | A plotting library in Python used for creating static, interactive, and animated visualizations in Python. |
| **Seaborn** | A data visualization library based on Matplotlib that provides a high-level interface for drawing attractive statistical graphics. |
| **NumPy** | A fundamental package for scientific computing with Python, providing support for large, multi-dimensional arrays and matrices, along with a collection of mathematical functions to operate on these arrays. |
| **Pandas** | A data manipulation library in Python that provides data structures and operations for manipulating numerical tables and time series. |
| **Scikit-learn** | A machine learning library in Python that provides simple and efficient tools for data mining and data analysis, built on NumPy, SciPy, and matplotlib. |
| **python-dotenv** | A Python package to load environment variables from a `.env` file into `os.environ`, making it easy to manage configuration settings. |
| **psycopg2-binary** | A PostgreSQL database adapter for Python that allows you to interact with PostgreSQL databases using Python code. |
| **SQLAlchemy** | An SQL toolkit and Object-Relational Mapping (ORM) system for Python, providing a full suite of well-known enterprise-level persistence patterns.

## Requirements

The project requires the following runtime dependencies:

- Python 3.11.3
- Jupyter Notebook
- Matplotlib
- Seaborn
- NumPy
- Pandas
- Scikit-learn
- python-dotenv
- psycopg2-binary
- SQLAlchemy

## Installation

To set up your environment, follow these steps:

### macOS

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### WindowsOS

For PowerShell CLI:

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For Git-Bash CLI:

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The data used in this notebook is saved in a `.zip` file. To unzip it, copy the block below into your terminal:

```bash
unzip data.zip
```

## Configuration

No specific configuration files or environment variables are required for running the notebooks.

## Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/PartORG/hands_on_ml.git
   cd hands_on_ml
   ```

2. Set up the virtual environment and install dependencies:
   - macOS:
     ```bash
     pyenv local 3.11.3
     python -m venv .venv
     source .venv/bin/activate
     pip install --upgrade pip
     pip install -r requirements.txt
     ```
   - WindowsOS (PowerShell):
     ```powershell
     pyenv local 3.11.3
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     python -m pip install --upgrade pip
     pip install -r requirements.txt
     ```
   - WindowsOS (Git-Bash):
     ```bash
     pyenv local 3.11.3
     python -m venv .venv
     source .venv/Scripts/activate
     python -m pip install --upgrade pip
     pip install -r requirements.txt
     ```

3. Unzip the data file:
   ```bash
   unzip data.zip
   ```

4. Open a Jupyter Notebook and run the notebooks in sequence.

## Usage

To run the notebooks, open them in your Jupyter environment:

```bash
jupyter notebook
```

Navigate to the notebooks in the browser and execute the cells as needed.

## Project Structure

```
hands_on_ml/
├── .github/workflows/
│   ├── REGX_test_import_libraries.sh
│   ├── discord-webhook-notify.yml
│   ├── replacement.yml
│   └── workflow-02.yml
├── .gitignore
├── 1_Scaling_Hyperparameter_Tuning.ipynb
├── 1_Scaling_Hyperparameter_Tuning_Moses.ipynb
├── 2_Exercise_Machine_Learning.ipynb
├── 3_BONUS_Feature_Engineering.ipynb
├── 4_Classifier_calibration.ipynb
├── README.md
├── env/
│   └── .DS_Store
├── images/
│   ├── Stacked-Chart.svg
│   ├── basic_model.png
│   ├── cross_validation.png
│   ├── feature_eng.png
│   ├── grid_search_cv.png
│   ├── normalization_vs_standardization.png
│   ├── olaf.jpeg
│   └── sk_pipeline.png
└── requirements.txt
```

- **.github/workflows/**: Contains GitHub Actions workflows for testing and notifications.
- **.gitignore**: Specifies files to be ignored by Git.
- **1_Scaling_Hyperparameter_Tuning.ipynb** and **1_Scaling_Hyperparameter_Tuning_Moses.ipynb**: Notebooks explaining scaling and hyperparameter tuning.
- **2_Exercise_Machine_Learning.ipynb**: Notebook for practicing machine learning techniques.
- **3_BONUS_Feature_Engineering.ipynb**: Bonus notebook on feature engineering.
- **4_Classifier_calibration.ipynb**: Notebook on classifier calibration.
- **README.md**: This file.
- **env/**: Virtual environment directory (not shown).
- **images/**: Directory containing various images used in the notebooks.

## Development

The development workflow involves:

1. Cloning the repository.
2. Setting up a virtual environment and installing dependencies.
3. Running the Jupyter notebooks to understand and modify the code.
4. Committing changes and pushing them to the remote repository.

## Limitations

- The project assumes familiarity with Python and basic machine learning concepts.
- No support for Windows environments without PowerShell or Git-Bash.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.