<h1 align="center">🎬 RetroMovie</h1>

<p align="center">
  A clean, modern iOS movie discovery app — browse what's showing now, explore popular films, and dive into details, cast, and trailers.
</p>

<p align="center">
  <img src="screenshots/preview.png" alt="RetroMovie app preview" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-iOS-blue" alt="Platform">
  <img src="https://img.shields.io/badge/language-Swift-orange" alt="Swift">
  <img src="https://img.shields.io/badge/UI-SwiftUI-informational" alt="SwiftUI">
  <img src="https://img.shields.io/badge/architecture-MVVM-green" alt="MVVM">
</p>

---

## ✨ Features

- **Now Showing** — horizontally scrolling carousel of movies currently in theaters
- **Popular** — a vertical list of trending movies with IMDb rating, genre tags, and runtime
- **Movie Details** — full-screen poster header with a **Play Trailer** button
- **Rich Info** — length, language, and age rating at a glance
- **Description** — synopsis with an expandable *See more*
- **Cast** — actor photos and names
- **Watchlist** — bookmark movies to save them for later
- **Tab Navigation** — Home, Browse, and Saved tabs

## 📱 Screens

| Home | Movie Detail |
|------|--------------|
| Now Showing carousel + Popular list | Poster, trailer, genres, description, cast |

## 🛠 Tech Stack

- **Language:** Swift
- **UI:** SwiftUI
- **Architecture:** MVVM
- **Networking:** URLSession / async-await
- **Data source:** Movie API (e.g. TMDB)

## 📂 Project Structure

```
RetroMovie/
├── Models/          # Movie, Cast, Genre models
├── ViewModels/      # Business logic & state
├── Views/           # Home, Detail, and reusable components
├── Services/        # API / networking layer
├── Resources/       # Assets, colors, fonts
└── screenshots/     # README images
```

## 🚀 Getting Started

### Prerequisites

- macOS with **Xcode 15+**
- iOS 16.0+ simulator or device

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/RaajuPahlowan/RetroMovie.git
   ```
2. Open the project
   ```bash
   cd RetroMovie
   open RetroMovie.xcodeproj
   ```
3. Add your API key (if using a movie API such as TMDB) in your config file
   ```swift
   let apiKey = "YOUR_API_KEY"
   ```
4. Select a simulator and press **⌘ + R** to run.

## 🗺 Roadmap

- [ ] Search & filters
- [ ] Persistent watchlist
- [ ] Dark mode
- [ ] Offline caching
- [ ] iPad layout

## 🤝 Contributing

Contributions are welcome! Fork the repo, create a feature branch, and open a pull request.

## 👤 Author

**Raaju Pahlowan**

- GitHub: [@RaajuPahlowan](https://github.com/RaajuPahlowan)
- Blog: [dev.to/raajupahlowan](https://dev.to/raajupahlowan)

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

> Movie posters and trademarks shown in the preview belong to their respective owners and are used for demonstration only.
