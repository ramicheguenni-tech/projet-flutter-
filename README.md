# Eco Flame Game

A symbolic educational game about environmental protection, built with Flutter & Flame for Android & web.

## 🌱 Gameplay & Symbolism

- **You are a tiny spirit or leaf (player)**, moving through a polluted world.
- **Collect recyclables (♻️ or green leaves)** to heal the world and grow a central tree 🌳.
- **Avoid pollution clouds ☁️, smoke, and litter** which decrease the "Earth Health" meter.
- The central **tree grows** as you collect recyclables, symbolizing the planet's recovery through green actions.

## 🕹️ Controls

- **Touch/Swipe** (mobile/web): Drag your finger/mouse to move the spirit.
- **Collect** recyclables to increase score and health.
- **Avoid** pollution hazards!

## 🏆 Game Flow

- **Start screen**, **Pause menu**, and **Game Over** states.
- **Environment meter** (health bar): shrinks/grows based on your actions.
- Tree grows/withers based on overall health.
- Lose when health reaches 0.

## 📁 Folder Structure

```
lib/
  main.dart
  game/
    environment_game.dart
    components/
      player.dart
      pollution.dart
      recyclable.dart
      tree.dart
  ui/
    start_menu.dart
    pause_menu.dart
    game_over_menu.dart
assets/
  images/
    player.svg
    tree.svg
    pollution.svg
    recyclable.svg
pubspec.yaml
README.md
```

## 🚀 Running the Game

**Requirements:**
- [Flutter](https://flutter.dev/docs/get-started/install) (Stable, latest)
- Android Studio/VS Code

**Setup:**
1. Install Flutter and dependencies.
2. Run `flutter pub get`.
3. To play on **Android**:
    - Connect device/emulator.
    - Run: `flutter run`
    - Build APK: `flutter build apk`
4. To play on **web**:
    - Run: `flutter run -d chrome`
5. Debug using IDE’s built-in debugger.

**Asset Customization:**
- Assets are SVG files under `/assets/images/`. Replace these SVGs with your own art for a custom look!

## 💡 Expansion Ideas

- Add new types of pollution (plastic, e-waste, etc)
- More power-ups: e.g., renewable energy collectables
- Leaderboard or social sharing
- Fact popups about real-world eco actions

---

Made with [Flame](https://flame-engine.org/) and eco-conscious design!

