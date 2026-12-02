# ❤️ Heart Disease Prediction
### End-to-End Machine Learning Web Application

<p align="center">
  <strong>An AI-powered application that predicts the likelihood of heart disease based on patient health parameters.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-Random%20Forest-orange?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Render-Deployed-46E3B7?style=flat-square&logo=render&logoColor=black"/>
  <img src="https://img.shields.io/badge/Vercel-Deployed-black?style=flat-square&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS%20ECR-Image%20Pushed-FF9900?style=flat-square&logo=amazonaws&logoColor=white"/>
</p>

---

An end-to-end Machine Learning application that predicts the likelihood of heart disease based on patient health parameters.

The project combines a trained Random Forest classification model, a FastAPI backend, and a React frontend to provide predictions through an interactive web interface.

The application is currently deployed online using **Render (Backend)** and **Vercel (Frontend)**. Docker is used to containerize the backend, and the Docker image has been successfully pushed to **AWS Elastic Container Registry (ECR)**. AWS EC2 deployment is the next stage of the cloud deployment workflow.

<p align="center">

**🌐 Live Demo:**  
https://heart-disease-prediction-project-kappa.vercel.app/

**📂 GitHub Repository:**  
https://github.com/sakshiii132/Heart-Disease-prediction-Project

**⚙️ Backend API:**  
https://heart-disease-prediction-project-1k3c.onrender.com/

**📖 API Documentation:**  
https://heart-disease-prediction-project-1k3c.onrender.com/docs

</p>

---

## 📌 Table of Contents

1. Project Overview
2. Project Objectives
3. Key Features
4. Technologies Used
5. Dataset Description
6. Machine Learning Workflow
7. Model Development
8. Model Deployment Architecture
9. Project Structure
10. Installation and Setup
11. Running the Backend
12. Running the Frontend
13. API Documentation
14. Sample Prediction Request
15. Automated Testing and CI
16. Cloud Deployment – Render and Vercel
17. Docker and AWS Implementation
18. Environment Variables
19. Challenges and Solutions
20. Future Improvements
21. Disclaimer
22. Author

---

## 1. 📖 Project Overview

Heart disease is a major health concern worldwide. Machine Learning can help identify patterns in patient health data and estimate the likelihood of heart disease.

This project implements a classification-based prediction system using a Random Forest model trained on a heart disease dataset.

Users can enter health-related information through a web interface. The frontend sends the information to a FastAPI backend, which processes the input and generates a prediction using the trained model.

The prediction and estimated probability are then displayed on the frontend.

The application follows a complete end-to-end Machine Learning workflow:

**Dataset → Data Preprocessing → Exploratory Data Analysis → Feature Engineering → Model Training → Model Evaluation → Model Saving → FastAPI → React → Docker → Cloud Deployment**

---

## 2. 🎯 Project Objectives

- Develop a Machine Learning classification model for heart disease prediction.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Apply feature engineering and feature encoding.
- Train and evaluate classification models.
- Save the trained model for future predictions.
- Build a REST API using FastAPI.
- Develop an interactive frontend using React.
- Connect the frontend and backend.
- Containerize the backend application using Docker.
- Store the Docker image in AWS Elastic Container Registry (ECR).
- Implement automated testing using GitHub Actions.
- Deploy the frontend and backend using cloud hosting platforms.
- Prepare the Dockerized backend for deployment on AWS EC2.

---

## 3. ✨ Key Features

### 🧠 Machine Learning

- Data preprocessing and cleaning.
- Exploratory Data Analysis.
- Feature engineering.
- Categorical variable encoding.
- Random Forest classification.
- Prediction probability calculation.
- Saved model artifact for reuse.

### ⚙️ Backend

- FastAPI-based REST API.
- Pydantic input validation.
- Model loading using Joblib.
- Missing-value handling using training-data means for specified fields.
- Feature alignment before prediction.
- CORS configuration for frontend connectivity.
- Error handling.

### 🎨 Frontend

