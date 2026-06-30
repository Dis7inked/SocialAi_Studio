# 📟 SocialAI Studio

Welcome to **SocialAI Studio**, a premium, retro cyber-themed desktop workspace designed for social media creators. The application harnesses local AI models to analyze your video content and automate cross-platform publishing directly to YouTube and TikTok from a single, unified interface.

---

## 🚀 Key Features

* **Local AI Processing**: Deep content descriptions and viral hashtag extraction powered locally by Ollama (`gemma4:e2b`).
* **YouTube Publishing Engine**: Fully automated video uploads with target format configuration (Shorts, Regular Videos, or Both).
* **TikTok API Integration**: 1-click account authorization and direct background video stream uploading.
* **Analytics Telemetry**: Real-time views, likes, and engagement synced directly from YouTube & TikTok APIs.
* **Retro Cyber Design**: Monospace typography and a green-and-black cyber matrix theme.

---

## 💻 Quick Start Guide

### 1. Prerequisites (For AI Features)
To generate video descriptions locally, you will need to install Ollama and download the optimized language model:
1. Download Ollama from [ollama.com](https://ollama.com).
2. Open your terminal or Command Prompt and run:
   ```bash
   ollama run gemma4:e2b
   ```

### 2. Launching the App
1. Go to the project directory and locate the `dist` folder.
2. Double-click **`SocialAI_Studio.exe`**.
3. A command window will run the backend services, and your default web browser will automatically open to `http://localhost:8000`.

---

## ⚙️ Account Configuration

Once the workspace is open, navigate to the **[03] CONFIG_PREFS** tab to link your accounts:

### ▶️ YouTube Integration
1. Enter your Google Cloud project's **Client ID** and **Client Secret**.
2. Click **🔗 CONNECT_YOUTUBE_ACCOUNT**.
3. Authorize in the Google popup window. Your account refresh token will be securely saved.
4. *(Required first time)* Go to the [Google Cloud Console](https://console.developers.google.com/apis/api/youtube.googleapis.com) and click **ENABLE** on the **YouTube Data API v3** service.

### 🎵 TikTok Integration
1. Enter your TikTok developer portal **Client Key** and **Client Secret**.
2. Click **🔗 CONNECT_TIKTOK_ACCOUNT**.
3. Log in as your authorized Sandbox/Staging user and click **Continue**. Your creator access token will automatically populate.
4. *(Note: Unaudited developer apps will automatically post uploads privately as drafts for creator review).*

---

## 🔒 Privacy & Local Security
All account credentials, configuration preferences, and analytics histories are stored locally on your own machine inside `C:\Users\<username>\.socialai_studio\`. **No data is ever uploaded to external cloud servers.**
