<p align="center">
  <img src="docs/logo.jpg" alt="Link Up Logo" width="120" height="120" />
</p>

<h1 align="center">Link Up — Where Conversations Come Alive</h1>

<p align="center">
  <strong>Your modern, real-time social communication platform for seamless chatting and stories.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Cross__Platform-3DDC84?logo=flutter&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Dart-0175C2?logo=dart&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/Framework-Flutter-02569B?logo=flutter&logoColor=white" alt="Framework" />
  <img src="https://img.shields.io/badge/State_Management-BLoC_%2F_Cubit-orange?logo=flutter&logoColor=white" alt="State Management" />
  <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=white" alt="Backend" />
  <img src="https://img.shields.io/badge/Initiative-DEPI_Graduation_Project-blueviolet" alt="DEPI" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-brightgreen" alt="Version" />
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="License" />
</p>

---

## 📖 About

**Link Up** (*"Where Conversations Come Alive"*) is a modern, high-performance cross-platform mobile application developed as a graduation project for the **Digital Egypt Pioneers Initiative (DEPI)**. It bridges the gap between seamless real-time communication and engaging social storytelling, offering users a robust chat experience paired with ephemeral media stories, secure authentication, and comprehensive profile management.

---

## ✨ Features at a Glance

| Feature | Description |
| :--- | :--- |
| 🔐 **Authentication** | Secure user registration and login powered by **Firebase Authentication** with persistent session handling. |
| 💬 **Real-Time Chat** | Instant messaging system enabling seamless communication between users with real-time updates via **Cloud Firestore**. |
| 📸 **Stories & Media** | Interactive stories feature allowing users to upload, view, and navigate through media stories with progress indicators and view tracking. |
| 👥 **User Discovery & Profiles** | Browse registered users, view detailed user profiles, manage personal account info, and customize your experience. |
| ⚡ **State Management** | Predictable and reactive state handling across the entire application using **Flutter BLoC & Cubit**. |

---

## 🖼️ Screenshots

### Home & Navigation
<p align="center">
  <img src="docs/screenshots/home.png" alt="Home Screen" width="45%" />
  <br />
  <sub><b>Main Application Home & Feed</b></sub>
</p>

### Authentication
<p align="center">
  <img src="docs/screenshots/login.png" alt="Login Screen" width="45%" />
  <img src="docs/screenshots/signUp.png" alt="Sign Up Screen" width="45%" />
  <br />
  <sub><b>Login & Registration Flows</b></sub>
</p>

### Users & Connections
<p align="center">
  <img src="docs/screenshots/users.png" alt="Users Screen" width="45%" />
  <img src="docs/screenshots/friend.png" alt="Friend Profile" width="45%" />
  <br />
  <sub><b>User Discovery & Friend Profiles</b></sub>
</p>

### Real-Time Chat
<p align="center">
  <img src="docs/screenshots/chat.png" alt="Chat Screen" width="45%" />
  <br />
  <sub><b>Instant Messaging & Chat Room</b></sub>
</p>

### Stories & Viewers
<p align="center">
  <img src="docs/screenshots/stories.png" alt="Stories Feed" width="48%" />
  <img src="docs/screenshots/openedStory.png" alt="Opened Story" width="48%" />
  <br />
  <sub><b>Stories Feed & Immersive Story Viewer</b></sub>
</p>

<p align="center">
  <img src="docs/screenshots/myStory.png" alt="My Story" width="48%" />
  <img src="docs/screenshots/storyViewers.png" alt="Story Viewers" width="48%" />
  <br />
  <sub><b>Personal Story Management & View Tracking</b></sub>
</p>

---

## 🏗️ Architecture & State Management

Link Up follows a structured architectural pattern leveraging **BLoC (Business Logic Component) / Cubit** for state management and separation of concerns.

### Architectural Flow

```
┌────────────────────────────────────────────────────────┐
│                      UI Layer                          │
│         (Screens, Widgets, HomeLayout)                 │
└───────────────────┬────────────────────────────────────┘
                    │ dispatches events / calls methods
                    ▼
┌────────────────────────────────────────────────────────┐
│                   Cubit / BLoC                         │
│        (AppCubit, StoryCubit, AppStates)               │
└───────────────────┬────────────────────────────────────┘
                    │ reads / writes
                    ▼
┌────────────────────────────────────────────────────────┐
│                   Data & Services                      │
│     (Firebase Auth, Cloud Firestore, Local Storage)    │
└────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
lib/
├── main.dart                    # Application entry point & multi-bloc setup
├── firebase_options.dart        # Firebase generated configuration
├── cubit/                       # Global state management (Cubit & States)
│   ├── app_cubit.dart           # User data, auth state, user listing
│   ├── app_states.dart          # UI states (Success, Loading, Error, etc.)
│   └── story_cubit.dart         # Stories fetch, upload, and view logic
├── layout/                      # Main application scaffold layout
│   └── home_layout.dart
├── screens/                     # Feature-specific screens
│   ├── auth/                    # Login & Sign Up screens
│   ├── chats/                   # Chat room and conversation lists
│   ├── stories/                 # Story viewer and creation screens
│   └── user/                    # User accounts and profile management
├── models/                      # Data transfer models
│   ├── chat_model.dart
│   ├── message_model.dart
│   ├── stories_model.dart
│   └── user_model.dart
├── widgets/                     # Reusable components & story widgets
├── components/                  # Global shared UI components & constants
└── sharedPref/                  # Local persistence helper (SharedPreferences)
```

---

## 🧩 Dependencies

### Core Flutter & Firebase
| Library | Purpose |
| :--- | :--- |
| **`flutter`** | Cross-platform UI framework |
| **`firebase_core`** | Firebase initialization |
| **`firebase_auth`** | User authentication |
| **`cloud_firestore`** | NoSQL real-time database |
| **`firebase_storage`** | Media storage for chat and stories |

### State Management & Navigation
| Library | Purpose |
| :--- | :--- |
| **`flutter_bloc`** / **`bloc`** | Predictable state management (Cubit) |
| **`get`** | Routing and dependency management (`GetMaterialApp`) |

### UI & Utilities
| Library | Purpose |
| :--- | :--- |
| **`cached_network_image`** | Efficient image caching and loading |
| **`image_picker`** | Selecting media from gallery/camera |
| **`intl`** | Date and time formatting |
| **`loading_alert_dialog`** | Loading feedback indicators |

---

## 🚀 Getting Started

### Prerequisites

- **Flutter SDK** (`>=3.4.3 <4.0.0`)
- **Dart SDK**
- **Android Studio / VS Code** with Flutter extensions
- A configured Firebase project with Authentication and Firestore enabled.

### Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/flutter_project.git
   cd flutter_project
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   Ensure `firebase_options.dart` is correctly configured for your Firebase project (Android/iOS).

4. **Run the application**
   ```bash
   flutter run
   ```

---

## 🎓 Graduation Project Acknowledgment

This project was proudly developed as a graduation project for the **Digital Egypt Pioneers Initiative (DEPI)**, demonstrating proficiency in modern cross-platform mobile development, cloud backend integration, and scalable software architecture.

---

<p align="center">
  <b>Built with ❤️ using Flutter, Firebase, and Dart for DEPI</b>
</p>
