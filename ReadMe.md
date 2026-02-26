# Sanduk 🛡️

**Sanduk** is a secure password manager Android application designed to store, manage, and protect your passwords. It supports offline-first storage with Room, synchronization with Firebase, and encrypted storage of sensitive data. The app ensures that your credentials remain secure while providing a smooth and modern user experience.

In today’s digital world, managing multiple passwords securely is critical. Sanduk aims to simplify this by allowing users to safely store their credentials, generate notifications for important events, and synchronize data across devices securely using Firebase. It also features a one-time daily welcome notification and automated cleanup of deleted passwords.

---

## Features

- **Secure Password Storage:** All passwords are stored encrypted locally using Android Room database.
- **Master Password:** Protect your vault with a master password.
- **Offline-First Architecture:** Local storage with periodic sync to Firebase Firestore.
- **Automatic Cleanup:** Periodic removal of remotely deleted passwords.
- **Notifications:** Daily welcome notification and alerts for upcoming password deletions.
- **Modern UI:** Built with Jetpack Compose for smooth and modern Android UI.
- **User Authentication:** Firebase Authentication integration for secure login.

---

## Technology Used

- **Language:** Kotlin
- **UI:** Jetpack Compose
- **Local Storage:** Room Database
- **Cloud Sync:** Firebase Firestore
- **Authentication:** Firebase Auth / Email-Link Authentication
- **Dependency Injection:** Hilt
- **Background Tasks:** WorkManager (Periodic & One-Time Work Requests)
- **Encryption:** AES-based password encryption
- **Notifications:** Android Notification Channels

---

## ⚠️ Disclaimer

This application is intended for **Personal Project, educational and testing purposes only**.
It should **not** be considered a replacement for professional Password Manager Applications.

---

## 📱 Installation

1. Download the latest APK from the [Releases Page](#-download-apk).
2. Enable **installation from unknown sources** in device settings.
3. Open the APK and follow the installation steps.
4. Login via **Email** to remotely access data.
5. Start securing your digital information.

---

## 📥 Download APK

🔗 [**Download Latest APK**](https://github.com/Mahato-Sunil/Sanduk-Password-Manager/releases/tag/sanduk)

---

## 📃 License and Usage

```
Copyright (c) 2026 Sunil Mahato

All rights reserved.

This APK is provided for personal testing and educational purposes only.  
Redistribution, reverse engineering, modification, or commercial use is strictly prohibited without written permission from the author.
```

📩 For any Queries: **[sunilmaht642@gmail.com](mailto:sunilmaht642@gmail.com)**

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

---

## Screenshots

Below are a few highlights of the application’s UI.

| Login screen            | Password vault              |
|-------------------------|-----------------------------|
| ![Login screen](screenshots/login.jpeg) | ![Password vault](screenshots/pwd_details.jpg) |

| Add new password        | Email Verification              |
|-------------------------|-----------------------------|
| ![Add new password](screenshots/new_pwd.jpg) | ![Notifications](screenshots/email_verification.jpg) |


| Home Page        |Alert Dialogs              |
|-------------------------|-----------------------------|
| ![Home Page](screenshots/home_screen.jpg) | ![Alert Dialogs](screenshots/alert2.jpg) |