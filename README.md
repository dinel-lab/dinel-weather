# 🌦️ Dinel Weather

### Hyper-accurate Sri Lankan weather powered by Google DeepMind WeatherNext 3 & ECMWF IFS

[https://img.shields.io/badge/Platform-Android%20APK%20%7C%20Web-0ea5e9?style=flat-square]
[https://img.shields.io/badge/Built%20With-Capacitor%20%2B%20Tailwind%20CSS-38bdf8?style=flat-square]
[https://img.shields.io/badge/Weather%20Data-Open--Meteo%20APIs-22c55e?style=flat-square]
[https://img.shields.io/badge/Price-100%25%20Free-a855f7?style=flat-square]

**Dinel Weather** is a free, fast, and lightweight weather app built for Sri Lanka. Instead of relying on a single forecast source, it blends **Google DeepMind's WeatherNext 3** AI model with Europe's **ECMWF IFS** physics model into one clear forecast—packaged as both a web app and a native Android APK.

---

## ✨ Key Features

### 🧠 Smart Blended Forecasting
- **Dual-Model Accuracy**: Combines WeatherNext 3 and ECMWF IFS into a single unified forecast.
- **Custom Model Slider**: Adjust the balance between WeatherNext 3 and ECMWF anytime, or view the raw numbers from each model side by side.
- **24-Hour Model Agreement**: Instantly see how closely both models agree on rain, wind, and temperature over the next 24 hours.

### 🇱🇰 Built for All of Sri Lanka
- **Quick City Presets**: One-tap switching between **Colombo**, **Kandy**, **Galle**, **Jaffna**, **Nuwara Eliya**, and **Trincomalee**.
- **Custom Town Search**: Search any Sri Lankan town or city (such as Negombo, Ella, Matara, or Kandana) for instant local forecasts.
- **Lanka Vibes**: Lighthearted Sri Lankan weather quips tailored to current conditions.

### 📊 Charts, Hourly & 20-Day Outlook
- **Next 12 Hours**: Hour-by-hour temperature, rain, and wind breakdown.
- **Interactive Charts**: Visual temperature and rainfall trend graphs powered by Chart.js.
- **20-Day Extended Forecast**: Days 1–15 powered by blended WeatherNext 3 + ECMWF, and Days 16–20 extended via GFS Ensemble—with quick filters for 7 days, 20 days, or late-range outlook.

### 🛰️ Sri Lanka Satellite View
- **Live Map Layers**: Interactive Leaflet map featuring Esri World Imagery, RainViewer IR cloud radar, and NASA GIBS MODIS satellite views.

### 🌙 AMOLED Night Mode
- **True-Black Theme**: Battery-saving AMOLED dark mode designed for comfortable viewing day or night.

---

## 📱 Download & Install (Android APK)

You can download the latest Android installer directly from this repository without Android Studio:

1. Open the **Actions** tab at the top of this GitHub page.
2. Click the latest green **Build Dinel Weather APK** workflow run.
3. Scroll down to **Artifacts** and download **`DinelWeather.apk`**.
4. Unzip the downloaded file on your phone and tap **`DinelWeather.apk`** to install.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Forecast Models** | Open-Meteo (WeatherNext 3, ECMWF IFS, GFS Ensemble) |
| **Town Search** | Open-Meteo Geocoding API (Sri Lanka) |
| **Satellite & Maps** | Leaflet, Esri World Imagery, RainViewer, NASA GIBS |
| **Charts & UI** | Chart.js, Tailwind CSS |
| **Android Build** | Capacitor +
GitHub Actions |
