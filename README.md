# ☄️ Asteroid Radar

An Android app that shows the asteroids passing near Earth this week, plus NASA's picture of the day. Built with Kotlin as a Udacity Android Kotlin Nanodegree project.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

## 📱 Screenshots

<p align="center"><img src="screenshots/screen_1.png" width="200"/> <img src="screenshots/screen_2.png" width="200"/> <img src="screenshots/screen_3.png" width="200"/> <img src="screenshots/screen_4.png" width="200"/></p>

## ✨ Features

- List of near-Earth asteroids for the coming week, with a hazard indicator
- Asteroid details screen
- NASA Astronomy Picture of the Day
- Offline caching with Room
- Daily background refresh with WorkManager
- Filter by today, this week or saved

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Architecture | MVVM, Repository pattern |
| Jetpack | Navigation, LiveData, ViewModel, Room, WorkManager, Data Binding |
| Networking | Retrofit and Moshi |
| Images | Glide |

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Osama0habib/Asteroid.git
   ```
2. Open the project in **Android Studio**.
3. Let Gradle sync, then run it on an emulator or a device.

## 🔑 Configuration

Get a free key at [api.nasa.gov](https://api.nasa.gov/), then copy the example file and add your key:
```bash
cp secrets.properties.example secrets.properties
```

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
