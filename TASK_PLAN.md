# Task Plan: Make app Android-only and responsive for all phone screen sizes

## Information Gathered
- The app is a Flutter project currently targeting multiple platforms (android and ios).
- The main.dart does not contain platform-specific logic; it launches the app universally.
- The android/app/build.gradle.kts shows standard Android build config with no iOS exclusion.
- The login_screen.dart uses some fixed widths and sizes in logos and spacings which may limit responsiveness on various phone sizes.
- The UI partially supports responsiveness via SingleChildScrollView and maxWidth constraints but needs more dynamic layout and size adjustments.

## Plan

### 1. Improve Responsiveness in UI
- Refactor all main screen UIs starting from login_screen.dart:
  - Replace fixed width/height on logos and containers with dynamic sizing using MediaQuery or LayoutBuilder.
  - Use Flexible, Expanded, FractionallySizedBox, or AspectRatio widgets where appropriate.
  - Adjust font sizes and paddings to be relative or adaptive.
  - Ensure scrollability and usability on very small and very large device screens.
- Review commonly used widgets in lib/widgets and adjust for responsiveness globally if needed.

### 2. Android-only App Configuration
- In project config, focus on building only for Android by:
  - Ignoring ios/ folder when building or deploying, do not publish ios artifacts.
  - (Optional) Clean ios runner files if user wants to remove iOS platform support entirely.
- No special flutter config to exclude iOS platform inside main.dart is required unless platform-specific code exists.
- Document instructions to build/release only Android.

## Dependent Files to Edit
- lib/screens/login_screen.dart (primary)
- Other lib/screens/*.dart files (home_screen, profile_screen, progress_screen, modules_screen) may need similar refactor for responsiveness.
- Possibly lib/widgets/*.dart files for reusable responsive widget changes.
- Potential edits to pubspec.yaml or project config files for Android-only docs.

## Follow-up Steps
- After editing: run and test app on multiple Android device simulators/emulators with different screen sizes.
- Run flutter build commands to verify Android-only build.
- Optional cleanup of ios platform files if requested.

---

Please confirm the plan or provide any feedback before I proceed to create a TODO.md file and start editing the files step-by-step.
