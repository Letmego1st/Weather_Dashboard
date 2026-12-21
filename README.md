# Weather Dashboard

Search any city for current conditions and a 5-day forecast outlook, with saved search history in the browser.

**Live demo:** https://letmego1st.github.io/Weather_Dashboard/

## Enhanced version

This branch rebuilds the dashboard as a modern, mobile-first weather app in a single self-contained `index.html` (inline CSS/JS, no jQuery, Bootstrap, or Moment):

- City search with live suggestions, plus a geolocation button
- Current conditions: temperature, feels-like, humidity, wind, UV index, pressure, sunrise/sunset
- Next-24-hours forecast strip and 7-day forecast with temperature-range bars
- °F/°C toggle and saved search history (localStorage)
- Dynamic gradient background that changes with conditions and time of day, glassmorphism cards, accessible labels/focus states, and Add-to-Home-Screen support for iPhone

Weather data comes from the keyless [Open-Meteo](https://open-meteo.com/) geocoding and forecast APIs, so no API key is embedded in the client code. The previous `script.js` (which contained a hard-coded OpenWeather key) is replaced with a stub; that old key still exists in git history and should be rotated/revoked in the OpenWeather dashboard. `style.css` is no longer referenced.

## Tech

HTML, CSS, and vanilla JavaScript · Open-Meteo APIs · localStorage
