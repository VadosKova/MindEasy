# 🧠 MindEasy — Your Space for Calm and Balance

**MindEasy** is a cross-platform mobile application designed to support mental well-being, daily mindfulness, and rapid crisis stabilization during panic attacks or acute stress.

![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-80CBC5?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%20Native%20%2F%20Expo-61DAFB?style=flat-square&logo=react)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%2F%20Express-339933?style=flat-square&logo=node.js)
![Database](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb)
![AI](https://img.shields.io/badge/AI-Google%20Gemini%20API-4285F4?style=flat-square&logo=google)

---

## ✨ Key Features

- **🚨 3-Phase SOS Crisis Protocol**
  Designed for moments when cognitive overload prevents reading long instructions:
  1. **Grounding:** Physical awareness and haptic vibration feedback.
  2. **Cognitive Reset:** Simple logical exercises to shift focus away from panic.
  3. **Rhythmic Therapy:** Short, calming verses to subconsciously stabilize breathing.
- **📊 Mood Tracker & Progress**
  Log daily emotions, track meditation minutes, and maintain mindfulness streaks.
- **🧘 Meditation & Breathing Hub**
  Guided audio sessions categorized by *Breathing*, *Stress Relief*, *Sleep*, and *Focus* using **Expo Audio** and smooth **Animated API** visuals.
- **📓 AI-Enhanced Reflective Journal**
  Write or record voice notes. Powered by **Google Gemini API** (proxied securely through the backend) for transcription and supportive reflection.
- **🎨 Therapeutic UX/UI**
  Built with a low-contrast, calming palette (`#F5F5DC`, `#80CBC5`, `#37474F`) and rounded typography (*Jua* + *Istok Web*) to minimize visual fatigue.

---

## 🏗️ Tech Stack

### Mobile Client (Frontend)
- **Framework:** React Native with **Expo SDK**
- **Language:** TypeScript
- **Animations & Media:** Animated API, Expo Audio
- **State Management:** React Context API (localization & theme control)

### Server (Backend)
- **Runtime & Framework:** Node.js, Express.js (REST API)
- **Database:** MongoDB Atlas
- **Security:** JWT (JSON Web Tokens) authentication, Bcrypt password hashing
- **AI Integration:** Google Gemini API (server-side proxy architecture)

---

## 🎨 Design Prototype

Explore the full therapeutic UI/UX prototype on Figma:  
👉 [MindEasy Figma Design](https://www.figma.com/design/MH3pmWMVenptTNBehfEwG0/MindEasy?node-id=0-1&t=TEgOCkvMlAAPK5lp-1)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- npm or yarn
- Expo Go app on your iOS/Android device (or an emulator)
- MongoDB Atlas URI & Google Gemini API Key

### 1. Clone the repository
```bash
git clone [https://github.com/VadosKova/MindEasy.git](https://github.com/VadosKova/MindEasy.git)
cd MindEasy
```

### 2. Backend setup
```
cd server
npm install

Create a .env file:
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
GEMINI_API_KEY=your_google_gemini_api_key

Start the server:
npm start
```

### 3. Backend setup
```
Navigate to the mobile app directory, install dependencies, and launch Expo:
cd mind-easy
npm install
npx expo start

Scan the QR code with Expo Go to run MindEasy on your device.
```
