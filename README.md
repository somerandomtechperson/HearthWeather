# HearthWeather

A cozy, customizable weather app inspired by the clarity of Apple Weather and Google Weather. It runs in a modern browser and can be installed as a Progressive Web App (PWA).

## Features

- A redesigned, animated current-conditions experience with live local time, quick weather stats, and a daily outlook summary
- Live current conditions and a 24-hour forecast
- 10-day outlook, precipitation chance, and hourly weather trends
- Detailed conditions including feels-like temperature, humidity, wind, gusts, UV, visibility, pressure, dew point, and cloud cover
- Air quality, pollen estimates, sunrise/sunset, moon phase, weather alerts, and interactive maps
- Simple and advanced weather-information modes
- Light, dark, midnight, ocean, sunset, aurora, Christmas, Halloween, spring, and summer themes
- Custom background, accent, and hero colors
- Responsive mobile layout with app-style bottom navigation
- Saved locations, movable dashboard cards, and configurable widgets
- Calendar-aware New Year, Halloween, and Christmas themes that switch automatically, then restore your everyday theme
- Layered, weather-aware animated scenes for sunshine, clouds, rain, snow, storms, and clear nights, with reduced-motion support
- Polished hourly timeline, 10-day temperature bars, animated forecast chart, dynamic sunrise/sunset markers, and an air-quality scale
- Cross-platform installable PWA for Android, Samsung Internet, Chrome, Edge, and iPhone/iPad Safari, with device-specific install guidance
- Native app-style display, platform icons, safe-area support, and versioned offline app-shell caching
- No API keys required

## Install it

Serve the app over HTTPS. Open it in a supported browser and use the **Install** button when it appears, or the browser's own install option. On iPhone or iPad, open the HTTPS app in Safari, tap Share → Add to Home Screen, enable Open as Web App when available, then tap Add. Android and Samsung Internet provide their own install or Add to Home screen menu actions when the browser recognizes the PWA.

The service worker provides an offline app shell; live forecasts, geocoding, maps, alerts, and air-quality data still need an internet connection.

## Run it

Open [hearth_weather.html](./hearth_weather.html) in a modern browser for normal web use. PWA installation and service-worker features require HTTPS (or localhost during development). The root index.html redirects to the app page.

## Data and services

- Forecasts and geocoding: [Open-Meteo](https://open-meteo.com/)
- Interactive map: [Leaflet](https://leafletjs.com/) and Esri map tiles
- Precipitation radar: [RainViewer](https://www.rainviewer.com/)
- US weather alerts: [National Weather Service](https://www.weather.gov/)

Live weather, geocoding, maps, air quality, and alerts require an internet connection. Some services and alerts may vary by region. Saved preferences and locations stay in browser storage.
