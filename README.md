# 🎲 Ludo Game UI - Flutter Application

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-3.35.6-02569B?style=for-the-badge&logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.9.2-0175C2?style=for-the-badge&logo=dart)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A pixel-perfect, feature-rich Ludo game interface built with Flutter**

[Features](#-features) • [Screenshots](#-screenshots) • [Installation](#-installation) • [Usage](#-usage) • [Architecture](#-architecture)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Architecture](#-architecture)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

This is a complete Ludo game UI implementation built with Flutter, featuring modern design principles, smooth animations, and an engaging user experience. The app includes 8 fully functional screens with turn-based gameplay, real-time chat, and comprehensive game statistics.

**Assignment Context:** This project was created as part of a Frontend Developer assignment for Hangoutclub, implementing 4 Figma screens and extending it with additional features to demonstrate Flutter expertise.

---
## Download or Share the App

You can download or share the latest build directly from the generated path:
build/app/outputs/flutter-apk/app-release.apk
File Size: 48.9 MB

---

## ✨ Features

### 🎮 Core Screens (Assignment Requirements)

| Screen | Description | Status |
|--------|-------------|--------|
| **Challenge & Connect** | Two challenge cards with entry coins and play buttons | ✅ Complete |
| **Loading Screen** | Animated opponent finding with rotating avatars | ✅ Complete |
| **Match Screen** | Player vs Player reveal with countdown timer | ✅ Complete |
| **Game Screen** | Full Ludo board with interactive dice rolling | ✅ Complete |

### 🌟 Additional Features (Beyond Assignment)

#### **Splash Screen**
- Animated logo with elastic scale animation
- Floating particle background effect
- Loading indicator
- Auto-navigation after 3 seconds

#### **Home Screen**
- Bottom navigation with 4 tabs
- User profile header with coins display
- Notification icon
- Quick play button
- Game mode selection cards

#### **Wallet Tab**
- Animated balance card with gradient
- Real-time coin counting animation
- Add Coins & Withdraw buttons
- Transaction history with icons
- Staggered list animations

#### **Leaderboard Tab**
- Top 3 players podium display
- Animated crown for #1 player
- Ranked player list (4-10)
- "YOU" indicator for current player
- Coin display for each player

#### **Profile Tab**
- User avatar with edit option
- Level and rank display
- Stats grid (4 metrics):
  - Games Played
  - Win Rate
  - Total Wins
  - Global Rank
- Achievement system (locked/unlocked)
- Settings panel with toggles
- Action buttons (Edit, Share, Logout)

#### **Advanced Game Features**
- ✅ **Turn-based system** with visual indicators
- ✅ **Real-time chat overlay** with slide animation
- ✅ **Custom dice roller** using CustomPainter
- ✅ **Quick emoji reactions** (6 emojis)
- ✅ **Dynamic board rendering** with fallback
- ✅ **Player turn highlights**
- ✅ **Animated dice rolling** with rotation

---

## 📱 Screenshots

### Main Flow
```
Splash → Home → Challenge → Loading → Match → Game
```

### All Screens
1. **Splash Screen** - Logo animation with particles
2. **Home Screen** - 4-tab navigation (Play, Wallet, Leaderboard, Profile)
3. **Challenge & Connect** - Two challenge cards with images
4. **Loading Screen** - Finding opponent with progress bar
5. **Match Screen** - Rocky VS Jullee with countdown
6. **Game Screen** - Full Ludo board with chat and dice
7. **Wallet Tab** - Balance card and transactions
8. **Leaderboard Tab** - Top players ranking
9. **Profile Tab** - User stats and settings

---

## 🛠 Tech Stack

### Framework & Language
- **Flutter** 3.35.6
- **Dart** 3.9.2

### Key Packages
- `dart:math` - Random number generation
- `dart:ui` - Blur effects (BackdropFilter)
- Built-in Flutter widgets (no external dependencies)

### Design Patterns
- StatefulWidget for interactive components
- AnimationController for smooth animations
- CustomPainter for custom graphics
- Responsive layouts using MediaQuery

---

## 💻 Installation

### Prerequisites
- Flutter SDK (3.35.6 or higher)
- Dart SDK (3.9.2 or higher)
- Android Studio / VS Code
- Android Emulator / Physical Device

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/ludo-game-ui.git
cd ludo-game-ui
```

### Step 2: Install Dependencies
```bash
flutter pub get
```

### Step 3: Add Assets
Create an `assets` folder in the project root and add the following images:

```
assets/
├── Ludo.png          # Game logo (150x150)
├── Background.png    # Blurred background
├── Dice.png          # Dice image
├── ludoboard.png     # Full ludo board (optional)
├── 01.png            # Player 1 avatar
├── 02.png            # Player 2 avatar
├── s.png             # Challenge card image 1
└── D.png             # Challenge card image 2
```

### Step 4: Update pubspec.yaml
```yaml
flutter:
  uses-material-design: true
  
  assets:
    - assets/Ludo.png
    - assets/Background.png
    - assets/Dice.png
    - assets/ludoboard.png
    - assets/01.png
    - assets/02.png
    - assets/s.png
    - assets/D.png
```

### Step 5: Run the App
```bash
# For Android Emulator
flutter run

# For Chrome (Web)
flutter run -d chrome

# For Windows
flutter run -d windows
```

### Step 6: Build APK (Optional)
```bash
flutter build apk --release
```
APK will be generated at: `build/app/outputs/flutter-apk/app-release.apk`

---

## 📁 Project Structure

```
ludo_game_ui/
├── lib/
│   └── main.dart                 # Main application file (all screens)
├── assets/
│   ├── Ludo.png
│   ├── Background.png
│   ├── Dice.png
│   ├── ludoboard.png
│   ├── 01.png
│   ├── 02.png
│   ├── s.png
│   └── D.png
├── android/                      # Android-specific files
├── ios/                          # iOS-specific files
├── web/                          # Web-specific files
├── pubspec.yaml                  # Dependencies and assets
└── README.md                     # This file
```

### Main Components (in main.dart)

| Component | Description |
|-----------|-------------|
| `LudoGameApp` | Root widget with MaterialApp |
| `SplashScreen` | Animated splash with particles |
| `HomeScreen` | Main navigation hub |
| `PlayTabContent` | Game modes and quick play |
| `WalletTab` | Balance and transactions |
| `LeaderboardTab` | Player rankings |
| `ProfileTab` | User stats and settings |
| `ChallengeConnectScreen` | Challenge cards |
| `LoadingScreen` | Opponent finding |
| `MatchScreen` | Player matchup reveal |
| `GameScreen` | Main gameplay screen |
| `DynamicDice` | Custom dice widget |
| `DicePainter` | CustomPainter for dice |
| `TrianglePainter` | CustomPainter for board |
| `ParticlePainter` | CustomPainter for particles |
| `ChatMessage` | Chat message model |

---

## ⚙️ Configuration

### Supported Platforms
- ✅ Android (API 21+)
- ✅ iOS (12.0+)
- ✅ Web (Chrome, Edge, Safari)
- ✅ Windows Desktop
- ✅ macOS Desktop
- ✅ Linux Desktop

### Screen Orientations
- Portrait (Recommended)
- Landscape (Supported with responsive layout)

### Minimum Requirements
- **Android:** API Level 21 (Lollipop 5.0)
- **iOS:** 12.0+
- **RAM:** 2GB minimum
- **Storage:** 100MB

---

## 🎮 Usage

### User Flow

1. **Launch App**
   - Splash screen appears with animated logo
   - Auto-navigates to Home after 3 seconds

2. **Home Screen**
   - Bottom tabs: Play, Wallet, Leaderboard, Profile
   - Tap "QUICK PLAY" for instant match
   - Or select "Classic Mode"

3. **Challenge Selection**
   - Choose from available challenges
   - View entry coins and rewards
   - Tap "Play Now" to start

4. **Finding Opponent**
   - Loading animation with rotating avatars
   - Progress bar shows matching progress
   - Auto-navigates when opponent found

5. **Match Preview**
   - See player avatars and names
   - Countdown timer (20 seconds)
   - Animated VS text
   - Auto-starts game after countdown

6. **Gameplay**
   - Tap dice to roll (when it's your turn)
   - Turn indicator shows current player
   - Tap chat icon to open/close chat
   - Send messages and emoji reactions
   - Dice rolls with smooth animation

### Interactive Elements

| Element | Action | Result |
|---------|--------|--------|
| Dice | Tap | Roll dice (your turn only) |
| Chat Icon | Tap | Open/close chat overlay |
| Emoji Buttons | Tap | Send quick reaction |
| Bottom Nav | Tap | Switch between tabs |
| Play Now | Tap | Start game flow |
| Avatar | Tap | View/edit profile |

---

## 🏗 Architecture

### Design Patterns Used

1. **Widget Composition**
   - Modular widget structure
   - Reusable components
   - Clear separation of concerns

2. **State Management**
   - StatefulWidget for local state
   - AnimationController for animations
   - setState for reactive updates

3. **Animation Architecture**
   - Single-responsibility controllers
   - Proper dispose management
   - Smooth 60fps animations

4. **Error Handling**
   - Image.asset with errorBuilder
   - Fallback UI for missing assets
   - Graceful degradation

### Key Classes

```dart
// Main App
LudoGameApp (StatelessWidget)
  └── MaterialApp
      └── SplashScreen (First Route)

// Navigation Structure
HomeScreen (StatefulWidget)
  ├── PlayTabContent
  ├── WalletTab
  ├── LeaderboardTab
  └── ProfileTab

// Game Flow
ChallengeConnectScreen → LoadingScreen → MatchScreen → GameScreen

// Custom Painters
- ParticlePainter (Splash particles)
- DicePainter (Dice dots)
- TrianglePainter (Board triangles)

// Models
- ChatMessage (Chat data)
```

---

## 🚀 Performance Optimizations

1. **Lazy Loading**
   - Images loaded on-demand
   - Widgets built only when visible

2. **Efficient Animations**
   - Single AnimationController per widget
   - Proper dispose() calls
   - 60fps target maintained

3. **Memory Management**
   - Controllers disposed properly
   - Image caching enabled
   - No memory leaks

4. **Responsive Design**
   - MediaQuery for dynamic sizing
   - LayoutBuilder for adaptive layouts
   - AspectRatio for consistent proportions

---

## 🐛 Known Issues & Limitations

1. **Asset Dependencies**
   - App requires 8 image assets
   - Fallback UI provided but not as polished

2. **Gameplay Logic**
   - Simplified turn system (demo only)
   - No actual piece movement
   - Chat messages not persisted

3. **Platform-Specific**
   - Best experience on mobile devices
   - Web version may have performance variations

---

## 🔮 Future Enhancements

### Planned Features
- [ ] Real multiplayer functionality
- [ ] Actual piece movement logic
- [ ] Game rules implementation
- [ ] Sound effects and music
- [ ] Haptic feedback
- [ ] Push notifications
- [ ] User authentication
- [ ] Cloud save/sync
- [ ] Multiple game modes
- [ ] Power-ups and boosters
- [ ] Tournament system
- [ ] Friend invites
- [ ] In-app purchases
- [ ] Analytics integration

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---


## 📊 Project Stats

![Lines of Code](https://img.shields.io/badge/Lines%20of%20Code-2500%2B-blue)
![Widgets](https://img.shields.io/badge/Custom%20Widgets-20%2B-green)
![Screens](https://img.shields.io/badge/Screens-8-orange)
![Animations](https://img.shields.io/badge/Animations-15%2B-purple)

---

<div align="center">

**Made with ❤️ using Flutter**

⭐ Star this repo if you found it helpful!

[Back to Top](#-ludo-game-ui---flutter-application)

</div>