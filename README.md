# Data Dashboard

A full-stack data dashboard application that lets users upload CSV datasets, visualize them with interactive charts, and run machine learning predictions. The project combines a **React** frontend, a **Spring Boot** (Java) backend for data processing and storage, and a **Flask** (Python) backend for ML-based predictions.

## Demo

https://www.youtube.com/watch?v=EneDhDD0fGw&ab_channel=TrongNguyen

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Set Up the Spring Boot API](#2-set-up-the-spring-boot-api)
  - [3. Set Up the Flask Prediction API](#3-set-up-the-flask-prediction-api)
  - [4. Set Up the React Frontend](#4-set-up-the-react-frontend)
- [Usage](#usage)
  - [Visualizing Data](#visualizing-data)
  - [Predicting Data](#predicting-data)
- [API Reference](#api-reference)
  - [Spring Boot API (port 8080)](#spring-boot-api-port-8080)
  - [Flask API (port 8000)](#flask-api-port-8000)
- [Supported Data Categories](#supported-data-categories)
- [Screenshots](#screenshots)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- **CSV File Upload** -- Upload up to three CSV files at once for visualization, or a single file for prediction.
- **Multiple Chart Types** -- Display data as bar charts, scatter plots, or pie charts using Chart.js.
- **Category-Based Views** -- Data is organized and displayed on dedicated pages for Weather, Airline, and Gaming datasets.
- **Auto-Generated Summaries** -- Each chart comes with a textual description highlighting top values and percentages.
- **Machine Learning Predictions** -- Submit a CSV file to train a model and then enter custom inputs to receive predictions.
  - **Weather**: Linear Regression to predict temperature.
  - **Airline**: Logistic Regression to predict flight status (On Time / Delayed / Cancelled).
  - **Gaming**: Logistic Regression to predict the winner based on in-game events.
- **Model Transparency** -- After training, the app displays the regression type, coefficients, intercept, and accuracy.

## Architecture

```
┌─────────────────────┐        ┌──────────────────────────┐
│                     │  REST  │   Spring Boot API         │
│   React Frontend    │◄──────►│   (Java 17, port 8080)   │
│   (port 3000)       │        │   - CSV parsing           │
│                     │        │   - Chart data analysis    │
│   - File upload     │        │   - MongoDB persistence    │
│   - Chart rendering │        └──────────────────────────┘
│   - Prediction UI   │
│                     │        ┌──────────────────────────┐
│                     │  REST  │   Flask API               │
│                     │◄──────►│   (Python, port 8000)     │
│                     │        │   - ML model training      │
│                     │        │   - Prediction endpoints   │
└─────────────────────┘        └──────────────────────────┘
                                         │
                                         ▼
                               ┌──────────────────┐
                               │    MongoDB Atlas  │
                               └──────────────────┘
```

## Tech Stack

| Layer             | Technology                                                              |
| ----------------- | ----------------------------------------------------------------------- |
| **Frontend**      | React 18, React Router, React Bootstrap, Chart.js, Axios               |
| **Backend (Java)**| Spring Boot 3.1, Spring Data MongoDB, Lombok, Maven                    |
| **Backend (Python)**| Flask, Flask-RESTful, Flask-CORS, scikit-learn, pandas, NumPy        |
| **Database**      | MongoDB Atlas                                                           |
| **Build Tools**   | npm / Create React App, Maven Wrapper                                  |

## Project Structure

```
data-dashboard/
├── my-app/                        # React frontend
│   ├── public/                    # Static assets
│   ├── src/
│   │   ├── App.js                 # Route definitions
│   │   ├── components/
│   │   │   ├── home/              # Home page (file upload & controls)
│   │   │   ├── chart/             # Chart pages (Weather, Airline, Gaming, All)
│   │   │   │   ├── Barchart.jsx   # Reusable Chart.js wrapper
│   │   │   │   ├── Chart.jsx      # All charts view
│   │   │   │   ├── Weather.jsx    # Weather category charts
│   │   │   │   ├── Airline.jsx    # Airline category charts
│   │   │   │   ├── Gaming.jsx     # Gaming category charts
│   │   │   │   └── Description.jsx# Chart summary/description page
│   │   │   ├── prediction/        # Prediction UI & results
│   │   │   ├── context/           # React context (DataContext)
│   │   │   └── hooks/             # Custom hooks (useFetch)
│   │   └── index.js               # Entry point
│   └── package.json
│
├── API/                           # Spring Boot backend
│   ├── src/main/java/Data/API/
│   │   ├── ApiApplication.java    # Application entry point
│   │   ├── Config/
│   │   │   └── CorsConfig.java    # CORS configuration
│   │   ├── controller/
│   │   │   ├── InfoController.java          # File upload & CSV processing
│   │   │   ├── FirstChartController.java    # Chart data analysis
│   │   │   └── ChartDescriptionController.java  # Summary generation
│   │   ├── model/
│   │   │   ├── FirstChart.java              # Chart data model
│   │   │   ├── ChartDescription.java        # Description data model
│   │   │   └── Info.java                    # Info data model
│   │   └── repository/
│   │       ├── FirstChartRepository.java
│   │       └── ChartDescriptionRepository.java
│   ├── src/main/resources/
│   │   ├── application.properties # Server & MongoDB config
│   │   └── .env                   # Environment variables
│   └── pom.xml
│
├── api_flask/                     # Flask ML backend
│   └── app.py                     # Prediction API & model training
│
└── README.md
```

## Prerequisites

- **Node.js** >= 16 and **npm** >= 8
- **Java** 17 (JDK)
- **Python** >= 3.8 with **pip**
- **MongoDB Atlas** account (or a local MongoDB instance)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/TrongNguyenzzz/data-dashboard.git
cd data-dashboard
```

### 2. Set Up the Spring Boot API

1. Navigate to the `API/` directory.
2. Configure your MongoDB credentials in `src/main/resources/.env`:

   ```env
   MONGO_DATABASE="your_database_name"
   MONGO_USER="your_mongo_username"
   MONGO_PASSWORD="your_mongo_password"
   MONGO_CLUSTER="your_cluster.mongodb.net"
   ```

3. Build and run the API:

   ```bash
   cd API
   ./mvnw spring-boot:run
   ```

   The Spring Boot API will start on **http://localhost:8080**.

### 3. Set Up the Flask Prediction API

1. Navigate to the `api_flask/` directory.
2. Install Python dependencies:

   ```bash
   cd api_flask
   pip install flask flask-restful flask-cors scikit-learn pandas numpy
   ```

3. Start the Flask server:

   ```bash
   python app.py
   ```

   The Flask API will start on **http://127.0.0.1:8000**.

### 4. Set Up the React Frontend

1. Navigate to the `my-app/` directory.
2. Install dependencies and start the development server:

   ```bash
   cd my-app
   npm install
   npm start
   ```

   The React app will open on **http://localhost:3000**.

> **Note:** All three services (React, Spring Boot, and Flask) must be running simultaneously for full functionality.

## Usage

### Visualizing Data

1. Open the app at `http://localhost:3000`.
2. Upload one or more CSV files (up to 3) using the file input.
3. Select the data categories from the dropdown (Airline, Weather, Gaming).
4. Choose a plot type (bar, scatter, or pie).
5. Click **Process** to send the data to the Spring Boot API.
6. Click **My Chart** to view the generated visualizations.
7. Each chart includes a **Brief Description** link that shows a summary with top values and percentages.

> **Note:** CSV files must not contain commas within any cell values.

### Predicting Data

1. Upload a single CSV file and select its category.
2. Click **Prediction** to send the file to the Flask API for model training.
3. Click **My Model** to view the trained model's details (type, coefficients, accuracy).
4. Enter your own input values in the prediction form and click **Process** to get a prediction.

## API Reference

### Spring Boot API (port 8080)

| Method   | Endpoint                           | Description                                    |
| -------- | ---------------------------------- | ---------------------------------------------- |
| `POST`   | `/info/{categories}/{plotType}`    | Upload CSV files and process chart data         |
| `GET`    | `/info/firstChart`                 | Retrieve all processed chart data               |
| `DELETE` | `/info/firstChart`                 | Clear all chart data and descriptions           |
| `GET`    | `/description`                     | Retrieve all chart descriptions                 |
| `GET`    | `/description/{category}`          | Retrieve description for a specific category    |

### Flask API (port 8000)

| Method   | Endpoint                                                                       | Description                                  |
| -------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| `POST`   | `/predict/{command}`                                                           | Upload CSV and train the ML model             |
| `GET`    | `/`                                                                            | Get model info (type, coefficients, accuracy) |
| `GET`    | `/predict/result/weather/{temp}/{humid}/{bearing}/{speed}/{visibility}`         | Predict temperature (Linear Regression)       |
| `GET`    | `/predict/result/airline/{countryCode}/{continent}/{arrival}/{month}`           | Predict flight status (Logistic Regression)   |
| `GET`    | `/predict/result/gaming/{blood}/{tower}/{inhibi}/{baron}/{dragon}/{rift}`       | Predict game winner (Logistic Regression)     |

## Supported Data Categories

| Category    | Visualization Keywords                                             | Prediction Target   | ML Model              |
| ----------- | ------------------------------------------------------------------ | ------------------- | --------------------- |
| **Weather** | Type, Temperature, Humidity, Wind Speed, Visibility, Pressure      | Temperature         | Linear Regression     |
| **Airline** | Country, Departure, Airport, Flight, Continent                     | Flight Status       | Logistic Regression   |
| **Gaming**  | Champion, Winner, Ban                                              | Winner              | Logistic Regression   |

## Screenshots

### Home Page -- File Upload
![Home Page](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/029e8f8c-32ae-4e60-b1dc-49007555a2da)

### Data Visualization
![Chart View](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0809ece3-6bfe-4ba1-9dec-eeb4a1eda887)

![Scatter Plot](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/4f737bad-348d-40c6-a365-e10a550ccfad)

### Chart Description / Summary
![Description](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0df031c6-87db-4c34-81e6-267289465f79)

### Prediction Model Details
![Prediction Model](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/fc1d7bb8-9e45-4c92-aad5-68a7e8563e83)

### Prediction Results
![Prediction Results](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/1551263b-b261-461a-89d1-500969aa6ab1)

## Disclaimer

The prediction feature is model-based and is **not 100% accurate**. Please do not use predictions from this application for any betting or critical decision-making purposes.

## License

This project is for educational and demonstration purposes.
