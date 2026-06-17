# AWS Sales Demand Forecasting Pipeline

## Project Overview

This project is an end-to-end Sales Demand Forecasting Pipeline built using AWS S3, PySpark, Pandas, and XGBoost.

The pipeline reads historical sales data from AWS S3, performs ETL operations and feature engineering using PySpark, trains a machine learning model to forecast future demand, and stores prediction results back in AWS S3.

---

## Architecture

Sales Data CSV

↓

AWS S3

↓

Pandas + s3fs

↓

PySpark DataFrame

↓

ETL Processing

↓

Feature Engineering

↓

XGBoost Model

↓

Demand Forecast Predictions

↓

AWS S3 Output

---

## Technologies Used

* Python
* AWS S3
* AWS IAM
* Pandas
* PySpark
* Apache Spark
* NumPy
* Scikit-Learn
* XGBoost
* Boto3
* s3fs

---

## Project Workflow

### 1. Data Ingestion

* Sales dataset stored in AWS S3
* Data loaded using Pandas and s3fs
* Converted into a PySpark DataFrame

### 2. ETL Processing

* Date formatting
* Data type conversion
* Data cleaning
* Temporary Spark views creation

### 3. Feature Engineering

* Year extraction
* Month extraction
* Day of week extraction
* 7-day rolling average sales
* 30-day rolling average sales
* Future demand target generation

### 4. Machine Learning

* One-hot encoding
* Train-test split
* XGBoost model training
* Demand forecasting
* MAE evaluation

### 5. Output Generation

* Forecast generation
* CSV creation
* Upload predictions back to AWS S3 using Boto3

---

## Project Structure

aws-sales-demand-forecasting-pipeline/

├── Sales_Forecasting.ipynb

├── README.md

├── requirements.txt

├── data/

│ └── Perfumes_Sales_Data.csv

├── output/

│ └── forecast_predictions_output.csv

└── images/

└── architecture-diagram.png

---

## Key Features

* End-to-end data pipeline
* AWS S3 integration
* ETL using PySpark
* Time-series feature engineering
* Demand forecasting using XGBoost
* Automated prediction export to AWS S3

---

## Results

The model predicts future product demand using historical sales patterns and stores forecast results in AWS S3 for further analysis and reporting.

---

## Author

Mohindar Singh