- Interactive React interface.
- Health parameter input form.
- API integration using Fetch.
- Prediction result display.
- Prediction probability display.
- Error handling for API communication.

### 🚀 Deployment and Development

- GitHub version control.
- GitHub Actions CI workflow.
- Render backend hosting.
- Vercel frontend hosting.
- Docker backend containerization.
- AWS CLI configuration.
- AWS ECR repository creation.
- Docker image upload to AWS ECR.
- Preparation for AWS EC2 deployment.

---

## 4. 🛠️ Technologies Used

### Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,react,vite,fastapi,docker,git,github,githubactions,aws,vscode" />
</p>

### Data Science and Machine Learning

<p align="left">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Joblib-2C3E50?style=for-the-badge"/>
</p>

### Backend Development

<p align="left">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Uvicorn-4051B5?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"/>
</p>

### Frontend Development

<p align="left">
  <img src="https://skillicons.dev/icons?i=react,js,html,css,vite" />
</p>

### DevOps and Cloud

<p align="left">
  <img src="https://skillicons.dev/icons?i=docker,github,githubactions,aws" />
</p>

### Deployment Platforms

<p align="left">
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon%20ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white"/>
</p>

| Category | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Serialization | Joblib |
| Backend | FastAPI |
| API Server | Uvicorn |
| Data Validation | Pydantic |
| Frontend | React.js |
| Frontend Build Tool | Vite |
| Containerization | Docker |
| Version Control | Git, GitHub |
| Automated Testing | Pytest, GitHub Actions |
| Backend Deployment | Render |
| Frontend Deployment | Vercel |
| Cloud Platform | Amazon Web Services (AWS) |
| Container Registry | Amazon Elastic Container Registry (ECR) |
| Cloud Infrastructure | Amazon EC2 (planned deployment) |

---

## 5. 📊 Dataset Description

The project uses a heart disease dataset containing patient health information and a target variable indicating the presence or absence of heart disease.

The dataset includes the following attributes:

| Feature | Description |
|---|---|
| Age | Age of the patient |
| Sex | Sex of the patient |
| ChestPainType | Type of chest pain |
| RestingBP | Resting blood pressure |
| Cholesterol | Serum cholesterol level |
| FastingBS | Fasting blood sugar indicator |
| RestingECG | Resting electrocardiogram results |
| MaxHR | Maximum heart rate achieved |
| ExerciseAngina | Exercise-induced angina |
| Oldpeak | ST depression induced by exercise |
| ST_Slope | Slope of the peak exercise ST segment |
| HeartDisease | Target variable |

**Target variable:**

- `0` – No heart disease indicated in the dataset.
- `1` – Heart disease indicated in the dataset.

The target column is used during model training and is not required as an input when making a prediction.

---

## 6. 🔄 Machine Learning Workflow

### Step 1: Data Collection

The heart disease dataset was loaded into Python using Pandas.

### Step 2: Data Cleaning

The dataset was inspected for:
- Missing values.
- Duplicate records.
- Incorrect data types.
- Invalid or inconsistent values.

### Step 3: Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset and identify patterns.

Analysis included:
- Distribution of patient ages.
- Heart disease distribution.
- Cholesterol analysis.
- Resting blood pressure analysis.
- Maximum heart rate analysis.
- Relationships between input features and the target variable.
- Correlation analysis.

Visualization libraries used:
- Matplotlib
- Seaborn

### Step 4: Feature Engineering

Additional features were created to improve the information available to the model.

**Age Group**

Patients were grouped into age categories using `pd.cut()`.

**Maximum Heart Rate Percentage**

Calculated using:

`MaxHR_Percentage = (MaxHR / (220 - Age)) × 100`

**Age and Oldpeak Interaction**

Calculated using:

`Age_Oldpeak = Age × Oldpeak`

### Step 5: Categorical Encoding

Categorical variables were converted into numerical representations using One-Hot Encoding.

`pd.get_dummies()` was used with `drop_first=True`.

