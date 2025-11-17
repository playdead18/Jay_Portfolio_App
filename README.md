# 📱 Portfolio Mobile App

A modern and interactive mobile portfolio application built using **React Native**, **Expo**, and **TypeScript**. The app showcases personal projects, skills, experience, and contact details with a polished UI, smooth animations, and lightweight state management powered by **Zustand**.

---

## 🚀 Features

### **✨ Modern UI/UX**

* Clean, consistent design system
* Gradient backgrounds and animated components
* Reusable UI elements (Cards, Header, Animated Background)

### **📁 Well-Structured Architecture**

* Organized folder structure
* Clear separation of screens, components, navigation, and data
* Type-safe props and interfaces

### **⚡ State Management**

* Lightweight and predictable global state using **Zustand**

### **📱 App Screens**

* **Home**
* **About**
* **Experience**
* **Projects**
* **Skills**
* **Contact**

---

## 🗂️ Folder Structure

```
APP/
├── components/
│   ├── AnimatedBackground.tsx
│   ├── ExperienceCard.tsx
│   ├── Header.tsx
│   ├── ProjectCard.tsx
│   └── SkillCard.tsx
│
├── constants/
│   └── colors.ts
│
├── data/
│   ├── experiences.ts
│   ├── projects.ts
│   └── skills.ts
│
├── navigation/
│   └── AppNavigator.tsx
│
├── screens/
│   ├── AboutScreen.tsx
│   ├── ContactScreen.tsx
│   ├── ExperienceScreen.tsx
│   ├── HomeScreen.tsx
│   ├── ProjectsScreen.tsx
│   └── SkillsScreen.tsx
│
└── types/
    └── index.ts
```

---

## 📦 Installation & Setup

### **🔧 Prerequisites**

* Node.js
* Expo CLI
* Android/iOS Simulator or Expo Go App

---

### **📥 Install Dependencies**

```bash
# Install Expo CLI
npm install -g expo-cli

# Create new Expo project
npx create-expo-app portfolio-mobile

# Navigate
cd portfolio-mobile
```

### **📚 Install Required Packages**

```bash
npm install @expo/vector-icons
npm install react-native-reanimated
npm install react-native-gesture-handler
npm install @react-navigation/native
npm install @react-navigation/native-stack
npm install react-native-safe-area-context
npm install react-native-screens
npm install zustand
```

### **🎨 Additional Packages**

```bash
# Linear Gradients
npx expo install expo-linear-gradient

# Icons
npx expo install @expo/vector-icons
```

---

## ▶️ Running the App

Start the development server:

```bash
npx expo start
```

Then choose:

* Press **a** → Android Emulator
* Press **i** → iOS Simulator
* Scan QR Code → Run on **Expo Go**

---

## 🛠️ Tech Stack

* **React Native**
* **Expo**
* **TypeScript**
* **Zustand** (state management)
* **React Navigation**
* **Reanimated & Gesture Handler**
* **Expo Linear Gradient**
* **Vector Icons**


## 👨‍💻 Author

**Jay Tatkondawar**
Mobile & Full-Stack Developer

---

## ⭐ Show Your Support
