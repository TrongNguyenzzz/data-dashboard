# Data Dashboard

A full-stack data dashboard application for visualizing CSV data through interactive charts and making predictions using machine learning models. Upload your datasets, choose your visualization style, and explore predictive analytics -- all from a single web interface.

## Demo

[Watch the demo on YouTube](https://www.youtube.com/watch?v=EneDhDD0fGw&ab_channel=TrongNguyen)

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Backend API (Spring Boot)](#1-backend-api-spring-boot)
  - [2. Flask ML API](#2-flask-ml-api)
  - [3. Frontend (React)](#3-frontend-react)
- [Usage](#usage)
  - [Data Visualization](#data-visualization)
  - [Data Prediction](#data-prediction)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
  - [Spring Boot API (port 8080)](#spring-boot-api-port-8080)
  - [Flask ML API (port 8000)](#flask-ml-api-port-8000)
- [Supported Data Categories](#supported-data-categories)
- [Screenshots](#screenshots)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- **Multi-file CSV Upload** -- Upload up to 3 CSV files at once for visualization
- **Interactive Chart Types** -- Choose from bar plots, scatter plots, and pie charts
- **Category-based Organization** -- Data is automatically organized into separate pages by category (Weather, Airline, Gaming)
- **Data Summaries** -- View statistical summaries and descriptions of your datasets
- **ML-powered Predictions** -- Train machine learning models on your data and make predictions with custom inputs
- **Linear & Logistic Regression** -- Automatic model selection based on data type (Linear Regression for weather, Logistic Regression for airline and gaming)
- **Model Transparency** -- View model coefficients, intercept values, regression type, and accuracy metrics

## Architecture

The application follows a three-tier architecture:

```
+-------------------+       +------------------------+       +---------------------+
|                   |       |                        |       |                     |
|   React Frontend  | <---> |  Spring Boot API        | <---> |  MongoDB Database   |
|   (port 3000)     |       |  (port 8080)           |       |                     |
|                   |       +------------------------+       +---------------------+
|                   |
|                   | <---> +------------------------+
|                   |       |                        |
+-------------------+       |  Flask ML API          |
                            |  (port 8000)           |
                            |                        |
                            +------------------------+
```

- **React Frontend** -- Handles user interaction, file uploads, chart rendering, and prediction input forms
- **Spring Boot API** -- Processes CSV files, stores chart data in MongoDB, and serves chart data to the frontend
- **Flask ML API** -- Trains machine learning models on uploaded data and serves prediction results
- **MongoDB** -- Persists chart and description data

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| React Router v6 | Client-side routing |
| Chart.js | Chart rendering |
| Axios | HTTP requests |
| React Bootstrap | UI components |
| React Toastify | Toast notifications |
| React Datalist Input | Plot type selection |
| React Multiple Select Dropdown | Category selection |

### Backend (Spring Boot)
| Technology | Purpose |
|---|---|
| Spring Boot 3.1.3 | REST API framework |
| Spring Data MongoDB | Database access |
| Lombok | Boilerplate reduction |
| Java 17 | Runtime |
| Maven | Build tool |

### Backend (Flask)
| Technology | Purpose |
|---|---|
| Flask | REST API framework |
| Flask-RESTful | REST resource management |
| Flask-CORS | Cross-origin support |
| scikit-learn | Machine learning (Linear & Logistic Regression) |
| pandas | Data manipulation |
| NumPy | Numerical computing |

## Prerequisites

Before running the application, make sure you have the following installed:

- **Node.js** (v16 or higher) and **npm**
- **Java 17** (JDK)
- **Maven** (for building the Spring Boot API)
- **Python 3.8+** and **pip**
- **MongoDB** instance (local or cloud via MongoDB Atlas)

## Getting Started

Clone the repository:

```bash
git clone https://github.com/TrongNguyenzzz/data-dashboard.git
cd data-dashboard
```

You need to run **all three services** simultaneously for the application to work.

### 1. Backend API (Spring Boot)

1. Navigate to the API directory:

   ```bash
   cd API
   ```

2. Create a `.env` file in the `API` directory with your MongoDB credentials:

   ```env
   MONGO_DATABASE=your_database_name
   MONGO_USER=your_username
   MONGO_PASSWORD=your_password
   MONGO_CLUSTER=your_cluster_url
   ```

3. Build and run:

   ```bash
   ./mvnw spring-boot:run
   ```

   The Spring Boot API will start on **http://localhost:8080**.

### 2. Flask ML API

1. Navigate to the Flask API directory:

   ```bash
   cd api_flask
   ```

2. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate   # On macOS/Linux
   venv\Scripts\activate      # On Windows
   ```

3. Install dependencies:

   ```bash
   pip install flask flask-restful flask-cors scikit-learn pandas numpy
   ```

4. Run the Flask server:

   ```bash
   python app.py
   ```

   The Flask ML API will start on **http://127.0.0.1:8000**.

### 3. Frontend (React)

1. Navigate to the frontend directory:

   ```bash
   cd my-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm start
   ```

   The React app will open in your browser at **http://localhost:3000**.

## Usage

### Data Visualization

1. Open the application at **http://localhost:3000**
2. Upload one or more CSV files (up to 3) using the file input
3. Select the category of your data (Weather, Airline, or Gaming)
4. Choose a plot type (bar, scatter, or pie)
5. Click **Process** to send the data to the backend
6. Click **My Chart** to navigate to the visualization page
7. Browse charts organized by category and view data summaries

> **Note:** Please only upload CSV files without any commas within individual data entries.

### Data Prediction

1. Open the application at **http://localhost:3000**
2. Upload a single CSV file
3. Select the data category
4. Click **Prediction** to train a model on your data
5. Click **My Model** to navigate to the prediction page
6. View model details (type, coefficients, accuracy)
7. Enter your own input values and click **Process** to get a prediction

## Project Structure

```
data-dashboard/
|-- API/                              # Spring Boot backend API
|   |-- src/
|   |   |-- main/
|   |   |   |-- java/Data/API/
|   |   |   |   |-- ApiApplication.java          # Application entry point
|   |   |   |   |-- Config/
|   |   |   |   |   |-- CorsConfig.java          # CORS configuration
|   |   |   |   |-- controller/
|   |   |   |   |   |-- InfoController.java      # File upload & CSV processing
|   |   |   |   |   |-- FirstChartController.java # Chart data management
|   |   |   |   |   |-- ChartDescriptionController.java # Chart descriptions
|   |   |   |   |-- model/
|   |   |   |   |   |-- Info.java                # Data model
|   |   |   |   |   |-- FirstChart.java          # Chart data model
|   |   |   |   |   |-- ChartDescription.java   # Description model
|   |   |   |   |-- repository/
|   |   |   |       |-- InfoRepository.java      # MongoDB repository
|   |   |   |       |-- FirstChartRepository.java
|   |   |   |       |-- ChartDescriptionRepository.java
|   |   |   |-- resources/
|   |   |       |-- application.properties       # App configuration
|   |   |-- test/                                # Test files
|   |-- pom.xml                                  # Maven configuration
|   |-- mvnw, mvnw.cmd                           # Maven wrapper scripts
|
|-- api_flask/                        # Flask ML prediction API
|   |-- app.py                        # ML model training & prediction endpoints
|
|-- my-app/                           # React frontend application
|   |-- public/                       # Static assets
|   |-- src/
|   |   |-- App.js                    # Main app with route definitions
|   |   |-- App.css                   # Global styles
|   |   |-- index.js                  # React entry point
|   |   |-- components/
|   |   |   |-- home/
|   |   |   |   |-- Home.jsx          # Landing page with file upload
|   |   |   |   |-- home.css
|   |   |   |-- chart/
|   |   |   |   |-- Chart.jsx         # Main chart display page
|   |   |   |   |-- Barchart.jsx      # Chart rendering component
|   |   |   |   |-- Weather.jsx       # Weather category page
|   |   |   |   |-- Airline.jsx       # Airline category page
|   |   |   |   |-- Gaming.jsx        # Gaming category page
|   |   |   |   |-- Description.jsx   # Data summary component
|   |   |   |   |-- chart.css
|   |   |   |   |-- description.css
|   |   |   |-- prediction/
|   |   |   |   |-- prediction.jsx    # Prediction page with model info
|   |   |   |   |-- Result.jsx        # Prediction result component
|   |   |   |   |-- prediction.css
|   |   |   |-- context/
|   |   |   |   |-- DataContext.jsx    # React context for shared state
|   |   |   |-- hooks/
|   |   |       |-- useFetch.js       # Custom data fetching hook
|   |-- package.json                  # Node.js dependencies
```

## API Reference

### Spring Boot API (port 8080)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/info/{command}/{plot}` | Upload CSV files for visualization. `command` = comma-separated categories, `plot` = chart type |
| `GET` | `/info/firstChart` | Retrieve all stored chart data |
| `DELETE` | `/info/firstChart` | Clear all chart and description data |

### Flask ML API (port 8000)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/predict/{command}` | Upload a CSV file and train a prediction model (`weather`, `airline`, or `gaming`) |
| `GET` | `/` | Get trained model information (type, coefficients, accuracy) |
| `GET` | `/predict/result/weather/{temp}/{humid}/{bearing}/{speed}/{visibility}` | Predict temperature from weather features |
| `GET` | `/predict/result/airline/{countryCode}/{continent}/{arrival}/{month}` | Predict flight status from airline features |
| `GET` | `/predict/result/gaming/{blood}/{tower}/{inhibi}/{baron}/{drag}/{rift}` | Predict game winner from gaming features |

## Supported Data Categories

### Weather
- **Model:** Linear Regression
- **Predictors:** Humidity, Wind Speed, Wind Bearing (degrees), Visibility (km)
- **Target:** Temperature
- **Accuracy Metric:** R-squared (R2) score

### Airline
- **Model:** Logistic Regression
- **Predictors:** Airport Country Code, Continent, Arrival Airport, Month
- **Target:** Flight Status (On Time / Delayed / Cancelled)
- **Accuracy Metric:** Classification accuracy

### Gaming
- **Model:** Logistic Regression
- **Predictors:** First Blood, First Tower, First Inhibitor, First Baron, First Dragon, First Rift Herald
- **Target:** Winner
- **Accuracy Metric:** Classification accuracy

## Screenshots

### Home Page -- File Upload
![Home page](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/029e8f8c-32ae-4e60-b1dc-49007555a2da)

### Chart Visualization
![Chart visualization](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0809ece3-6bfe-4ba1-9dec-eeb4a1eda887)

![Chart view](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/4f737bad-348d-40c6-a365-e10a550ccfad)

### Data Summary
![Data summary](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0df031c6-87db-4c34-81e6-267289465f79)

### Prediction Model
![Prediction model](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/fc1d7bb8-9e45-4c92-aad5-68a7e8563e83)

![Prediction result](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/1551263b-b261-461a-89d1-500969aa6ab1)

## Disclaimer

The prediction feature is model-based and is **not 100% accurate**. Please do not use this for any betting or critical decision-making purposes.

## License

This project is for educational and demonstration purposes.
