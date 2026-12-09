## 🩺 PC Health: Remedy Chat (AI Virtual Agent)
[View on the App Store](https://apps.apple.com/ca/app/pc-health/id1523514712)

**Company:** Loblaw Digital
**Role:** Senior iOS Developer
**Dates:** Feb 2026 – Sep 2026
**Tech Stack:** Swift, SwiftUI, UIKit, MVVM, Combine, async/await, REST APIs, XCTest, XCUITest
**Platform:** iOS (iPhone)

[⬅ Back to portfolio](../README.md)

---

### 🔹 Overview
**PC Health** is Loblaw's health and wellness app for Canadians. I built **Remedy Chat**, an AI-powered virtual agent inside the app that lets users get support through a conversation.

---

### ✅ What I Built

- 💬 **Conversational UI**
  Reusable chat components (message bubbles, input, cards) driven by view-model state, so new message types are easy to add.

- 🔌 **AI chat integration**
  Connected the app to conversational chat APIs and orchestration services, with asynchronous request/response handling, error states and secure backend communication.

- 📍 **Location-aware support**
  Handled every location permission state. When the user allows it, the chat gets their coordinates. When they don't, the chat falls back gracefully and shows guidance for turning location on in Settings.

- 🚨 **Safety features**
  Built emergency-resource cards and red-flag alerts that appear inside the conversation when needed.

---

### 🔧 Technical Contributions
- Designed the chat feature with **MVVM**, keeping UI, state and networking separate and testable
- Used **async/await** and **Combine** for the request/response flow and UI updates
- Built error handling so the chat stays usable when the network or service fails
- Wrote **unit tests** for location permissions, view-model state changes and key user flows
- Worked with Product Owners, Designers and QA in Agile / Scrum, through CI/CD, code reviews and XCTest / XCUITest

---

### 💡 What This Shows
- Shipping an **AI feature** in a regulated, health-related consumer app
- Handling **privacy-sensitive permissions** with a careful user experience
- Building **reusable, testable** UI and state management
