<div align="center">
  <img src="Recursos/Logo/logoSinFondo.png" alt="LaLiga Insight logo" width="180" />
  <h1>LaLiga Insight</h1>
  <p><strong>Football statistics, player comparisons and fan interaction in one Android app.</strong></p>
  <p>
    <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" />
    <img alt="Android" src="https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white" />
    <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" />
    <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=black" />
    <img alt="Retrofit" src="https://img.shields.io/badge/Retrofit-REST%20API-009688" />
  </p>
  <p><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#architecture">Architecture</a> · <a href="#getting-started">Getting started</a> · <a href="#authors">Authors</a></p>
</div>

## Overview

**LaLiga Insight** is a native Android application designed to make Spanish first-division football statistics accessible to fans through an intuitive, visual interface. It combines sports data from external REST APIs with user accounts, community ratings and social features backed by Firebase.

Developed by two DAM students as their final intermodular project at IES Gabriel García Márquez, the app brings together mobile development, software design, asynchronous networking and cloud-based data persistence. The original academic project was completed in May 2026.

## Features

| Area | Functionality |
| --- | --- |
| Teams & players | Browse clubs, squads, player profiles, team details and match history. |
| Competition | Explore league standings, top scorers and fixtures grouped by matchday. |
| Player comparison | Select two players and compare available performance statistics using dynamic visual bars. |
| Community ratings | Rate teams and players from one to five stars and view aggregated community ratings. |
| Authentication | Register and sign in with email/password or Google using Firebase Authentication. |
| User profiles | Customize a username, profile image and favorite club. |
| Social features | Search for users, send and manage friend requests, view other profiles and receive in-app notifications. |

## Screenshots

<div align="center">
  <table>
    <tr>
      <th>Teams</th>
      <th>Team details</th>
      <th>Squad</th>
    </tr>
    <tr>
      <td><img src="docs/screenshots/teams.png" alt="Teams screen" width="210" /></td>
      <td><img src="docs/screenshots/team-details.png" alt="Team details screen" width="210" /></td>
      <td><img src="docs/screenshots/squad.png" alt="Squad screen" width="210" /></td>
    </tr>
    <tr>
      <th>Player profile</th>
      <th>Standings</th>
      <th>Top scorers</th>
    </tr>
    <tr>
      <td><img src="docs/screenshots/player-details.png" alt="Player profile screen" width="210" /></td>
      <td><img src="docs/screenshots/standings.png" alt="League standings screen" width="210" /></td>
      <td><img src="docs/screenshots/top-scorers.png" alt="Top scorers screen" width="210" /></td>
    </tr>
    <tr>
      <th>Matchdays</th>
      <th>Player selection</th>
      <th>Statistical comparison</th>
    </tr>
    <tr>
      <td><img src="docs/screenshots/matchdays.png" alt="Matchday fixtures screen" width="210" /></td>
      <td><img src="docs/screenshots/player-comparison.png" alt="Player comparison screen" width="210" /></td>
      <td><img src="docs/screenshots/comparison-stats.png" alt="Comparison statistics screen" width="210" /></td>
    </tr>
  </table>
</div>

*Screenshots from the original May 2026 project report. Football data and squad membership may differ from the current season.*

## Technology stack

| Technology | Purpose |
| --- | --- |
| Kotlin | Native Android application logic |
| Jetpack Compose & Material 3 | Declarative UI and reusable interface components |
| AndroidX ViewModel | Screen state and data management in selected features |
| Retrofit & Gson | REST API communication and JSON deserialization |
| Kotlin Coroutines | Asynchronous network and Firebase operations |
| Firebase Authentication | Email/password and Google authentication |
| Cloud Firestore | User profiles, social relationships, ratings and player-image metadata |
| Firebase Storage | Player and user profile images |
| Coil | Remote image loading in Compose |
| Gradle | Build and dependency management |
| Figma, Trello & GitHub | Prototyping, task planning and collaborative version control |

