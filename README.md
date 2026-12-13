# 🌤️ Weather App | Real-Time Weather Information

A Python-based web application that provides real-time weather information for any city using the OpenWeatherMap API. Built with Streamlit, the application offers a clean & interactive interface to access essential weather details, including temperature, humidity, wind speed,weather conditions.

## 📌 Project Overview

The Weather App allows users to enter a city name & retrieve its current weather information through an API request. The application processes JSON responses & displays weather details in an organized dashboard.

## ✨ Key Features

- City-Based Search: Search for weather information by entering a city name.
- Real-Time Weather Data:Fetch current weather information using OpenWeatherMap API.
- Temperature Monitoring: Display temperature in Celsius (°C).
- Humidity Information:View current atmospheric humidity.
- Wind Speed: Monitor wind speed in meters per second (m/s).
- Weather Conditions:Display current weather conditions.
- Error Handling:Show appropriate error messages for invalid city names.
- Interactive Dashboard:Present weather information using Streamlit metrics & columns.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Interactive web interface |
| OpenWeatherMap API | Real-time weather data |
| Requests | HTTP API requests |
| Python-dotenv | Environment variable management |

## 📂 Project Structure

```text
Weather-App/
│
├── app.py              # Main application
├── .env                # API key configuration
├── .gitignore          # Ignored files
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## ⚙️ Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Weather-App
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install streamlit requests python-dotenv
```

### 4. Configure API Key

- Create an account at [OpenWeatherMap](https://openweathermap.org/api).
- Generate your API key.
- Create a `.env` file in the project root directory.

Add the following configuration:

```env
WEATHER_API_KEY=your_api_key_here
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will launch in your default web browser.

## 📊 Application Output

The dashboard displays the following information:

| Weather Parameter | Details |
|---|---|
| City & Country | Location information |
| Temperature | Current temperature in °C |
| Humidity | Relative humidity in % |
| Wind Speed | Wind speed in m/s |
| Weather Condition | Current weather status |

## Check Project Live ##
 https://weatherapp-uhdy.onrender.com
 
## 🔒 Security & Configuration

- API credentials are managed through environment variables.
- The `.env` file should never be committed to GitHub.
- Add `.env` and virtual environment folders to `.gitignore`.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python application development.
- REST API integration & HTTP requests.
- JSON data extraction & processing.
- Environment variable management.
- Building interactive dashboards using Streamlit.
- Handling API responses & invalid user inputs.

## 🔮 Future Enhancements

- 5-day weather forecasting.
- Weather icons & dynamic backgrounds.
- Search history & favorite cities.
- Interactive weather charts.
- Location-based weather detection.

