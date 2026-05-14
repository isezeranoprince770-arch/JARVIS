# ⚡ J.A.R.V.I.S — AI Assistant for Android

> Just A Rather Very Intelligent System — Native Android AI Assistant

[![Build APK](https://github.com/YOUR_USERNAME/JARVIS/actions/workflows/build.yml/badge.svg)](https://github.com/YOUR_USERNAME/JARVIS/actions)

---

## 📱 Screenshots & Features

### Core Features
- 🔵 **Animated HUD Orb** — Reacts to voice, state changes, sound levels
- 🎤 **Voice Recognition** — Tap orb or use wake phrase to speak
- 🤖 **AI Conversations** — GPT-4 powered (or demo mode, no key needed)
- 💡 **Smart Home Control** — Toggle devices via voice or touch
- ⏰ **Reminders & Notes** — Full CRUD with voice input
- 🌤️ **Live Weather** — Free weather API, no key required
- 📱 **Open Apps by Voice** — "Open Spotify", "Open Maps"
- 📞 **Call & Message** — Voice-triggered phone/SMS
- 🔍 **Web Search** — "Search for…" opens browser
- 🧭 **Navigation** — "Navigate to…" opens Google Maps
- 🎓 **Study Mode** — Activates DND + focus environment
- ⚙️ **3 AI Personalities** — JARVIS, F.R.I.D.A.Y, E.D.I.T.H

---

## 🚀 Build on Your Laptop (Step-by-Step)

### Requirements
| Tool | Version | Download |
|------|---------|----------|
| Android Studio | Hedgehog 2023.1+ | [Download](https://developer.android.com/studio) |
| JDK | 17+ | Included with Android Studio |
| Android SDK | API 26+ | Via Android Studio SDK Manager |

### Step 1 — Clone the project
```bash
git clone https://github.com/YOUR_USERNAME/JARVIS.git
cd JARVIS
```

### Step 2 — Open in Android Studio
1. Open Android Studio
2. Click **Open** → select the `JARVIS` folder
3. Wait for Gradle sync (2-5 min first time)

### Step 3 — Add your API Key (optional)
Open `app/build.gradle` and replace:
```
buildConfigField "String", "OPENAI_API_KEY", "\"YOUR_OPENAI_API_KEY_HERE\""
```
With your key:
```
buildConfigField "String", "OPENAI_API_KEY", "\"sk-your-real-key-here\""
```
> ✅ **No key needed** — JARVIS runs in smart demo mode without one!

### Step 4 — Run on your phone
1. Enable **Developer Options** on your Android phone:
   - Settings → About Phone → Tap "Build Number" 7 times
2. Enable **USB Debugging** in Developer Options
3. Connect phone via USB
4. In Android Studio: click ▶️ **Run** → select your phone
5. Done! JARVIS installs and launches

### Step 5 — Build installable APK
```bash
./gradlew assembleDebug
```
APK will be at: `app/build/outputs/apk/debug/app-debug.apk`

Transfer the APK to any Android phone and install it!

---

## 🌐 Host on GitHub & Share

### Push to GitHub
```bash
git init
git add .
git commit -m "🤖 JARVIS v1.0 - AI Assistant"
git remote add origin https://github.com/YOUR_USERNAME/JARVIS.git
git push -u origin main
```

### Auto-Build APK via GitHub Actions
Every push to `main` automatically:
1. Builds the APK
2. Uploads as downloadable artifact
3. On releases: attaches APK to GitHub Release

### Share with anyone
1. Go to your repo → **Actions** tab
2. Click latest workflow run
3. Download **JARVIS-debug.apk** from Artifacts
4. Share the file — anyone can install it!

Or create a Release:
```bash
git tag v1.0.0
git push origin v1.0.0
```
Then in GitHub → Releases → Create Release → APK auto-attaches!

---

## 🎙️ Voice Commands

| Say this... | JARVIS does... |
|------------|---------------|
| "Hey JARVIS" | Wake up |
| "What's the weather?" | Live weather report |
| "Call John" | Opens dialer |
| "Set alarm for 7am" | Opens alarm app |
| "Set timer for 10 minutes" | Sets countdown |
| "Remind me to drink water" | Saves reminder |
| "Take a note: buy groceries" | Saves note |
| "Open Spotify" | Launches app |
| "Navigate to the airport" | Opens Google Maps |
| "Search for black holes" | Web search |
| "Turn on the living room lights" | Smart home toggle |
| "Study mode" | DND + focus |
| "Sleep mode" | Minimal orb state |
| "Who are you?" | JARVIS introduces himself |
| Anything else | GPT-4 conversation |

---

## 🏗️ Project Structure

```
JARVIS/
├── app/src/main/java/com/jarvis/ai/
│   ├── MainActivity.kt          # Entry point + Navigation
│   ├── JarvisApplication.kt     # App class + Notifications
│   ├── data/
│   │   ├── model/Models.kt      # All data classes
│   │   ├── local/               # Room DB + DataStore
│   │   └── remote/OpenAIService # API calls
│   ├── ui/
│   │   ├── screens/             # Home, Dashboard, Devices, Notes, Settings
│   │   ├── components/          # Orb, HudComponents, ChatBubble
│   │   └── theme/JarvisTheme   # Colors (Iron Man HUD)
│   ├── viewmodel/JarvisViewModel # All logic & state
│   └── service/                 # Background voice service
├── .github/workflows/build.yml  # Auto-build GitHub Actions
└── README.md
```

---

## 🔧 Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin |
| UI | Jetpack Compose |
| Animation | Compose Animations + Canvas |
| Navigation | Compose Navigation |
| Database | Room (SQLite) |
| Settings | DataStore Preferences |
| AI | OpenAI GPT-4 API |
| Voice In | Android SpeechRecognizer |
| Voice Out | Android TextToSpeech |
| Networking | OkHttp + Retrofit |
| Vision | ML Kit (OCR, Barcode, Face) |
| Camera | CameraX |
| CI/CD | GitHub Actions |

---

## 📄 License
MIT License — Use freely, build amazing things.

---

*"Sometimes you gotta run before you can walk." — Tony Stark*
