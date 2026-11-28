# PM 2.5 Air Quality Monitoring App

A mobile application developed during a Hackathon to track PM 2.5 levels for the Nakhon Chai Burin province cluster.

## Overview

This project focuses on real-time data integration and a user-friendly UI that helps residents and farmers monitor air quality and stay safe from pollution.

## Key Features

- **Home: real-time air quality.** Uses your GPS location to find the nearest monitoring station and shows its current PM 2.5 / AQI on a gauge. Also shows temperature, humidity, wind, and a 7-day PM 2.5 forecast.
- **Map: stations and places.** Shows air-quality stations on an interactive map. You can search for places, pin custom locations, save favorites (stored on the device), and view hourly history charts for each station.
- **Agriculture: farm suitability.** Shows farm zones by crop (rice, sugarcane, cassava, corn, rubber) on a map. A farming suitability score is calculated from PM 2.5, temperature, and humidity, and the screen gives crop-specific daily advice, such as whether today is suitable for spraying.
- **Notifications: PM 2.5 alerts.** Set your own PM 2.5 alert threshold. The app checks air quality in the background, sends a local notification when the level exceeds your threshold, and keeps a notification history.
- **Profile: personal advice.** Gives health advice for different groups (general, elderly, outdoor workers, patients / at-risk). This screen also includes a membership sign-up flow with a simulated Premium upgrade.

## Tech Stack

- **Framework:** React Native, Expo SDK 58
- **Navigation:** React Navigation (bottom tabs + native stack)
- **Maps:** react-native-maps
- **Device features:** expo-location, expo-notifications, expo-background-fetch / expo-task-manager
- **Local storage:** AsyncStorage

## Data Sources

| Source | Used for |
|---|---|
| [Air4Thai](http://air4thai.pcd.go.th) | Current PM 2.5 / AQI and hourly history from Thai monitoring stations |
| [Open-Meteo](https://open-meteo.com) | Weather and 7-day PM 2.5 forecast |
| [CMU CCDC](https://www.cmuccdc.org) | Additional air-quality stations |
| [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org) | Place search on the map |
| Land Development Department (LDD) | Farm zones (the app falls back to built-in sample zones if the service is unavailable) |

## How to Run

### Requirements

- [Node.js](https://nodejs.org) (LTS)
- The **Expo Go** app on your phone ([Android](https://play.google.com/store/apps/details?id=host.exp.exponent) / [iOS](https://apps.apple.com/app/expo-go/id982107779)). Your Expo Go version must support **SDK 58**.

### Steps

```bash
git clone https://github.com/PMeelarb/pm25-monitoring-app.git
cd pm25-monitoring-app/Hackton/my-app
npm install
npx expo start
```

Then open the app on your phone:

1. Connect your phone and computer to the **same Wi-Fi network**.
2. Scan the QR code shown in the terminal:
   - **Android:** scan it with Expo Go.
   - **iOS:** scan it with the Camera app.
3. When the app asks, allow **Location** and **Notifications**. Most screens need your location.

If the phone can't connect (for example, on a restricted network), use a tunnel:

```bash
npx expo start --tunnel
```

If you see stale errors after pulling new changes, clear the cache:

```bash
npx expo start --clear
```

> **Note:** This app runs on Android and iOS only. Web is not supported because `react-native-maps` has no web support.

## Project Structure

```
Hackton/my-app/
├── App.js                 # Navigation: bottom tabs + Premium registration screen
├── index.js               # Entry point
├── app.json               # Expo configuration
├── screen/
│   ├── HomeScreen.js
│   ├── MapScreen.js
│   ├── AgricultureScreen.js
│   ├── NotificationScreen.js
│   ├── ProfileScreen.js
│   └── PremiumRegistrationScreen.js
├── component/
│   └── ForecastCard.js    # 7-day forecast card
├── context/
│   └── AppContext.js      # Membership / Premium state
└── assets/                # App icon, splash, favicon
```
