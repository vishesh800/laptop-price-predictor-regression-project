# 💻 Laptop Price Predictor

A Machine Learning-based web application that predicts the price of a laptop based on its hardware specifications and configuration.

The project uses a regression-based Machine Learning pipeline with feature engineering, preprocessing, and ensemble models. The trained model is integrated with a Streamlit web application and can be run locally or through Docker.

---

## 🚀 Live Project

The application can be run using the pre-built Docker image available on Docker Hub.

**Docker Image:**

```bash
visheshbaliyan184/price_predictor:latest
```

---

## 📌 Project Overview

Buying a laptop can be difficult because laptop prices depend on several technical specifications such as:

- Brand
- Laptop type
- RAM
- Weight
- Touchscreen
- IPS display
- Screen resolution
- Pixel density (PPI)
- CPU
- HDD storage
- SSD storage
- GPU
- Operating System

This project uses Machine Learning to learn the relationship between these specifications and laptop prices and provides an estimated price for a given laptop configuration.

The application provides a simple interactive interface where users can enter laptop specifications and get an estimated price instantly.

---

## ✨ Features

- 📊 Machine Learning-based laptop price prediction
- 🧹 Data preprocessing and feature engineering
- 🔤 Categorical feature encoding using One-Hot Encoding
- 🖥️ Interactive Streamlit user interface
- 📦 Pre-trained Machine Learning pipeline
- 🐳 Dockerized application
- ☁️ Docker image available on Docker Hub
- 📓 Complete Jupyter Notebook for model development
- 💾 Saved model and dataset using Pickle

---

## 🛠️ Tech Stack

### Programming Language

- Python

### Data Analysis & Manipulation

- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-learn
- XGBoost

### Machine Learning Techniques

- Regression
- Feature Engineering
- One-Hot Encoding
- Column Transformer
- Pipeline
- Ensemble Learning
- Stacking / Voting-based regression models

### Web Application

- Streamlit

### Deployment & Containerization

- Docker
- Docker Hub

### Development Tools

- Jupyter Notebook
- VS Code
- Git
- GitHub

---

## 🧠 Machine Learning Workflow

The project follows the following Machine Learning workflow:

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis (EDA)
     ↓
Feature Engineering
     ↓
Feature Selection
     ↓
Train-Test Split
     ↓
Categorical Feature Encoding
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Pipeline Creation
     ↓
Model Serialization
     ↓
Streamlit Application
     ↓
