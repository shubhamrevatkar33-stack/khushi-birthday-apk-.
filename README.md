# Happy Birthday Khushi 🎂✨

**Developer:** Shubham Revatkar  
**Platform:** Android (Offline WebView + Native Haptics & Share Bridge)

## Features
- Sealed Gift Reveal intro with confetti burst & music-box *Happy Birthday* melody
- Interactive **Cake** with 5 blowable candles & smoke/firework effects
- **12 Reasons You're Special** 3D flip-card deck with progress tracker
- **Balloon Pop** mini-game with birthday compliments
- **Sealed Personal Letter** from **Shubham Revatkar** + persistent **Wish Jar**
- Works **100% offline** with custom rose-gold & midnight-plum launcher icon

## Build APK Automatically via GitHub Actions (Termux)
1. Create a new empty repository on GitHub (e.g., `khushi-birthday-apk`).
2. Extract this ZIP inside Termux:
   ```bash
   pkg update && pkg install -y git unzip
   mkdir -p ~/khushi-apk && cd ~/khushi-apk
   unzip ~/storage/downloads/KhushiBirthdayAPK_GitHub.zip
   ```
3. Push to GitHub:
   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Initial commit: Khushi Birthday APK by Shubham Revatkar"
   git remote add origin https://github.com/<YOUR_USERNAME>/khushi-birthday-apk.git
   git push -u origin main
   ```
4. Open your GitHub repo -> **Actions** tab -> wait ~2 minutes -> download **Khushi-Birthday-APK** -> unzip & install `Khushi-Birthday-by-Shubham.apk`!