### Step 6: Model Training

A Random Forest Classifier was trained using the prepared dataset.

Random Forest combines multiple decision trees to generate a classification result.

### Step 7: Model Evaluation

The model was evaluated using appropriate classification evaluation techniques.

Common classification metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC

Refer to the project notebooks for the actual experimental results.

### Step 8: Model Saving

The trained model and preprocessing information were saved together using Joblib.

The saved artifact contains:

- Trained model.
- Training feature columns.
- Cholesterol mean.
- Resting blood pressure mean.
- Age group bins.
- Age group labels.

The artifact is stored at:

`backend/models/heart_disease_artifact.pkl`

This allows the backend to load the trained model without retraining it every time the application starts.

---

## 7. 🤖 Model Development

The project uses the **Random Forest Classifier**.

Random Forest is an ensemble learning algorithm that builds multiple decision trees and combines their predictions.

### Why Random Forest?

- Handles classification problems.
- Can model nonlinear relationships.
- Combines multiple decision trees.
- Supports probability predictions.
- Provides feature importance information.

### Prediction Process

1. User enters health parameters.
2. Frontend sends the information to the backend.
3. FastAPI validates the request.
4. Backend handles specified zero-value replacements.
5. Feature engineering is performed.
6. Categorical features are encoded.
7. Input columns are aligned with the model's training features.
8. The Random Forest model generates a prediction.
9. Prediction probability is calculated.
10. The result is returned to the frontend.

---

## 8. 🏗️ Model Deployment Architecture

The application uses a separate frontend and backend deployment architecture.

### Current Live Application

```text
                USER
                  |
                  v
           REACT FRONTEND
               (Vercel)
                  |
                  | HTTP POST Request
                  v
            FASTAPI BACKEND
                (Render)
                  |
                  v
           INPUT VALIDATION
               (Pydantic)
                  |
                  v
           DATA PREPROCESSING
                  |
                  v
           FEATURE ENGINEERING
                  |
                  v
            TRAINED ML MODEL
             (Random Forest)
                  |
                  v
           PREDICTION RESULT
                  |
                  v
             JSON RESPONSE
                  |
                  v
            REACT FRONTEND
                  |
                  v
             DISPLAY RESULT
```

### Docker and AWS Workflow

```text
          BACKEND APPLICATION
                   |
                   v
                 DOCKER
                   |
                   v
             DOCKER IMAGE
                   |
                   v
                AWS ECR
            (Image Storage)
                   |
                   v
                AWS EC2
          (Deployment Pending)
                   |
                   v
           DOCKER CONTAINER
          (Deployment Pending)
                   |
                   v
            LIVE BACKEND API
```

---

## 9. 📁 Project Structure

```text
Heart-Disease-prediction-Project/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── backend/
│   │
│   ├── app/
│   │   └── main.py
│   │
│   ├── models/
│   │   └── heart_disease_artifact.pkl
│   │
│   ├── tests/
│   │   └── test_api.py
│   │
│   └── requirements.txt
│
├── data/
│
├── frontend/
│   │
│   ├── src/
│   │   ├── App.jsx
│   │   └── ...
│   │
│   ├── package.json
│   ├── index.html
│   └── vite.config.js
│
├── notebooks/
│
├── .gitignore
├── README.md
├── COMMANDS.md
├── PROJECT_DOCUMENTATION.md
└── heart.csv
```

*Note: This structure highlights the main project components. Some generated files and additional assets are omitted.*

---

## 10. 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Install the following:

- Python 3.10 or later (use a version compatible with the installed dependencies).
- Node.js and npm.
- Git.
- Visual Studio Code (recommended).

### Step 1: Clone the Repository

```bash
git clone https://github.com/sakshiii132/Heart-Disease-prediction-Project.git
```

Navigate into the project:

```bash
cd Heart-Disease-prediction-Project
```

### Step 2: Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 11. ⚙️ Running the Backend

Make sure you are inside the `backend` directory and the virtual environment is activated.

