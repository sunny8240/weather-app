# Weather App · React Native and Expo

A mobile weather app that shows current conditions, hourly forecasts, and a seven-day outlook. Users can search for a city or use their device location. If location access is unavailable, the app shows Pune and explains the fallback.

**React Native · Expo Router · TypeScript · Expo Location · Open-Meteo · Lottie**

## From location to forecast

1. The [home screen](src/app/index.tsx) asks for location permission and handles city selection.
2. The [weather service](src/services/weatherApi.ts) uses Open-Meteo for geocoding and forecast requests. No API key is required.
3. The screen displays temperature, humidity, wind, pressure, and forecast cards. It shows a retry action when a request fails.

## Run locally

Install Node.js and npm, then run these commands from the project root.

```sh
npm install
npx expo start
```

Open the app on a compatible device or simulator. The project also includes `npm run android`, `npm run ios`, and `npm run web`.

## Behavior to check

| Scenario | Expected result |
| --- | --- |
| Grant location access | The app requests weather for the device coordinates. |
| Deny location access | A notice explains why Pune is shown. City search stays available. |
| Search for another city | The location label and forecast update together. |
| Lose connectivity | An error state offers a retry after connectivity returns. |

## Code checks

```sh
npm run lint
npx tsc --noEmit
```

Forecast and geocoding data come from [Open-Meteo](https://open-meteo.com/).
