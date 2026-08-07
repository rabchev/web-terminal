# Web Terminal - APK Build Guide

This guide explains how to build an Android APK from the Web Terminal project using Capacitor and GitHub Actions.

## What Has Been Set Up

1. **GitHub Actions Workflow** (`.github/workflows/build-apk.yml`)
   - Automatically builds APKs when you push to `master` or `main`
   - Builds both Debug and Release APKs
   - Can be triggered manually from GitHub web interface

2. **Capacitor Configuration** (`capacitor.config.json`)
   - Configures the Capacitor framework for your app

## How to Build Your APK

### Method 1: Automatic Build (Recommended for Phone Use)

1. Open GitHub in your browser
2. Go to: `https://github.com/Achsoufian/web-terminal`
3. Click on the **Actions** tab
4. Click on **Build APK** workflow on the left
5. Click **Run workflow** → **Run workflow**
6. Wait for the build to complete (~10-15 minutes)
7. Click on the completed workflow
8. Download the APK from **Artifacts** section

### Method 2: Manual Build (If you have a computer)

```bash
# 1. Clone the repository
git clone https://github.com/Achsoufian/web-terminal.git
cd web-terminal

# 2. Install dependencies
npm install

# 3. Install Capacitor
npm install -g @capacitor/cli
npm install @capacitor/core @capacitor/cli

# 4. Add Android platform
npm install @capacitor/android
npx cap add android

# 5. Build web assets (if your app has a build process)
npm run build

# 6. Sync with Capacitor
npx cap sync

# 7. Build APK
cd android
./gradlew assembleDebug    # For debug version
# OR
./gradlew assembleRelease  # For release version
```

APK will be in: `android/app/build/outputs/apk/`

## Important Notes

⚠️ **Your Project is a Backend Server**

Your web-terminal is a Node.js backend server. To use this as an APK:

1. The APK will be a **web browser** that connects to your web-terminal server
2. You need to:
   - Run the web-terminal server somewhere (on a computer, server, etc.)
   - Enter the server URL in the mobile app

### To Access Your Server from Mobile

If your server runs on `192.168.1.100:8088`:
- Open the mobile app
- Navigate to: `http://192.168.1.100:8088/terminal`

## Customization

### Change App Name/ID

Edit `capacitor.config.json`:

```json
{
  "appId": "com.yourcompany.appname",
  "appName": "Your App Name",
  ...
}
```

### Add a Frontend

For a better experience, create a simple HTML/React frontend:

1. Create a `web` folder with `index.html`
2. Update `capacitor.config.json`:
   ```json
   {
     "webDir": "web"
   }
   ```
3. Update the build script in the workflow

## Troubleshooting

**Build fails with "gradle not found"**
- This is handled by GitHub Actions automatically

**APK is too large**
- Normal for Capacitor apps, typically 50-150 MB

**App won't connect to server**
- Make sure your server is running
- Check firewall settings
- Use the full URL with port number

## Next Steps

1. Wait for the first automatic build to complete
2. Download the APK from GitHub Actions
3. Install it on your Android phone
4. Configure it to connect to your web-terminal server

For more info: https://capacitorjs.com/docs/android
