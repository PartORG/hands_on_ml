# Hands on Machine Learning

A comprehensive guide to mastering machine learning techniques, designed for Data Scientists and enthusiasts alike.

[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/PartORG/hands_on_ml/workflow-02.yml?branch=main)](https://github.com/PartORG/hands_on_ml/actions/workflows/workflow-02.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Introduction

This repository contains a series of Jupyter notebooks that cover essential machine learning techniques every Data Scientist should know. Each notebook is designed to be self-contained, providing practical examples and exercises to help you deepen your understanding.

The primary workflow involves:

1. **Scaling & Hyperparameter Tuning**: Learn how to scale data and tune model hyperparameters using cross-validation.
2. **Exercise_Machine_Learning**: Practice the techniques learned in previous notebooks by working with real-world data.
3. **Feature Engineering**: Explore various feature engineering techniques, including imputation, one-hot encoding, binning, scaling, and feature creation.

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
- **What it does**: Demonstrates how to scale data and tune model hyperparameters using cross-validation.
- **Why it exists**: Essential for building robust machine learning models that generalize well to new data.
- **Why it is useful**: Improves model performance and prevents overfitting.

### Exercise_Machine_Learning
- **What it does**: Provides hands-on practice with real-world datasets.
- **Why it exists**: Reinforces theoretical knowledge through practical application.
- **Why it is useful**: Enhances problem-solving skills and prepares you for real-world challenges.

### Feature Engineering
- **What it does**: Explains various techniques to enhance model performance by creating new features from existing data.
- **Why it exists**: Crucial for building more accurate and interpretable models.
- **Why it is useful**: Improves model predictive power and reduces overfitting.

## How It Works

The repository follows a structured workflow:

1. **Set Up Environment**: Install the required packages using `requirements.txt`.
2. **Download Data**: Unzip the data file provided in the repository.
3. **Run Notebooks**: Execute the Jupyter notebooks to learn and practice machine learning techniques.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Jupyter Notebook | Interactive environment for running Python code, visualizations, and documentation. |
| Matplotlib & Seaborn | Libraries for creating static, animated, and interactive visualizations in Python. |
| NumPy & Pandas | Fundamental packages for scientific computing with Python. |
| scikit-learn | Simple and efficient tools for data mining and data analysis. |
| python-dotenv | Loads environment variables from a `.env` file into `os.environ`. |
| psycopg2-binary & SQLAlchemy | Libraries for working with PostgreSQL databases in Python. |

## Requirements

The project requires the following runtime dependencies:

- Python 3.11.3
- Jupyter Notebook
- Matplotlib
- Seaborn
- NumPy
- Pandas
- scikit-learn
- python-dotenv
- psycopg2-binary
- SQLAlchemy

## Installation

### macOS

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### WindowsOS

#### PowerShell CLI

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### Git-Bash CLI

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Configuration

No specific configuration is required beyond setting up the virtual environment and installing dependencies.

## Quick Start

1. Fork the repository.
2. Set up a new virtual environment using the provided commands.
3. Unzip the data file:
    ```bash
    unzip data.zip
    ```
4. Open the Jupyter notebooks in your preferred IDE or directly from the browser.

## Usage

Run the Jupyter notebooks to explore and practice machine learning techniques:

- **1_Scaling_Hyperparameter_Tuning.ipynb**: Learn about scaling and hyperparameter tuning.
- **2_Exercise_Machine_Learning.ipynb**: Practice with real-world data.
- **3_BONUS_Feature_Engineering.ipynb**: Explore feature engineering techniques.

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

## Development

The repository includes GitHub workflows for testing and notifications. Contributions are welcome, but please ensure that all changes are well-documented and tested.

## Limitations

- The notebooks assume a basic understanding of Python and machine learning concepts.
- Some features may require additional setup or configuration depending on your environment.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.