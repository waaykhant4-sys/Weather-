# Pa'O Weather

A mobile-first weather Progressive Web App (PWA), designed around the original Pa'O Weather interface.

## Project principles

- Preserve the original visual baseline and existing core experience.
- Keep the app usable on mobile browsers and installable as a PWA.
- Clearly distinguish live data from cached/offline data.
- Never present unavailable measurements as real values.
- Treat farm outlook as general weather context, not professional agronomy advice.

## Features

- Current conditions, apparent temperature, humidity and wind.
- Hourly forecast beginning at the current local hour.
- Seven-day forecast, precipitation probability, sunrise/sunset and daily UV index.
- Optional air-quality information (European AQI and PM2.5) when the provider returns it.
- City search, quick-access Myanmar/Thailand locations and GPS.
- Saved cities stored on the device.
- Windy weather map centered on the selected coordinates.
- Last successful forecast retained locally for offline viewing.
- Installable PWA shell with versioned service-worker caching.

## Data providers

- Weather and geocoding: [Open-Meteo](https://open-meteo.com/)
- Air quality: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- Weather map: [Windy](https://www.windy.com/)

External data availability, forecast coverage and provider terms may change. The app does not guarantee emergency alerts. Always consult official local warnings for severe weather.

## Run locally

Serve this folder over HTTPS or localhost. Opening `index.html` directly as a file will not enable service workers or GPS reliably.

## Deploy with GitHub Pages

1. Open repository **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then save.
4. Wait for the Pages workflow to complete.
5. Open the published Pages URL in Safari. Use **Share → Add to Home Screen** to install.

## Baseline protection and development

The original published baseline is preserved in branch `baseline-2026-12-27`.
Professional improvements are developed separately in `professional-v1` and should be merged into `main` only after review and device testing.

## Important limitations

- Offline mode displays the last successfully saved forecast; it is not live weather.
- GPS requires user permission and a secure context (HTTPS).
- Air-quality fields may be unavailable for some coordinates or times.
- Windy map tiles require an internet connection.
- Pa'O translations should only be added after review by fluent speakers.
