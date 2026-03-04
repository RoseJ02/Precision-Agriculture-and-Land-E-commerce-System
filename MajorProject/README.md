# Precision Agriculture and Land E-Commerce System

## Overview

The **Precision Agriculture and Land E-Commerce System** is a web-based platform that combines machine learning with an online marketplace to support smarter agricultural decision-making.

The system predicts suitable crops for a specific district based on environmental factors such as soil properties, rainfall, temperature, humidity, and nutrient levels. In addition to crop recommendation, the platform also provides an e-commerce module where users can list, buy, and explore agricultural land.

This project aims to promote **data-driven agriculture**, improve land utilization, and simplify agricultural land transactions.

---

## Objectives

* Predict suitable crops for different regions using machine learning.
* Help farmers make data-driven decisions instead of relying only on traditional knowledge.
* Provide a digital platform for buying and selling agricultural land.
* Improve agricultural productivity and sustainable farming practices.

---

## Key Features

### Crop Prediction Module

* Predicts the most suitable crops for a selected district.
* Uses environmental parameters such as:

  * Soil nutrients (N, P, K)
  * Soil pH
  * Temperature
  * Rainfall
  * Humidity
* Displays the **top three recommended crops**.

### Land E-Commerce Platform

* Allows users to buy and sell agricultural land.
* Sellers can upload land details including:

  * Location
  * Size
  * Soil type
  * Price
  * Ownership documents
* Buyers can browse listings and view property information.

### User Authentication

* Secure login and registration system.
* Separate functionality for buyers and sellers.

### Agricultural Chatbot

* Integrated chatbot that answers agriculture-related queries.
* Provides assistance on crops, soil management, fertilizers, and farming practices.

---

## System Architecture

The platform integrates multiple components:

* Machine Learning Model for crop prediction
* Web application interface for user interaction
* Backend APIs for data processing
* Database for storing user and land listing data

The system processes environmental and soil data to generate crop predictions while simultaneously enabling land trading through an online marketplace.

---

## Machine Learning Models Used

Several machine learning algorithms were evaluated for crop prediction:

* Random Forest
* XGBoost
* Support Vector Machines (SVM)
* Deep Neural Networks (DNN)

Among these models, **Random Forest and XGBoost achieved the best performance**, with accuracy values close to **99%**.

---

## Datasets

The project integrates multiple datasets including:

* Soil data collected from government sources
* Weather data obtained through APIs
* Crop dataset sourced from Kaggle

These datasets include information from **26 districts in Maharashtra** and cover parameters required for crop recommendation.

---

## Technologies Used

### Programming

* Python
* JavaScript

### Machine Learning

* Scikit-learn
* XGBoost
* TensorFlow / Keras

### Backend

* Flask

### Database

* MongoDB

### Frontend

* HTML
* CSS
* JavaScript

---

## How to Run the Project

### 1 Clone the repository

```
git clone https://github.com/RoseJ02/Precision-Agriculture-and-Land-E-commerce-System.git
```

### 2 Navigate to the project folder

```
cd Precision-Agriculture-and-Land-E-commerce-System
```

### 3 Install dependencies

```
pip install -r requirements.txt
```

### 4 Run the application

```
python app.py
```

The web application will start locally.

---

## Project Modules

1. Crop Prediction System
2. Land Marketplace
3. User Authentication
4. Chatbot Assistance

Together these modules provide an integrated platform supporting **agricultural decision-making and land transactions**.

---

## Results

The crop prediction model achieved high accuracy during evaluation.

Random Forest produced the most reliable results with minimal classification errors and strong performance across environmental datasets.

---

## Future Scope

Future improvements may include:

* Integration of IoT sensors for real-time soil monitoring
* Expansion to additional agricultural regions
* Inclusion of pest detection and fertilizer recommendation
* Integration of remote sensing and satellite data

---


