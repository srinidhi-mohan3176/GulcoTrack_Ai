# 💚 GlucoTrack AI
### Your Personal Diabetes Wellness & Lifestyle Companion

GlucoTrack AI is an Android-based diabetes wellness and lifestyle tracking application designed to help users organize their daily health routines, monitor glucose readings, track meals and physical activities, and maintain a record of their health progress.

The project was inspired by a personal experience of seeing a family member manage diabetes. It aims to make everyday diabetes management more organized and accessible through technology.

## ✨ Features

- **Health Profile:** Maintain personal health information.
- **Glucose Tracking:** Record and monitor blood glucose readings.
- **Meal Tracking:** Maintain daily food and meal records.
- **Activity Tracking:** Log walking, exercise, and physical activities.
- **Diet & Lifestyle:** Organize daily wellness routines.
- **Health Reports:** Upload reports and maintain health records.
- **Progress Monitoring:** Review recorded health information and trends.
- **AI Integration:** AI-assisted wellness guidance, where enabled.

*Feature availability depends on the current application implementation and configuration.*

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React Native | Mobile application development |
| Expo | Development and Android build environment |
| JavaScript / TypeScript | Application logic |
| Firebase Authentication | User authentication |
| Cloud Firestore | Data storage |
| Firebase Storage | File storage, where enabled |
| AI Integration | AI-assisted wellness functionality |


## 📂 Project Structure

```text
GlucoTrackAI/
│
├── mobile/
│   ├── src/
│   ├── assets/
│   ├── app.json
│   ├── eas.json
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
│
├── firestore.rules
├── storage.rules
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Git
- Expo-compatible development environment
- Firebase project

### 1. Clone the repository


git clone https://github.com/srinidhi-mohan3176/GulcoTrack_Ai.git


### 2. Navigate to the mobile directory


cd GulcoTrack_Ai/mobile


### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the `mobile` directory.

Add the Firebase configuration variables required by the application:

```env
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=

EXPO_PUBLIC_ENABLE_STORAGE=false
EXPO_PUBLIC_ENABLE_AI=false
EXPO_PUBLIC_FUNCTIONS_REGION=
```

Fill in the values from your Firebase project and configure optional services according to your implementation.

**Security:** Never commit your actual `.env` file, service-account credentials, or private API secrets. The `EXPO_PUBLIC_` variables are bundled into the client app and should not be treated as private secrets.

### 5. Start the application

```bash
npx expo start
```

Follow the Expo instructions to run the application on a compatible device or emulator.

## 🔐 Firebase Configuration

The application can use Firebase services for backend functionality.

Before running the application:

1. Create a Firebase project.
2. Register your Android application.
3. Configure Firebase Authentication if used.
4. Set up Cloud Firestore.
5. Configure Firebase Storage if enabled.
6. Review and deploy the Firestore and Storage security rules.
7. Add the required environment variables locally.

## 🎯 Project Objective

The main objective of GlucoTrack AI is to provide a simple digital platform for organizing diabetes-related daily wellness information.

It focuses on:

- Better organization of daily health records.
- Consistent tracking of glucose readings.
- Food and physical activity logging.
- Accessible health progress monitoring.
- AI-assisted wellness support.

## 🔮 Future Enhancements

- Advanced glucose trend visualization.
- Personalized meal and lifestyle recommendations.
- Improved health report analysis.
- More detailed progress dashboards.
- Enhanced reminders and notifications.
- Additional AI-powered wellness features.

## ⚠️ Medical Disclaimer

GlucoTrack AI is a wellness tracking and educational application. It is not intended to diagnose, treat, cure, or prevent any medical condition.

AI-generated suggestions are informational only and should not replace professional medical advice. Users should consult qualified healthcare professionals for medical decisions.

## 👩‍💻 Developer

**Developed as an independent Android application project.**

Inspired by a personal family experience and built with the goal of making everyday diabetes wellness tracking more organized through technology.

---

⭐ If you find this project interesting, feel free to explore the repository!
