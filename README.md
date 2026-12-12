# 🌦️ Dinel Weather

### Hyper-accurate Sri Lankan weather powered by Google DeepMind WeatherNext 3 & ECMWF IFS

[https://img.shields.io/badge/Platform-Android%20APK%20%7C%20Web-0ea5e9?style=flat-square]
[https://img.shields.io/badge/Built%20With-Capacitor%20%2B%20Tailwind%20CSS-38bdf8?style=flat-square]
[https://img.shields.io/badge/Weather%20Data-Open--Meteo%20APIs-22c55e?style=flat-square]
[https://img.shields.io/badge/Price-100%25%20Free-a855f7?style=flat-square]

**Dinel Weather** is a free, fast, and lightweight weather app built for Sri Lanka. Instead of relying on a single forecast source, it blends **Google DeepMind's WeatherNext 3** AI model with Europe's **ECMWF IFS** physics model into one clear forecast—packaged as both a web app and a native Android APK.

---

## 🎉 What's New in Version 2.0

### 📳 Tactile Feedback & Animation-Synced Haptics
Dinel Weather 2.0 introduces a custom haptic feedback engine choreographed directly to the app's animations so every interaction feels physical and responsive on Android:
- **Pull-to-Refresh Detent & Release Pulses**: Swipe down from the top of the screen for rubber-band pull physics, a crisp detent buzz the moment you cross the release threshold, a double-tap pulse on release, and a soft confirmation tap when live weather finishes updating.
- **AMOLED Liquid-Wave Ripple**: Toggling True-Black AMOLED Night Mode triggers a rhythmic multi-pulse vibration pattern timed to the sweeping liquid wavefront animation.
- **Slider & Timeline Detents**: Subtle tactile ticks when scrubbing the **WeatherNext 3 (+12h)** rain timeline or snapping the model blend slider to 50/50 and endpoints.
- **Responsive UI Taps**: Distinct light taps for opening and closing the top-right Menu, full-screen pages, metric popups, Lanka Vibes, and weather facts.

### 🎨 Tropical Calm UI Overhaul & Full-Screen Views
- **Clean, Readable Design**: Serene Tropical Calm interface with larger typography, safe-area mobile spacing, and zero text clipping on narrow screens.
- **Highlighted Top-Right Menu & Full-Screen Pages**: **20-Day Forecast**, **Next 12 Hours**, **Temp & Rain Chart**, **Satellite View**, and **Settings** now open edge-to-edge full screen with a **← Back** bar.
- **Tappable Metric Popups**: Tap **Rain**, **Clouds**, or **Wind** on the homepage for 3–6 hour trends, side-by-side WeatherNext 3 vs. ECMWF readings, and one-tap shortcuts straight into the rain and cloud satellite maps.
- **Model Agreement Explainer (`?`)**: Tap the question mark beside Model Agreement for a plain-English breakdown of how closely both models agree.
- **Update Welcome Popup**: Automatically highlights what's new the first time you open the app after updating (and stays accessible anytime under **Settings → Version 2.0**).

### 🛰️ Upgraded Satellite View & WeatherNext 3 Rain Radar
- **⛈️ Clouds + Rain (Default)**: Gap-free **NASA VIIRS Suomi-NPP** true-color clouds paired with **NASA GPM IMERG** 30-minute satellite precipitation over Sri Lanka.
- **🧠 WeatherNext 3 Rain (+12h)**: Interactive 70-point WeatherNext 3 forecast rain heatmap across Sri Lanka with a **▶ Play / Now → +12h** time scrubber and peak rainfall readouts.

### 🇱🇰 Next-3-Hour Lanka Vibes & 105+ Live Weather Facts
- **3-Hour Forecast-Matched Lanka Vibes**: Dynamically adapts quips to the next 3 hours of rain, temperature, wind, cloud cover, and time of day (including incoming rain times and clearing skies).
- **Live-Syncing Weather Facts**: 105+ non-repeating weather facts with automatic online sync
- ing.

## ✨ Key Features

### 📱 Clean, Swipeable Mobile Interface
- **Drop-Down Menu & Swipe Navigation**: Switch smoothly between **Now**, **Next 12 Hours**, **Temp & Rain Trend**, **20-Day Forecast**, **Satellite View**, and **Settings** using either the highlighted **☰ Menu** drop-down or simple left/right swipes.
- **Clutter-Free Home Screen**: Spacious cards and bold weather icons built for quick glances on mobile screens.

### 🧠 Smart Blended Forecasting
- **Dual-Model Accuracy**: Combines WeatherNext 3 and ECMWF IFS into a single unified forecast.
- **Custom Model Balance (Settings)**: Adjust the slider between WeatherNext 3 and ECMWF anytime, or inspect the raw numbers from each model side by side.
- **24-Hour Model Agreement**: Instantly see how closely both models agree on rain, wind, and temperature over the next 24 hours.

### 🇱🇰 Built for All of Sri Lanka
- **Quick City Presets**: One-tap switching between **Colombo**, **Kandy**, **Galle**, **Jaffna**, **Nuwara Eliya**, and **Trincomalee**.
- **Custom Town Search**: Search any Sri Lankan town or city (such as Negombo, Ella, Matara, or Kandana) for instant local forecasts.
- **Lanka Vibes**: Lighthearted Sri Lankan weather quips tailored to current conditions.

### 💡 105+ Live-Syncing Weather Facts
- **Endless Discovery**: Includes 105 built-in weather facts on a non-repeating shuffle deck right under the app title.
- **Automatic Online Sync**: Pulls fresh facts automatically from `facts.json` in this repository and live meteorology feeds whenever you're connected.

### 📊 Charts, Hourly & 20-Day Outlook
- **Next 12 Hours**: Hour-by-hour temperature, rain, and cloud breakdown.
- **Interactive Charts**: Visual temperature and rainfall trend graphs powered by Chart.js.
- **20-Day Extended Forecast**: Days 1–15 powered by blended WeatherNext 3 + ECMWF, and Days 16–20 extended via GFS Ensemble—with quick filters for **All 20 Days**, **7 Days**, or **Days 16–20**.

### 🛰️ Sri Lanka Satellite View
- **Live Map Layers**: Interactive Leaflet map featuring Esri World Imagery, RainViewer IR cloud radar, and NASA GIBS MODIS satellite views with adjustable opacity.

### 🌙 Fluid AMOLED Night Mode
- **True-Black Theme**: Battery-saving AMOLED dark mode with a smooth, sweeping liquid wave transition flowing straight from the AMOLED button.

---

## 📱 Download & Install (Android APK)

You can download the latest Android installer directly from this repository without Android Studio:

1. Open the **Actions** tab at the top of this GitHub page.
2. Tap the latest green **Build Dinel Weather APK** workflow run.
3. Scroll down to **Artifacts** and download **`DinelWeather-APK`**.
4. Unzip the downloaded file on your phone and tap **`DinelWeather.apk`** to install.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Forecast Models** | Open-Meteo (WeatherNext 3, ECMWF IFS, GFS Ensemble) |
| **Town Search** | Open-Meteo Geocoding API (Sri Lanka) |
| **Weather Facts Sync** | Built-in 105-fact deck + GitHub `facts.json` + Wikipedia REST API |
| **Satellite & Maps** | Leaflet, Esri World Imagery, RainViewer, NASA GIBS |
| **Charts & UI** | Chart.js, Tailwind CSS |
| **Android Build** | Capacitor + GitHub Actions |