**Data sources:** [Football-Data.org](https://www.football-data.org/) supplies the main competition data, while [TheSportsDB](https://www.thesportsdb.com/) provides supplementary player information where available.

## Architecture

The project uses a package-based architecture with ViewModels and repositories in selected features. The UI is primarily implemented in Jetpack Compose, with navigation coordinated by `MainActivity` through observable state. It separates interface components, data models, external API clients and Firebase access without claiming a strict Clean Architecture implementation.

```mermaid
flowchart TD
    UI["Compose UI / MainActivity"] --> VM["ViewModels"]
    UI --> R["Repositories / authentication"]
    VM --> R
    VM --> F["Firebase services"]
    R --> API["Retrofit clients"]
    R --> F
    UI --> API
    API --> FD["Football-Data.org"]
    API --> SD["TheSportsDB"]
    F --> AUTH["Authentication"]
    F --> FS["Cloud Firestore"]
    F --> ST["Cloud Storage"]
```

*Simplified overview of the application's data flow; not an exhaustive dependency graph.*

### Package structure

```text
app/src/main/java/com/example/laligainsight/
├── api/              # Retrofit clients, endpoints and data parsing
├── autenticacion/    # Authentication and user repository
├── fuentes/          # Typography
├── iu/               # Compose screens and reusable UI components
├── modelo/           # Domain and API response models
├── repository/       # Football data and community ratings
├── viewmodel/        # Standings, scorers and player-image state
└── MainActivity.kt   # Entry point and state-based navigation
```

### UML diagram

[![LaLiga Insight UML diagram](docs/diagrams/laliga-insight-uml.svg)](docs/diagrams/laliga-insight-uml.svg)

[Open the full-resolution UML diagram](docs/diagrams/laliga-insight-uml.svg) to explore the main classes and components.

## Getting started

### Prerequisites

- Android Studio with Android SDK 36 installed.
- JDK 17 or newer compatible with the project's Gradle configuration (JDK 21 was used for the verified debug build).
- An emulator or physical Android device running Android 7.0 (API 24) or higher.
- A Football-Data.org API token and access to a configured Firebase project.
- An internet connection for sports data and cloud services.

### 1. Clone the repository

```bash
git clone https://github.com/ElPetolo/LaLiga-Insight.git
cd LaLiga-Insight
```

Open the root folder in Android Studio.

### 2. Configure the Football-Data API

Create an account at [Football-Data.org](https://www.football-data.org/) and obtain an API token. Add the following line to the `local.properties` file in the project root (keep the existing Android SDK settings):

```properties
FOOTBALL_API_KEY=YOUR_API_TOKEN
```

Gradle reads this value and exposes it through `BuildConfig.FOOTBALL_API_KEY`. The local properties file is excluded from Git. Never commit your token.

### 3. Configure Firebase

For an independent development environment, register an Android app with application ID `com.example.laligainsight` in your own Firebase project and place its `google-services.json` in `app/`, replacing the existing project configuration locally if necessary.

- Enable Email/Password and Google sign-in in Firebase Authentication. Register the required SHA fingerprints for your debug signing certificate and refresh the configuration file for Google sign-in.
- Create a Cloud Firestore database and configure appropriate authenticated access rules for the user and ratings data.
- Configure Cloud Storage and its access rules for profile and player images.
- Player photos depend on the `player_images` collection (`playerName`, `teamName`, `imageUrl`) and valid image URLs. An independent Firebase project will not automatically contain the original image dataset.

The original cloud dataset and deployed security rules are not supplied as a reproducible Firebase setup in this repository. A fresh Firebase project therefore requires additional data and rules configuration for the full social and image experience. Do not deploy permissive public write rules.

### 4. Build and run

Sync the Gradle project in Android Studio, choose a device and run the `app` configuration. To build a debug APK from a terminal:

```bash
# Linux / macOS
./gradlew :app:assembleDebug
```

```powershell
# Windows
.\gradlew.bat :app:assembleDebug
```

The debug APK is generated under `app/build/outputs/apk/debug/`.

## Development process & testing

The project was developed incrementally using a Scrum-inspired workflow. Weekly tasks were organized with Trello, initial interfaces were prototyped in Figma, and GitHub was used to collaborate and track changes.

The original project report documents manual functional and informal usability testing covering:

- Navigation between screens and team/player data visualization.
- Player comparison and community ratings.
- Registration, login, session persistence and user profiles.
- Friend requests, friend lists and notifications.
- Chronological match ordering and matchday grouping.

A later credential-management update ([PR #26](https://github.com/ElPetolo/LaLiga-Insight/pull/26)) was compiled and manually tested. This is not a claim of comprehensive automated test coverage or a full security audit.

## Limitations & roadmap

The app was built as an academic project. API rate limits and data availability constrain some statistics, and cloud quotas affect scalability. Player photos may be missing when the image dataset is not updated for new squads.

Potential improvements include:

- Synchronize player photos using stable identifiers instead of name matching.
- Add caching and improve automated unit and integration test coverage.
- Introduce a server-side API proxy so provider credentials are not embedded in the Android APK. The current local configuration prevents committing the token, but does not protect it against extraction from a compiled app.
- Extend the app to more football competitions.
- Add match prediction using machine learning and push notifications with Firebase Cloud Messaging.

## Authors

| Developer | GitHub |
| --- | --- |
| César Alonso Escudero | [@cesaralonso15](https://github.com/cesaralonso15) |
| Héctor Cuéllar | [@ElPetolo](https://github.com/ElPetolo) |

**Academic project:** Higher Technician in Multiplatform Application Development (DAM) · IES Gabriel García Márquez · 2026.  
**Project tutor:** Fabián Rodríguez Granada.

This is an independent educational project, not an official LaLiga product. Football data, club crests and player imagery belong to their respective providers or rights holders.
