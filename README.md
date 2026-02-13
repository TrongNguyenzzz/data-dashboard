# Data Dashboard

A full-stack data dashboard application that allows users to upload CSV datasets, visualize them with interactive charts, and run machine learning predictions. The project supports three data categories -- **Weather**, **Airline**, and **Gaming** -- and offers bar, scatter, and pie chart visualizations alongside linear and logistic regression models.

## Demo

[Watch the demo on YouTube](https://www.youtube.com/watch?v=EneDhDD0fGw&ab_channel=TrongNguyen)

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Set Up the Spring Boot API](#2-set-up-the-spring-boot-api)
  - [3. Set Up the Flask ML API](#3-set-up-the-flask-ml-api)
  - [4. Set Up the React Frontend](#4-set-up-the-react-frontend)
- [Usage](#usage)
  - [Visualizing Data](#visualizing-data)
  - [Predicting Data](#predicting-data)
- [API Endpoints](#api-endpoints)
  - [Spring Boot API (port 8080)](#spring-boot-api-port-8080)
  - [Flask ML API (port 8000)](#flask-ml-api-port-8000)
- [Screenshots](#screenshots)
- [Supported Data Categories](#supported-data-categories)
- [Environment Variables](#environment-variables)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- **Multi-file Upload** -- Upload up to three CSV files at once for batch visualization.
- **Interactive Charts** -- Choose from bar plots, scatter plots, and pie charts to display your data.
- **Category-aware Parsing** -- Automatically extracts relevant columns based on the selected category (Weather, Airline, or Gaming).
- **Machine Learning Predictions** -- Train regression models on uploaded data and predict outcomes with custom inputs.
- **Model Insights** -- View model coefficients, intercepts, regression type, and accuracy metrics.
- **Data Summaries** -- Per-category description pages that summarize chart data and statistics.
- **Multi-threaded Processing** -- The Spring Boot backend processes multiple files concurrently using threads.

## Architecture

The application follows a three-tier architecture:

```
+-------------------+       +------------------------+       +---------------------+
|                   |       |                        |       |                     |
|   React Frontend  | <---> |  Spring Boot API        | <---> |     MongoDB         |
|   (port 3000)     |       |  (port 8080)           |       |   (Atlas Cloud)     |
|                   |       |                        |       |                     |
+-------------------+       +------------------------+       +---------------------+
        |
        |           +------------------------+
        +---------> |  Flask ML API          |
                    |  (port 8000)           |
                    +------------------------+
```

- **React Frontend** -- Handles the user interface, file uploads, chart rendering, and prediction input forms.
- **Spring Boot API** -- Receives CSV files, parses them, analyzes the data, and stores chart data in MongoDB.
- **Flask ML API** -- Trains machine learning models (Linear/Logistic Regression) on uploaded data and serves prediction endpoints.
- **MongoDB (Atlas)** -- Stores processed chart data and descriptions.

## Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| React Router DOM 6 | Client-side routing |
| Chart.js 4 | Chart rendering |
| Axios | HTTP client |
| React Bootstrap 2 | UI components |
| React Toastify | Toast notifications |
| Redux | State management |

### Backend -- Spring Boot API
| Technology | Purpose |
|---|---|
| Java 17 | Language runtime |
| Spring Boot 3.1.3 | Application framework |
| Spring Data MongoDB | Database access |
| Lombok | Boilerplate reduction |
| Spring Dotenv | Environment variable management |

### Backend -- Flask ML API
| Technology | Purpose |
|---|---|
| Python 3 | Language runtime |
| Flask | Web framework |
| Flask-RESTful | REST API utilities |
| scikit-learn | Machine learning (Linear & Logistic Regression) |
| pandas | Data manipulation |
| NumPy | Numerical computing |

### Database
| Technology | Purpose |
|---|---|
| MongoDB Atlas | Cloud-hosted NoSQL database |

## Project Structure

```
data-dashboard/
├── API/                            # Spring Boot backend
│   ├── pom.xml                     # Maven configuration
│   ├── src/
│   │   └── main/
│   │       ├── java/Data/API/
│   │       │   ├── ApiApplication.java        # Application entry point
│   │       │   ├── Config/
│   │       │   │   └── CorsConfig.java        # CORS configuration
│   │       │   ├── controller/
│   │       │   │   ├── InfoController.java    # File upload & processing
│   │       │   │   ├── FirstChartController.java  # Chart analysis
│   │       │   │   └── ChartDescriptionController.java  # Chart descriptions
│   │       │   ├── model/
│   │       │   │   ├── Info.java              # Data model
│   │       │   │   ├── FirstChart.java        # Chart data model
│   │       │   │   └── ChartDescription.java  # Chart description model
│   │       │   └── repository/
│   │       │       ├── InfoRepository.java
│   │       │       ├── FirstChartRepository.java
│   │       │       └── ChartDescriptionRepository.java
│   │       └── resources/
│   │           └── application.properties     # App configuration
│   └── .gitignore
├── api_flask/                      # Flask ML backend
│   └── app.py                      # Prediction API with ML models
├── my-app/                         # React frontend
│   ├── package.json
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── App.js                  # Main app with routing
│       ├── App.css
│       ├── index.js                # Entry point
│       └── components/
│           ├── home/
│           │   ├── Home.jsx        # Home page with file upload
│           │   └── home.css
│           ├── chart/
│           │   ├── Chart.jsx       # Main chart page
│           │   ├── Barchart.jsx    # Bar chart component
│           │   ├── Weather.jsx     # Weather chart page
│           │   ├── Airline.jsx     # Airline chart page
│           │   ├── Gaming.jsx      # Gaming chart page
│           │   ├── Description.jsx # Data description page
│           │   ├── chart.css
│           │   └── description.css
│           ├── prediction/
│           │   ├── prediction.jsx  # Prediction input page
│           │   ├── Result.jsx      # Prediction results
│           │   └── prediction.css
│           ├── context/
│           │   └── DataContext.jsx  # React context for shared state
│           └── hooks/
│               └── useFetch.js     # Custom data-fetching hook
└── README.md
```

## Prerequisites

- **Node.js** (v16 or higher) and **npm**
- **Java 17** (JDK)
- **Maven** (or use the included Maven Wrapper `mvnw`)
- **Python 3.8+** and **pip**
- **MongoDB Atlas** account (or a local MongoDB instance)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/TrongNguyenzzz/data-dashboard.git
cd data-dashboard
```

### 2. Set Up the Spring Boot API

1. Navigate to the API directory:

   ```bash
   cd API
   ```

2. Create a `.env` file in the `API/` directory with your MongoDB credentials:

   ```env
   MONGO_DATABASE=your_database_name
   MONGO_USER=your_mongo_username
   MONGO_PASSWORD=your_mongo_password
   MONGO_CLUSTER=your_cluster_url
   ```

3. Build and run the Spring Boot application:

   ```bash
   ./mvnw spring-boot:run
   ```

   The API will start on **http://localhost:8080**.

### 3. Set Up the Flask ML API

1. Navigate to the Flask API directory:

   ```bash
   cd api_flask
   ```

2. (Recommended) Create and activate a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install the required Python packages:

   ```bash
   pip install flask flask-restful flask-cors scikit-learn pandas numpy
   ```

4. Run the Flask server:

   ```bash
   python app.py
   ```

   The ML API will start on **http://localhost:8000**.

### 4. Set Up the React Frontend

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

   The app will open in your browser at **http://localhost:3000**.

> **Important:** All three services (React frontend, Spring Boot API, and Flask ML API) must be running simultaneously for the application to work correctly.

## Usage

### Visualizing Data

1. Open the app at `http://localhost:3000`.
2. Upload one or more CSV files using the file input (up to 3 files).
3. Select the data category from the dropdown: **Airline**, **Weather**, or **Gaming**.
4. Choose the chart type: **bar**, **scatter**, or **pie**.
5. Click the **Process** button.
6. Once processing is complete, click **My Chart** to view the visualizations.
7. Navigate to individual category pages to see category-specific charts and data summaries.

### Predicting Data

1. Upload a single CSV file with relevant data for the chosen category.
2. Select the category from the dropdown.
3. Click the **Prediction** button.
4. Click **My Model** to view model information (coefficients, regression type, accuracy).
5. Enter custom input values on the prediction page to get predicted outcomes.

## API Endpoints

### Spring Boot API (port 8080)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/info/{command}/{plot}` | Upload CSV files for processing. `command` is a comma-separated list of categories; `plot` is the chart type. |
| `GET` | `/info/firstChart` | Retrieve all processed chart data. |
| `DELETE` | `/info/firstChart` | Delete all chart data and descriptions. |

### Flask ML API (port 8000)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/predict/{category}` | Upload a CSV file to train a prediction model for the given category (`weather`, `airline`, or `gaming`). |
| `GET` | `/` | Retrieve model information (coefficients, type, accuracy). |
| `GET` | `/predict/result/weather/{apprentTemp}/{humid}/{windBearing}/{windSpeed}/{visibility}` | Predict temperature based on weather inputs. |
| `GET` | `/predict/result/airline/{countryCode}/{continent}/{arrival}/{month}` | Predict flight status based on airline inputs. |
| `GET` | `/predict/result/gaming/{firstBlood}/{firstTower}/{firstInhibi}/{firstBaron}/{firstDrag}/{firstRift}` | Predict game winner based on gaming inputs. |

## Screenshots

### Home Page -- File Upload
![Home Page](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/029e8f8c-32ae-4e60-b1dc-49007555a2da)

### Data Visualization
![Charts](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0809ece3-6bfe-4ba1-9dec-eeb4a1eda887)

![Weather Charts](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/4f737bad-348d-40c6-a365-e10a550ccfad)

### Data Summary
![Data Summary](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/0df031c6-87db-4c34-81e6-267289465f79)

### Prediction Model
![Prediction Model](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/fc1d7bb8-9e45-4c92-aad5-68a7e8563e83)

![Prediction Results](https://github.com/TrongNguyenzzz/data-dashboard/assets/89328535/1551263b-b261-461a-89d1-500969aa6ab1)

## Supported Data Categories

### Weather
- **Visualization columns:** Temperature, Humidity, Wind Speed, Wind Bearing (Degrees), Visibility
- **Prediction model:** Linear Regression
- **Target variable:** Temperature
- **Input features:** Apparent Temperature, Humidity, Wind Bearing, Wind Speed, Visibility

### Airline
- **Visualization columns:** Country, Departure Date, Airport Name, Flight Status, Continent
- **Prediction model:** Logistic Regression
- **Target variable:** Flight Status (On Time / Delayed / Cancelled)
- **Input features:** Country Code, Continent, Arrival Airport, Month

### Gaming
- **Visualization columns:** Champion, Winner, Ban
- **Prediction model:** Logistic Regression
- **Target variable:** Winner
- **Input features:** First Blood, First Tower, First Inhibitor, First Baron, First Dragon, First Rift Herald

## Environment Variables

The Spring Boot API requires the following environment variables (configured via a `.env` file in the `API/` directory):

| Variable | Description |
|---|---|
| `MONGO_DATABASE` | Name of the MongoDB database |
| `MONGO_USER` | MongoDB username |
| `MONGO_PASSWORD` | MongoDB password |
| `MONGO_CLUSTER` | MongoDB Atlas cluster URL |

## Disclaimer

The prediction feature is model-based and is **not 100% accurate**. Please do not use it for any betting or decision-making purposes. It is intended for educational and demonstration use only.

## License

This project is open source. Please check with the repository owner for specific licensing terms.
