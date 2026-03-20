<h1 align="center">FogMap Wiki</h1>

<p align="center">
    A SwiftUI-based iOS application that turns real-world exploration into a game by revealing the map as you move.
</p>

## Home

<p align="center">
    FogMap is a location-based exploration app where the world starts hidden — and only becomes visible as you explore it.
</p>

### Features

<ul>
    <li>Real-time map exploration</li>
    <li>Fog-of-war reveal system</li>
    <li>Automatic country detection</li>
    <li>Passport system (visited countries)</li>
    <li>Exploration stats tracking</li>
    <li>iCloud backup support</li>
    <li>Firebase Authentication (Email / Google / Apple)</li>
    <li>Dark / Light theme support</li>
</ul>

# Screenshots

Login:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/d50abf6f-b83e-4572-86b6-ebfd2aac0dc7" />
</p>

Signup:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/26ff7ca6-8e7a-4e19-a4b9-99c21555bd41" />
</p>

Map Exploration:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/7d80e28e-f869-4572-be66-1dd27509f8a7" />
</p>

Passport:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/1d41d73a-14e8-4d1b-896d-0436b9723e40" />
</p>

Leaderboard:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/43ccaae5-8bfc-4bd6-bf07-9d26f53eb597" />
</p>

Settings:
<p align="center">
    <img width="300" src="https://github.com/user-attachments/assets/a87c76bd-62f4-44a5-83a0-dada4024031f" />
</p>

# Project Structure

```
FogMap/
├── App/
│   └── FogMapApp.swift            # App entry point & Firebase setup
│
├── Managers/                      # App state & core logic
│   ├── AuthManager.swift          # Authentication state & session handling
│   └── LocationManager.swift      # Location tracking & updates
│
├── Models/                        # Data models
│   └── Country.swift              # Country model
│
├── Resources/                     # Static resources
│   ├── Preview Content/           # SwiftUI preview assets
│   ├── Assets.xcassets            # Images, colors
│   ├── countries                  # Country data (JSON / assets)
│   └── GoogleService-Info.plist   # Firebase configuration
│
├── Services/                      # External logic & data handling
│   ├── CloudBackupService.swift   # iCloud backup (CloudKit)
│   ├── CountryPolygonService.swift# Offline polygon detection (WIP)
│   ├── CountryService.swift       # CLGeocoder-based detection
│   └── UserService.swift          # Firestore user operations
│
├── Views/                         # SwiftUI UI layer
│   ├── Components/                # Reusable UI components
│   │   └── MapViewRepresentable.swift
│   │
│   ├── ContentView.swift          # Root TabView
│   ├── LeaderboardView.swift      # Leaderboard screen
│   ├── LoginView.swift            # Login screen
│   ├── MapView.swift              # Map screen
│   ├── PassportView.swift         # Passport & stamps
│   ├── SettingsView.swift         # App settings
│   └── SignupView.swift           # Signup screen
│
├── FogMap                         # App target
└── Info.plist                     # App configuration
```

# Installation Guide

## Requirements

<ul>
    <li>macOS (latest)</li>
    <li>Xcode 15+</li>
    <li>iOS 17+</li>
    <li>Swift 5.9+</li>
</ul>

## 1. Clone the repository

```bash
git clone https://github.com/Osman-Kahraman/FogMap.git
```

## 2. Open in Xcode

```
FogMap.xcodeproj
```

## 3. Configure Firebase

Follow these steps:
- Create Firebase project
- Add iOS app (Bundle ID must match)
- Download GoogleService-Info.plist
- Add it to project root
- Enable:
  - Authentication (Email / Google / Apple)
  - Firestore Database

## 4. Run the app

Run on simulator or real device.

# Authentication Flow

FogMap supports multiple authentication methods:

- Email / Password
- Google Sign-In
- Apple Sign-In

### Flow:

<p align="center">
  <b>Login View</b>
  <br>
  ↓
  <br>
  <b>AuthManager</b>
  <br>
  ↓
  <br>
  <b>Firebase Auth</b>
  <br>
  ↓
  <br>
  <b>Firestore (User Data)</b>
</p>

# Exploration System

FogMap uses a fog-of-war mechanic:

### Core idea:

```
User moves → coordinates saved → fog cleared
```

### Implementation:

<ul>
    <li>Map overlay draws fog texture</li>
    <li>Explored coordinates remove fog (masking)</li>
    <li>Radius-based reveal system</li>
</ul>

# Country Detection

FogMap detects visited countries using:

## 1. CLGeocoder

<ul>
    <li>Reverse geocoding</li>
    <li>Fast and simple</li>
    <li>Requires internet</li>
</ul>

## 2. Polygon Engine (Fallback)

<ul>
    <li>Offline support</li>
    <li>More accurate borders</li>
    <li>Uses country polygon data</li>
</ul>

# Passport System

<ul>
    <li>Each visited country is stored</li>
    <li>Displayed as visual stamps</li>
    <li>Synced with Firestore</li>
    <li>Animated unlock effect</li>
</ul>

#  iCloud Backup

FogMap supports iCloud sync:
<ul>
    <li>Stores unlocked locations</li>
    <li>Uses CloudKit</li>
    <li>Manual + auto sync options</li>
</ul>

<p align="center">
    ⚠️ Requires Apple Developer account
</p>

# Exploration Stats

FogMap tracks:
<ul>
    <li>Total countries visited</li>
    <li>Map explored percentage</li>
    <li>Travel progression</li>
</ul>

# Architecture Overview

<table align="center">
  <tr>
    <td align="center"><strong>Layer</strong></td>
    <td align="center"><strong>Responsibility</strong></td>
  </tr>
  <tr>
    <td align="center">Views</td>
    <td align="center">UI rendering</td>
  </tr>
  <tr>
    <td align="center">Managers</td>
    <td align="center">Business logic</td>
  </tr>
  <tr>
    <td align="center">Services</td>
    <td align="center">External systems</td>
  </tr>
  <tr>
    <td align="center">Models</td>
    <td align="center">Data structure</td>
  </tr>
</table>

# Contributing

Contributions are welcome!

### Steps
1. Fork repository
2. Clone your fork
3. Create a feature branch
4. Commit changes
5. Push
6. Open Pull Request

<h2 align="center">Contribution Guidelines</h2>

<ul align="center">
  <li>Follow SwiftUI best practices</li>
  <li>Keep commits clean and descriptive</li>
  <li>Test your changes</li>
  <li>Avoid unrelated changes in PRs</li>
</ul>
