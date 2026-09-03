> [!WARNING]
> **This repo is outdated and no longer maintained.**
> It targets the iOS 17 SwiftUI MapKit API (`MapMarker`, `MapAnnotation`).
> For a current example — live location with `CLLocationUpdate.liveUpdates()`,
> tap-to-drop destinations, and drawn walking routes with `MKDirections` — see
> **[MapRouteDemoApp_SwiftUI](https://github.com/NDCSwift/MapRouteDemoApp_SwiftUI)**.

---

# 🗺️ SwiftUI MapKit Example

A SwiftUI app demonstrating the native `Map` view — dropping pins, centering on user location, and customizing map content using the modern SwiftUI MapKit API.

---

## 🤔 What this is

This project shows how to use SwiftUI's `Map` view (introduced in iOS 17) with `MapMarker`, `MapAnnotation`, and camera position control. It covers adding pins at coordinates, following the user's location, and switching map styles — all without UIKit bridging.

## ✅ Why you'd use it

- **Map view** — native SwiftUI map with no `UIViewRepresentable` needed
- **MapMarker / MapAnnotation** — drop pins and custom annotation views
- **Camera position** — control the visible region with `MapCameraPosition`
- **User location** — display and follow the user's current position
- **Map styles** — standard, satellite, and hybrid display options

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/h5yLPYU6W8A)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@noahdoescoding).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SwiftUIMapKitExample.git
cd SwiftUIMapKitExample
```

### 2. Open in Xcode
- Double-click `MapKitSwiftuiExample.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.MapKitExample`).

---

## 🛠️ Notes

- `NSLocationWhenInUseUsageDescription` must be in Info.plist to show user location.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 17+ (SwiftUI Map API)
- Xcode 15+
- Swift 5.9+

---

📺 [Watch the guide on YouTube](https://youtu.be/h5yLPYU6W8A)
