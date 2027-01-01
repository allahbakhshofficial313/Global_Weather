# 🌍 Global Weather App

Search cities around the world and check current weather in a clean, responsive web interface. Global Weather App uses the OpenWeather API to show current conditions, with live city suggestions to help you find a location.

## ✨ Features

- **Global city search** — Find a city and retrieve its current weather.
- **Live suggestions** — See matching city names while typing.
- **Current conditions** — View the weather description and temperature in Celsius.
- **Weather icons** — See an emoji that reflects the reported weather.
- **At-a-glance details** — Check humidity and wind speed in meters per second.
- **Helpful errors** — Get feedback when a city is unavailable, the API key is invalid, or a network request fails.
- **Responsive interface** — Use the app across different screen sizes.

## 🧰 Built with

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![OpenWeather](https://img.shields.io/badge/API-OpenWeather-orange)](https://openweathermap.org/api)

## 🚀 Getting started

1. Clone or download this repository:

   ```bash
   git clone https://github.com/allahbakhshofficial313/Global_Weather.git
   cd Global_Weather
   ```

   This repository snapshot currently contains the README only. The app source files described below are needed before you can run the app.

2. Obtain an API key from [OpenWeather](https://openweathermap.org/api).
3. Configure the key in the app's local JavaScript configuration, following the placeholder or instructions in the source. Do not commit the key or share it publicly. If a key has been exposed, revoke it and create a replacement.
4. Open `index.html` in a browser and search for a city.

> **API key note:** A key used directly by a browser-based app can be seen by its users, even if it is kept out of Git. Restrict the key in your OpenWeather account and usage settings. A backend proxy is needed to keep the key genuinely private; that is a potential future enhancement, not a feature described here.

## 🗂️ Expected project structure

The app's core files are intended to be organized as follows:

```text
global-weather-app/
├── index.html    # App page and interface
├── README.md     # Project documentation
└── .gitignore    # Excludes local-only files
```

## 🔄 How it works

1. Enter a city name and choose a live suggestion, or submit the search.
2. The app uses the OpenWeather Geocoding API to look up the city's coordinates.
3. It requests current conditions from the OpenWeather Current Weather API using those coordinates.
4. The interface displays the temperature, conditions, weather emoji, humidity, and wind speed.

## 🔮 Possible future improvements

These are ideas for future work, not features currently described as implemented:

- Five-day forecast
- Weather for the user's current location
- Celsius/Fahrenheit conversion
- Sunrise and sunset times
- Weather-based backgrounds
- Additional weather statistics
- Accessibility improvements
- Backend-based API key management

## 👨‍💻 Developer

**Allah Bakhsh** · Frontend Web Development

Built with HTML, CSS, JavaScript, and the OpenWeather API.
