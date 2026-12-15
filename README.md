# StudyTasker

**Student Life & Course Management App** built with Flutter.

StudyTasker keeps your class timetable, assignments, quizzes, class notes and exam dates in one offline Android app, with reminders before anything is due.

🌐 **Website & download:** https://YOUR-PROJECT.vercel.app  <!-- replace after deploying -->

## Features

- **Smart timetable builder**: weekly class slots with room numbers or online meeting links
- **Tasks & quizzes tracker**: due dates, countdowns and swipe-to-finish cards
- **Class notes hub**: lecture summaries and links per course, with search and copy
- **Exams hub**: midterm and final dates, times and rooms
- **Local reminders**: separate alerts for classes, assignments, quizzes and exams, with adjustable advance timing
- **Light & Carbon Dark themes**
- **Fully offline**: data stored on-device with SQLite

## Tech stack

Flutter · Dart · Provider · sqflite · shared_preferences · flutter_local_notifications · timezone · intl · google_fonts

## Project structure

```
lib/
  database/   SQLite helper
  models/     subject, schedule block, assignment, quiz, exam, class note
  services/   notification service
  theme/      app theme + theme controller
  views/      screens (home, schedule, assignments, notes, exams, settings)
  widgets/    cards and bottom sheets
website/      HTML + CSS website (deployed on Vercel)
  index.html        the page
  style.css         all styles and animations
  downloads/        StudyTasker.apk
```

## Run locally

```bash
flutter pub get
flutter run
```

## Build the APK

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

## Preview the website locally

Open `website/index.html` in your browser. No server or build step is needed.

## Author

**Faizan Malik** ([@MrFaizan44](https://github.com/MrFaizan44))
