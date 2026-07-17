# Customer Churn Prediction using Ensemble Techniques

## Problem Statement

Bank XYZ has been observing a lot of customers closing their accounts or switching to competitor banks over the past couple of quarters. As such, this has caused a huge dent in the quarterly revenues and might drastically affect annual revenues for the ongoing financial year, causing stocks to plunge and market cap to reduce by X %. A team of business, product, engineering and data science folks have been put together to arrest this slide. 

**Objective**: Can we build a model to predict, with a reasonable accuracy, the customers who are going to churn in the near future? Being able to accurately estimate when they are going to churn will be an added bonus.

**Definition of churn**: A customer having closed all their active accounts with the bank is said to have churned. Churn can be defined in other ways as well, based on the context of the problem. A customer not transacting for 6 months or 1 year can also be defined as to have churned, based on the business requirements.

## How to set the target/goal for the metrics?

* **Data science-related metrics**:
    - Recall: >70%
    - Precision: >70%
    - F1-score: >70%

* **Business metrics**: Usually, it's top down. But a good practice is to consider it to make at least half the impact of the data science metric. For example, if we take the Recall target as **70%** (which means correctly identifying 70% of customers who are going to churn in the near future), we can expect that due to business intervention (offers, getting in touch with customers, etc.), 50% of the customers can be saved from being churned, which means at least a **35%** improvement in the Churn Rate.

---

## Execution Instructions

### Python version 3.8.10

To create a virtual environment and install requirements in Python 3.8 on different operating systems, follow the instructions below:

### For Windows:

Open the Command Prompt by pressing Win + R, typing "cmd", and pressing Enter.

Change the directory to the desired location for your project:

`cd C:\path\to\project`

Create a new virtual environment using the venv module:

`python -m venv myenv`

Activate the virtual environment:

`myenv\Scripts\activate`

Install the project requirements using pip:

`pip install -r requirements.txt`

### For Linux/Mac:

Open a terminal.

Change the directory to the desired location for your project:

`cd /path/to/project`

Create a new virtual environment using the venv module:

`python3.8 -m venv myenv`

Activate the virtual environment:

`source myenv/bin/activate`

Install the project requirements using pip:

`pip install -r requirements.txt`

These instructions assume you have Python 3.8 installed and added to your system's PATH variable.

## Execution Instructions if Multiple Python Versions Installed

If you have multiple Python versions installed on your system, you can use the Python Launcher to create a virtual environment with Python 3.8. Specify the version using the -p or --python flag. Follow the instructions below:

### For Windows:

Open the Command Prompt by pressing Win + R, typing "cmd", and pressing Enter.

Change the directory to the desired location for your project:

`cd C:\path\to\project`

Create a new virtual environment using the Python Launcher:

`py -3.8 -m venv myenv`

*Note: Replace myenv with your desired virtual environment name.*

Activate the virtual environment:

`myenv\Scripts\activate`

Install the project requirements using pip:

`pip install -r requirements.txt`

### For Linux/Mac:

Open a terminal.

Change the directory to the desired location for your project:

`cd /path/to/project`

Create a new virtual environment using the Python Launcher:

`python3.8 -m venv myenv`

*Note: Replace myenv with your desired virtual environment name.*

Activate the virtual environment:

`source myenv/bin/activate`

Install the project requirements using pip:

`pip install -r requirements.txt`

By specifying the version using `py -3.8` or `python3.8`, you can ensure that the virtual environment is created using Python 3.8 specifically, even if you have other Python versions installed.
