

 # 🎮 PC Trophy

**Your PC Game Library. Your Achievements. Your Progress.**

PC Trophy is a Windows desktop application that brings a console-style gaming experience to PC players.

Organize your games, launch them from one place, track your playtime, unlock trophies, and earn XP as you progress through your gaming journey.

PC Trophy aims to support both classic PC games and modern releases, including portable and community-made game builds.

> **Project status:** version 1.0.0, under active testing. Some features are still being fixed (see [Known Issues](#-known-issues)).

---

## ✨ Features

### 🎮 Game Library

- Add PC games to your personal library.
- Launch games directly from PC Trophy.
- Support for portable, extracted, and community-made game builds.
- Your original game files and folder structure stay untouched.
- Track game launches and playtime.

### 🏆 Trophy System

- Bronze, Silver, Gold, and Platinum trophies.
- Automatic trophy detection through supported game-specific detector rules.
- Manual trophy unlocking (this option may change in future versions).
- Customizable game trophy lists using JSON files.
- Earn XP when trophies are unlocked.

> **Important:** Automatic trophy detection is not universally supported. It needs a reliable, game-specific detection rule. Unsupported, encrypted or unknown save formats are never treated as completed achievements.

### ⭐ XP & Level System

- Earn XP by unlocking trophies.
- Progress through 50 player levels.
- Higher levels require increasingly more XP.
- Unlock special account trophies when you reach a new level.

| Trophy   | XP  |
|----------|-----|
| Bronze   | 25  |
| Silver   | 50  |
| Gold     | 75  |
| Platinum | 100 |

### 📊 Player Profile & Statistics

- Local player profile.
- Player level and XP progress.
- Game library statistics.
- Playtime tracking.

### 🖼️ Game Artwork *(being fixed)*

- Search for game artwork through the Steam Store.
- Choose your own covers and screenshots.
- Downloaded artwork is cached locally.

### 🔍 Save File Finder *(being fixed)*

- Search common Windows save locations.
- List potential save and configuration files.
- Open the folder that contains a selected file.
- Never modifies your save files.

---

## 📸 Screenshots

Screenshots will be added soon.

---

## ⚠️ Important Limitations

PC Trophy is a local desktop application.

- Not every PC game exposes its achievements or progress through accessible save files.
- Automatic trophy detection depends on verified game-specific rules. It cannot reliably detect every in-game event, story completion or achievement.
- Some unofficial builds, portable games, encrypted saves and unsupported formats may need dedicated detection support.
- Playtime is tracked only for games launched from PC Trophy.
- Steam artwork lookup needs an internet connection.

---

## 🔒 Privacy

- Your library and profile are stored only on your computer.
- The only online feature is the optional artwork lookup. When you use it, the game names are sent to the Steam Store to find matching artwork.

---

## 💻 Requirements

- Windows 11 (the version it is built and tested on)
- Python 3.10 or newer
- Internet connection (only for the optional Steam artwork lookup)

---

## 🚀 Getting Started

1. Download the PC Trophy project.
2. Extract the ZIP archive.
3. Run `run.bat`.
4. Add your games to the library.
5. Start organizing your gaming collection.

---

## 🛠️ Building the EXE

To create a standalone executable:

1. Run `build_exe.bat`.
2. Wait for the build to finish.
3. Find the executable at `dist\PC-Trophy.exe`.

An internet connection may be needed to install the build dependencies.

---

## 💾 Local Data Storage

PC Trophy stores player information and game library data locally.

Main data location:

```
%APPDATA%\PCTrophy\
```

The `library.json` file contains your library and player profile.

> **Important:** Back up this folder before replacing or updating the application. Do not delete it when updating.

---

## 🐞 Known Issues

Version 1.0.0 is still being tested. Known problems being worked on:

- Artwork download and Save File Finder may fail.
- Playtime may be recorded incorrectly for games that start through a separate launcher.
- Some pages may not scroll when there is a lot of content.

If you find another problem, please open an issue.

---

## 📌 Project Status

**Current version: 1.0.0**

PC Trophy is under active development. The current priority is testing the existing features, improving reliability, fixing bugs and protecting user data. Features and compatibility may change in future releases.

---

## 🔮 Future Development

Planned improvements:

- Improved trophy detection.
- Better game compatibility.
- Enhanced player statistics.
- Improved user interface.
- More reliable game-time tracking.
- Additional customization options.

---

## 📜 License

License information has not been specified yet.

---

**PC Trophy — Play Games. Earn Trophies. Level Up.**