Run the FastAPI server:

```bash
python -m uvicorn app.main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

Open the interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

The API documentation allows you to test endpoints directly through Swagger UI.

### Available Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Checks whether the API is running |
| POST | `/predict` | Generates a heart disease prediction |

---

## 12. 🎨 Running the Frontend

Open a new terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

Create a `.env` file inside the frontend directory for local development:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

Open the URL in your browser.

**Important:** The backend must be running for the prediction functionality to work locally.

---

## 13. 🔌 API Documentation

The project uses FastAPI to expose the trained Machine Learning model through a REST API.

### Base URL – Production

```text
https://heart-disease-prediction-project-1k3c.onrender.com
```

### Home Endpoint

**Request:**

```http
GET /
```

**Example Response:**

```json
{
  "message": "Heart Disease Prediction API is running!"
}
```

### Prediction Endpoint

**Request:**

```http
POST /predict
```

The endpoint accepts patient information in JSON format and returns a prediction.

---

## 14. 🧪 Sample Prediction Request

### Input JSON

```json
{
  "Age": 45,
  "Sex": "M",
  "ChestPainType": "ATA",
  "RestingBP": 120,
  "Cholesterol": 200,
  "FastingBS": 0,
  "RestingECG": "Normal",
  "MaxHR": 160,
  "ExerciseAngina": "N",
  "Oldpeak": 1.0,
  "ST_Slope": "Up"
}
```

### Example Response

```json
{
  "prediction": 0,
  "result": "No heart disease detected",
  "heart_disease_probability": 12.45
}
```

*The response above is illustrative. Actual predictions and probability values depend on the trained model and submitted input.*

### Response Explanation

| Field | Description |
|---|---|
| prediction | Model's predicted class (0 or 1) |
| result | Human-readable prediction result |
| heart_disease_probability | Estimated model probability for class 1, expressed as a percentage |

---

## 15. 🔄 Automated Testing and CI

GitHub Actions is used to automate backend testing.

The workflow is located at:

```text
.github/workflows/ci.yml
```

### CI Workflow

The workflow performs the following steps:

1. Checks out the GitHub repository.
2. Sets up Python 3.12.
3. Installs backend dependencies.
4. Runs automated tests using Pytest.

### Run Tests Locally

Navigate to the backend directory:

```bash
cd backend
```

Run:

```bash
python -m pytest -v
```

### Current Test Coverage

- Home endpoint availability.
- Invalid prediction input validation.

GitHub Actions automatically runs the configured tests when changes are pushed to the `main` branch or when a pull request targets `main`.

---

## 16. ☁️ Cloud Deployment – Render and Vercel

The application is currently deployed using two separate hosting platforms.

### Frontend Deployment – Vercel

<kbd>STATUS: COMPLETED</kbd>

The React frontend is deployed using Vercel.

**Live Application:**

https://heart-disease-prediction-project-kappa.vercel.app/

Configuration:

| Setting | Value |
|---|---|
| Framework | Vite |
| Root Directory | `frontend` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

Production environment variable:

```env
VITE_API_URL=https://heart-disease-prediction-project-1k3c.onrender.com
```

Implemented:

- Connected the GitHub repository to Vercel.
- Configured the frontend project using Vite.
- Configured the production API URL.
- Connected the frontend to the deployed FastAPI backend.
- Enabled automatic deployments from GitHub.

Vercel hosts the frontend and serves the application through a public URL.

### Backend Deployment – Render

<kbd>STATUS: COMPLETED</kbd>

The FastAPI backend is deployed using Render.

**Backend URL:**

https://heart-disease-prediction-project-1k3c.onrender.com/

**API Documentation:**

https://heart-disease-prediction-project-1k3c.onrender.com/docs

Configuration:

| Setting | Value |
|---|---|
| Service Type | Web Service |
| Root Directory | `backend` |
| Runtime | Python |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `python -m uvicorn app.main:app --host 0.0.0.0
