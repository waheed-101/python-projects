# 🌤️ Weather App

A simple desktop weather application built with Python and PyQt5 that fetches real-time weather data using the OpenWeatherMap API.

## Features

- Search weather by city name
- Displays temperature in Celsius
- Shows a weather emoji and description
- Handles common HTTP and network errors gracefully

## Requirements

- Python 3.10+
- PyQt5
- requests

Install dependencies:

```bash
pip install PyQt5 requests
```

## Setup

1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
2. Open `main.py` and replace the placeholder with your key:

```python
api_key = "your_api_key_here"
```

3. Run the app:

```bash
python main.py
```

## Usage

1. Type a city name in the input field.
2. Click **Get Weather**.
3. The app displays the current temperature, a weather emoji, and a short description.

## Project Structure

```
main.py       # Main application file (UI + API logic)
README.md     # This file
```

## Error Handling

The app handles the following gracefully:

- Invalid city name (404)
- Invalid API key (401)
- No internet connection
- Request timeouts
- Server-side errors (500, 502, 503, 504)

## License

This project is open-source and free to use.
