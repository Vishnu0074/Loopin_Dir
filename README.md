# Loopin 🎵

Loopin is a modern, minimal dark-themed music streaming application built with Flutter for Android and iOS. It provides music discovery, search, streaming, playlists, likes, listening history, personalized recommendations, user profiles, lyrics, background playback, queue management, and an immersive full-screen music player focused on a clean and distraction-free listening experience.

The application is powered by a dedicated backend that manages authentication, user accounts, playlists, likes, listening history, recommendations, statistics, and administrative controls. Loopin also includes a web-based management and control platform, allowing application and playback-related functionality to be managed centrally, with real-time synchronization between supported clients.

The current development focus is improving playback reliability and overall polish, including fixing authentication, next-track synchronization, WebSocket reliability, player layout and overlap issues, live synchronized lyrics, playlist actions, live likes, recommendations, and listening statistics. The long-term vision is to build a lightweight, personalized music platform that combines seamless streaming, intelligent discovery, synchronized lyrics, rich listening insights, and powerful centralized management.

---

## 📥 Downloads & Releases

Pre-built binaries are available on the **[GitHub Releases](https://github.com/)** section of the repository:

- 📱 **Android App (`.apk`)**: Download the latest release APK to install Loopin directly on your Android device.
- 💻 **IDE Extension (`.vsix`)**: Download the `loopin-vscode-x.x.x.vsix` package to use the companion player and real-time lyrics within your favorite IDE.

---

## 📱 Android App Installation (`.apk`)

1. Go to the **Releases** page on GitHub and download the latest `loopin.apk`.
2. Transfer or open the `.apk` file on your Android device.
3. If prompted, enable **"Install from unknown sources"** in your device settings.
4. Tap **Install** and launch **Loopin**.

---

## 📦 Extension Installation (`.vsix`)

You can install the extension in **VS Code**, **Cursor**, or **Google Antigravity IDE** using the `.vsix` file downloaded from the Releases tab.

### Method 1: Using the IDE UI (Easiest)

1. Download the latest `.vsix` file from the **GitHub Releases** page.
2. Open **VS Code**, **Cursor**, or **Antigravity IDE**.
3. Click on the **Extensions** icon in the Activity Bar on the left (`Ctrl+Shift+X` / `Cmd+Shift+X`).
4. Click the **`···`** (Views and More Actions) menu button at the top right of the Extensions panel.
5. Select **Install from VSIX...**.
6. Browse and select your downloaded `.vsix` file.
7. Once installation completes, click **Reload** or restart the IDE if prompted.

### Method 2: Via Command Palette

1. Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS) to open the Command Palette.
2. Type and select:
   ```text
   Extensions: Install from VSIX...
   ```
3. Select the downloaded `.vsix` file.

### Method 3: Via Terminal / CLI

Run the appropriate command in your terminal pointing to the downloaded `.vsix` file:

```bash
# For VS Code:
code --install-extension loopin-vscode-0.1.0.vsix

# For Antigravity IDE / Cursor:
cursor --install-extension loopin-vscode-0.1.0.vsix
```

---

## 🚀 How to Use

1. **Open the Loopin Player**:
   Click the Loopin icon on the Activity Bar (left sidebar) or run `Ctrl+Shift+P` → **Loopin: Focus Sidebar Player & Lyrics**.
2. **Log In**:
   Enter your Loopin username/email and password in the sidebar or run `Loopin: Login`.
3. **Start Listening**:
   Play a song on your Loopin Flutter App or Web Player. The IDE sidebar and status bar will automatically reflect live player state, progress, track art, queue, and real-time scrolling LRC lyrics.