Docker Containerization
```

---

## 🔧 Feature Engineering

Several features are engineered from the original dataset to improve model performance.

### Memory Features

The original memory specification is processed to extract:

- HDD
- SSD
- Hybrid Storage
- Flash Storage

### Display Features

The screen resolution is used to calculate **Pixels Per Inch (PPI)**.

The formula used is:

```text
PPI = √(X_resolution² + Y_resolution²) / Screen_Size
```

### Binary Features

Categorical Yes/No features such as:

- Touchscreen
- IPS Display

are converted into numerical values.

---

## 🤖 Machine Learning Model

The project experiments with multiple regression algorithms, including:

- Linear Regression
- K-Nearest Neighbors Regressor
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- AdaBoost Regressor
- Extra Trees Regressor
- Support Vector Regressor
- XGBoost Regressor

The final model is integrated into a Scikit-learn pipeline that performs preprocessing and prediction.

The trained pipeline is saved as:

```text
pipe.pkl
```

The processed dataset used by the application is saved as:

```text
df.pkl
```

---

## 📁 Project Structure

```text
laptop-price-predictor-regression-project/
│
├── app.py
│
├── laptop-price-predictor.ipynb
│
├── pipe.pkl
│
├── df.pkl
│
├── requirements.txt
│
├── Dockerfile
│
├── .dockerignore
│
├── .gitignore
│
└── README.md
```

### File Description

| File | Description |
|---|---|
| `app.py` | Streamlit web application |
| `laptop-price-predictor.ipynb` | Jupyter Notebook containing data analysis, preprocessing, feature engineering and model training |
| `pipe.pkl` | Serialized trained Machine Learning pipeline |
| `df.pkl` | Serialized dataset used by the Streamlit application |
| `requirements.txt` | Python dependencies required by the project |
| `Dockerfile` | Instructions for building the Docker image |
| `.dockerignore` | Files and directories excluded from the Docker build context |
| `.gitignore` | Files and directories excluded from Git |
| `README.md` | Project documentation |

---

# 🖥️ Run the Project Locally

## 1. Clone the Repository

```bash
git clone https://github.com/vishesh800/laptop-price-predictor-regression-project.git
```

Move into the project directory:

```bash
cd laptop-price-predictor-regression-project
```

---

## 2. Create a Virtual Environment

Create a Python virtual environment:

```bash
python -m venv .venv
```

### Windows PowerShell

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```cmd
.venv\Scripts\activate
```

---

## 3. Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

---

## 4. Run the Streamlit Application

Start the application:

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

# 🐳 Run Using Docker

You can run the application using Docker without installing the Python dependencies manually.

## 1. Pull the Docker Image

Pull the pre-built image from Docker Hub:

```bash
docker pull visheshbaliyan184/price_predictor:latest
```

---

## 2. Run the Docker Container

Run the container using:

```bash
docker run -p 8501:8501 visheshbaliyan184/price_predictor:latest
```

---

## 3. Open the Application

Once the container is running, open your browser and visit:

```text
http://localhost:8501
```

---

## 🔌 Port Mapping

The Docker command:

```bash
docker run -p 8501:8501 visheshbaliyan184/price_predictor:latest
```

uses the following port mapping:

| Host Port | Container Port |
|---|---|
| `8501` | `8501` |

The syntax is:

```text
-p HOST_PORT:CONTAINER_PORT
```

Therefore:

```text
-p 8501:8501
```

means that port `8501` on your local machine is mapped to port `8501` inside the Docker container.

---

# 🐳 Run Docker Container in Background

To run the application in detached mode:

```bash
docker run -d -p 8501:8501 --name laptop-price-predictor visheshbaliyan184/price_predictor:latest
```

Now open:

```text
http://localhost:8501
```

---

## Stop the Container

```bash
docker stop laptop-price-predictor
```

---

## Start the Container Again

```bash
docker start laptop-price-predictor
```

---

## Remove the Container

```bash
docker rm laptop-price-predictor
```

---

## View Running Containers

```bash
docker ps
```

To view all containers:

```bash
docker ps -a
```

---

# 🏗️ Build the Docker Image Locally

If you want to build the Docker image yourself instead of pulling it from Docker Hub, run:

```bash
docker build -t price_predictor .
```

Run the newly built image:

```bash
docker run -p 8501:8501 price_predictor
```

Then open:

```text
http://localhost:8501
```

---

# ☁️ Docker Hub

The Docker image for this project is available on Docker Hub.

Pull the latest image using:

```bash
docker pull visheshbaliyan184/price_predictor:latest
```

Run it using:

```bash
docker run -p 8501:8501 visheshbaliyan184/price_predictor:latest
```

---

# 📊 Model Prediction

The Streamlit application accepts the following laptop specifications:

- Brand
- Laptop Type
- RAM
- Weight
- Touchscreen
- IPS Display
- Screen Size
- Screen Resolution
- CPU
- HDD
- SSD
- GPU
- Operating System

The application processes the input, calculates derived features such as PPI, passes the data through the trained Machine Learning pipeline, and returns the predicted laptop price.

---

# 🔄 Model Pipeline

The prediction pipeline performs the following steps:

```text
User Input
    ↓
Create Input DataFrame
    ↓
Feature Transformation
    ↓
One-Hot Encoding
    ↓
Numerical Feature Processing
    ↓
Trained Regression Model
    ↓
Predicted Log Price
    ↓
Exponential Transformation
    ↓
Predicted Laptop Price
```

---

# 📓 Model Development

The complete Machine Learning workflow is available in:

```text
laptop-price-predictor.ipynb
```

The notebook includes:

- Data loading
- Data cleaning
- Exploratory Data Analysis
- Feature engineering
- Feature transformation
- Model training
- Model comparison
- Model evaluation
- Pipeline creation
- Model serialization

---

# 📈 Evaluation Metrics

The regression models are evaluated using:

### R² Score

Measures how well the model explains the variance in the target variable.

A higher R² score indicates better model performance.

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted values.

A lower MAE indicates better performance.

---

# 🐙 GitHub

This project is hosted on GitHub:

```text
https://github.com/vishesh800/laptop-price-predictor-regression-project
```

---

# 🐳 Docker Image

Docker Hub Image:

```text
visheshbaliyan184/price_predictor
```

Pull the latest version:

```bash
docker pull visheshbaliyan184/price_predictor:latest
```

---

# 👨‍💻 Author

**Vishesh Baliyan**

GitHub: [@vishesh800](https://github.com/vishesh800)

---

# 📄 License

This project is intended for educational and demonstration purposes.
