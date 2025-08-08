# Weather Forecast Web Application

## Overview

This is a modern, responsive Weather Forecast web application built using **HTML**, **CSS**, and **JavaScript**. It fetches weather data from the free [Open-Meteo API](https://open-meteo.com/) and dynamically displays:

- Current temperature and weather conditions for any city.
- A 5-day temperature forecast.
- Cinematic, high-definition background images that change based on the current weather condition.
- A beautiful glassmorphism UI design with smooth animations.
- Responsive layout optimized for desktop and mobile devices.
- Clear error messages for invalid or empty city inputs.

## Features

- **Dynamic Backgrounds:** Background images update automatically to match the weather condition using high-quality Unsplash photos.
- **Glassmorphism Design:** Frosted glass effect with blur and transparency for a modern look.
- **Responsive UI:** Works well on all screen sizes, including mobile phones and tablets.
- **Error Handling:** Friendly messages for invalid city names or empty inputs.
- **No API Key Required:** Uses Open-Meteo’s free APIs with no authentication needed.
- **Smooth Animations:** Fade-in and pop animations for UI elements enhance user experience.
- **Easy to Use:** Simply enter a city name and get instant weather info.

## Files Included

- `index.html` — The main HTML page containing the structure and form.
- `style.css` — The CSS file implementing glassmorphism, typography, responsiveness, and animations.
- `script.js` — JavaScript file handling API requests, data processing, and dynamic UI updates.

## Setup Instructions

1. **Download or clone the repository** containing the three files: `index.html`, `style.css`, and `script.js`.

2. **Open `index.html` in any modern web browser** (Chrome, Firefox, Edge, Safari).

3. **Enter a city name** in the input box and click **Get Weather**.

4. The app will display the current weather and 5-day forecast with a matching cinematic background.

## How It Works

- On form submission, the app uses the **Open-Meteo Geocoding API** to convert the city name into latitude and longitude.
- It then fetches hourly temperature and weather condition codes from the **Open-Meteo Forecast API**.
- The app finds the closest hour to the current time and displays the temperature and weather icon.
- Background images change dynamically based on the weather code.
- The 5-day forecast shows average daily temperatures with temperature-based icons.
- If the city is invalid or the input is empty, the app shows an error message and resets the background.

## Dependencies

- No external dependencies or build tools required.
- Uses Google Fonts (Poppins and Roboto) via CSS import for typography.
- Internet connection required to fetch weather data and background images.

## Customization

- **Background Images:** Modify the `weatherBackgrounds` object in `script.js` to change background URLs.
- **Fonts:** Change fonts by editing the Google Fonts import in `style.css`.
- **Styling:** Adjust colors, blur intensity, or animations in `style.css`.
- **Additional Data:** Extend `script.js` to show humidity, wind speed, or other weather parameters from Open-Meteo.

## Troubleshooting

- Ensure you have a stable internet connection.
- If no weather data appears, verify the city name spelling.
- Clear browser cache if you face styling or script issues.
- Use modern browsers that support `fetch` API and CSS `backdrop-filter`.

## License

This project uses free APIs and royalty-free images from Unsplash. You may use and modify the code freely for personal or commercial projects.

## Contact

For questions or improvements, feel free to reach out or open an issue in the repository.

Enjoy your beautiful, cinematic weather app! ☀️🌧️❄️

If you want, I can also help you create a GitHub repository or package this as a zip file for easy sharing.
