# 📝 SwipeTask-Android

> Minimalist Android Task Manager app written in Java featuring offline SQLite storage, Material Design, and swipe-to-edit/delete gesture controls.

---

## ✨ Features

- **➕ Easy Task Creation:** Add tasks rapidly via an interactive Material Bottom Sheet dialog.
- **🔄 Touch Gestures:**
  - **Swipe Right:** Instantly edit the selected task.
  - **Swipe Left:** Delete task with a safety confirmation dialog.
- **💾 Offline Persistence:** Lightweight SQLite database integration for local data management (`SQLiteOpenHelper`).
- **🎨 Modern Material UI:** Styled with Floating Action Buttons (FAB), RecyclerView, smooth animations, and clean color schemes.
- **🚀 Splash Screen:** Custom launching screen for a smooth app startup.

---

## 🛠️ Tech Stack & Architecture

| Component | Technology / Implementation |
| :--- | :--- |
| **Language** | Java (JDK 1.8) |
| **Min SDK** | API Level 24 (Android 7.0 Nougat) |
| **Target SDK** | API Level 34 (Android 14) |
| **Database** | SQLite Local Storage |
| **UI Components** | RecyclerView, ItemTouchHelper, BottomSheetDialogFragment, FloatingActionButton |
| **Build System** | Gradle (Kotlin DSL) |

---

## 📂 Project Structure

```
ToDoList/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/todolist/
│           │   ├── Adapter/
│           │   │   └── ToDoAdapter.java
│           │   ├── Model/
│           │   │   └── ToDoModel.java
│           │   ├── Utils/
│           │   │   └── DatabaseHandler.java
│           │   ├── AddNewTask.java
│           │   ├── DialogCloseListener.java
│           │   ├── MainActivity.java
│           │   ├── RecyclerItemTouchHelper.java
│           │   └── SplashActivity.java
│           └── res/
└── build.gradle.kts
```

---

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Hedgehog or newer recommended)
- JDK 17+
- Android SDK (API 34)

### Building & Running

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/SwipeTask-Android.git
   ```
2. **Open Project:**
   - Open Android Studio and select **Open** -> Navigate to the cloned `SwipeTask-Android` directory.
3. **Build:**
   - Allow Gradle to resolve and sync all dependencies.
4. **Run Application:**
   - Connect your Android device or start an Android Virtual Device (AVD).
   - Click **Run** (`Shift + F10`).

---

## 📄 License

This project is open-source and licensed under the [MIT License](LICENSE).
