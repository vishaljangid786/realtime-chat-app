# Realtime Chat App

**A cross-platform chat app for iOS, Android and web, built with React Native, Expo and Socket.IO.**

This repository holds the client. It connects to a separate Node.js and Socket.IO backend.

## ✨ Features

- **Instant messaging:** direct messages and group chats over Socket.IO
- **Accounts:** registration, login and saved sessions with JWT
- **Custom interface:** reusable themed components, custom alerts and animations
- **One codebase:** runs on iOS, Android and web

## 🛠️ Tech Stack

- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: Expo Router (File-based)
- **HTTP Client**: Axios for API communication
- **Authentication**: JWT with `jwt-decode`
- **Storage**: `AsyncStorage` for local persistence
- **Icons**: `phosphor-react-native` and `Expo Vector Icons`
- **Animations**: `react-native-reanimated`

## 📂 Project Structure

- `app/`: Application screens and routing logic (`(auth)`, `(main)`).
- `components/`: Reusable UI components (Button, Input, ScreenWrapper, etc.).
- `context/`: React Context providers (e.g., AuthContext).
- `services/`: API service layers (e.g., authService).
- `constants/`: App constants and theme definitions.
- `sockets/`: Socket.IO connection and events.
- `utils/`: Helper functions and styling utilities.

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Expo Go app (on mobile) or Android/iOS emulator

## 🚀 Getting Started

### 1. Clone and install

```bash
git clone https://github.com/vishaljangid786/realtime-chat-app.git
cd realtime-chat-app
npm install
```

### 2. Start the App

```bash
npx expo start
```

### 3. Open the App

- Scan the QR code with **Expo Go** (Android) or **Camera App** (iOS).
- Press `a` for Android emulator.
- Press `i` for iOS simulator.
- Press `w` for Web.

## 👤 Author

**Vishal Jangid** · [GitHub](https://github.com/vishaljangid786) · [Portfolio](https://3dprojectvishal.netlify.app)
