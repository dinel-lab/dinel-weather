# Dinel Weather — GitHub to Android APK Guide

This folder contains everything GitHub needs to automatically compile **Dinel Weather** into an installable Android **`.apk`** file for free (no Android Studio required!).

## How to Build & Download `DinelWeather.apk` on GitHub (4 Steps)

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name it `dinel-weather` (Public or Private both work) and click **Create repository**.

2. **Upload all files from this folder:**
   - Unzip `dinel-weather-android-github.zip` on your computer.
   - Upload `www/index.html`, `package.json`, `capacitor.config.json`, `README.md`, and `.github/workflows/build-apk.yml` to your new GitHub repo (using GitHub Desktop, `git push`, or GitHub's web uploader).
   - *Tip:* Make sure the hidden `.github/workflows/build-apk.yml` file is included — that's what triggers the automatic APK build!

3. **Wait ~2 minutes for GitHub Actions to build your APK:**
   - Open the **Actions** tab in your GitHub repository.
   - Click the running **Build Dinel Weather APK** workflow (or click **Run workflow** if needed).

4. **Download & Install `DinelWeather.apk`:**
   - Once the workflow shows a green checkmark, scroll to **Artifacts** at the bottom of the run page and click **DinelWeather-APK** to download the zip containing `DinelWeather.apk`.
   - Transfer `DinelWeather.apk` to your Android phone, tap it, and allow **Install unknown apps** when prompted.
