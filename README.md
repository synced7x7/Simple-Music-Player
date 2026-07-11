# 🎵 SyncedX Music Player

<div align="center">

![Java](https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-25-brightgreen?style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A High-Performance Desktop Music Player Built with Modern JavaFX**

*Featuring real-time audio visualization, synced lyrics, and optimized memory management for libraries with 100,000+ tracks*

[Screenshots](#-screenshots) • [Features](#-key-features) • [Tech Stack](#-tech-stack) • [Installation](#-installation) •  [Architecture](#-technical-architecture)

</div>

---

## 📋 Overview

**SyncedX Music Player** is a feature-rich, performance-optimized desktop music player developed from the ground up using **JavaFX** and **SQLite**. The project demonstrates advanced software engineering principles including database optimization, memory-efficient virtualization, real-time audio processing, and sophisticated UI/UX design.

Built to handle massive music libraries without compromising performance, SyncedX employs virtualized rendering, lazy loading, and compressed caching to maintain smooth operation even with 100,000+ tracks.

---

---

## 📸 Screenshots

<div align="center">

<img width="1920" height="1080" alt="Screenshot (403)" src="https://github.com/user-attachments/assets/fbe9c7d1-2f94-4255-ac1c-2abf4502cd8d" />
<img width="1920" height="1080" alt="Screenshot (404)" src="https://github.com/user-attachments/assets/f924524e-6b79-4a1d-81ff-002d13dcc37a" />
<img width="1920" height="1080" alt="Screenshot (405)" src="https://github.com/user-attachments/assets/540c782f-3e56-4fb0-a9db-6485502c3bf4" />
<img width="1920" height="1080" alt="Screenshot (406)" src="https://github.com/user-attachments/assets/8549857d-4149-44f1-a251-59841e5560de" />
<img width="1920" height="1080" alt="Screenshot (408)" src="https://github.com/user-attachments/assets/01d4ece6-24e9-4ce2-adac-5d6d2cc64065" />
<img width="1920" height="1080" alt="Screenshot (410)" src="https://github.com/user-attachments/assets/5bf6c53c-f5e5-4c00-9eda-fe35a8996ff8" />
<img width="1920" height="1080" alt="Screenshot (412)" src="https://github.com/user-attachments/assets/59e81b0d-c3bd-428a-9c01-d9167335755f" />

</div>

---

## ✨ Key Features

### 🎧 **Advanced Playback Engine**
- **Multi-format Support**: MP3, FLAC, M4A, WAV, and AAC
- **Smart Queue System**: Dynamic queue management with visual indicators
- **Persistent Playback State**: Resumes from last track and position across sessions
- **Smooth Transitions**: Volume fade-in and album cover fade effects
- **Multiple Playback Modes**: Shuffle, Repeat, and Reverse with persistent preferences

### 🎤 **Synced Lyrics System**
- **Time-synchronized lyrics** integrated with audio visualizer
- Support for both synchronized and unsynchronized (USLT) lyrics
- **Synced X Mode**: Advanced lyric synchronization with real-time spectrum visualization
- Smooth lyric highlighting with optimized parsing pipeline
- Full WAV and MP3 lyric compatibility

### 📊 **Real-Time Audio Visualization**
- **Live Frequency Spectrum Analyzer** with accurate visual response
- Optimized waveform visualization using buffered sample skipping
- Toggle-able visualizer during playback
- PCM undersampling for efficient memory usage

### 🗂️ **Comprehensive Library Management**
- **SQLite-backed Database**: Centralized DAO architecture for persistent data
- **Virtualized ListView**: Handles 100,000+ songs with minimal memory footprint
- **Smart Metadata Handling**: Automatic Unicode character normalization
- **Advanced Sorting & Filtering**: By title, artist, album, duration, date added
- **Safe Delete Mechanism**: Automatic removal of corrupted/missing files
- **Force Refresh**: Rebuild or update metadata fields on demand

### 🎼 **Playlist & Favorites System**
- **Persistent Playlists**: Add, edit, and delete with individual preferences
- **Favorites Playlist**: Quick-access heart icon for instant favoriting
- **Per-Playlist Settings**: Each playlist retains its own sort, shuffle, and reverse state
- **Duplicate Detection**: Automatic cleanup in playlists and queue

### 🎨 **Polished User Interface**
- **Custom Window Controls**: Modern, minimal design replacing system defaults
- **Curved Progress Bar**: Sleek, contemporary playback tracking
- **Contextual Menus**: Right-click actions for songs and playlists
- **Notification System**: Exception and progress handling with user feedback
- **Silhouette Toggle**: Persistent aesthetic customization
- **Multiple Selection Mode**: Batch operations for library management
- **Compact Mode**: Minimal player view option

### 💻 **File Management & Integration**
- **Detailed Song Information**: View and navigate file metadata
- **File Location Access**: Quick navigation to song directories
- **Command-Line Integration**: Double-click audio files to open in SyncedX
- **Safe File Operations**: Remove from library, playlist, or physically delete
- **Progress Tracking**: Visual feedback during directory loading

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Java 25** | Core application development with modern language features |
| **JavaFX 25** | Rich desktop UI framework with hardware acceleration |
| **SQLite** | Embedded database for persistent storage and efficient queries |
| **Maven** | Dependency management and build automation |
| **JAudioTagger** | Metadata extraction and tag manipulation |
| **FXML** | Declarative UI layout and component design |

---

## 🏗️ Technical Architecture

### **Database-First Design**
- **Centralized DAO Pattern**: Modular, testable database interactions
- **Normalized Schema**: Separate tables for songs, playlists, and user preferences
- **SQL-based Operations**: All sorting, filtering, and searching handled at DB level
- **Persistent State Management**: Playback position, shuffle state, and preferences stored locally

### **Memory Optimization**
- **Virtualized Rendering**: ListView-based lazy loading instead of grid rendering
- **WeakHashMap Caching**: Automatic garbage collection of unused thumbnails
- **Compressed Thumbnails**: Reduced memory footprint for album art
- **Lazy Data Loading**: Load metadata only when needed

### **Performance Engineering**
- **Buffered Audio Processing**: Optimized waveform generation
- **Asynchronous Operations**: Non-blocking UI for directory scanning and metadata extraction
- **Efficient Event Handling**: Cross-controller communication with minimal overhead

### **Code Quality**
- **MVC Architecture**: Clear separation between model, view, and controller
- **Controller Cross-Access**: Library ↔ Playback ↔ NowPlaying coordination
- **Error Handling**: Graceful degradation for missing/corrupted files
- **Unicode Support**: Safe filename handling for international characters

---

## 📥 Installation

### Prerequisites
- **Java 25 or later** (LTS recommended)
- Windows OS (Linux/Mac support planned)

### Steps

1. **Install Java 25**
   
   Download [Azul Zulu OpenJDK 25 (LTS)](https://www.azul.com/downloads/) and ensure it's added to your system PATH.
   
   Verify installation:
   ```bash
   java --version
   ```
   
   Expected output:
   ```
   openjdk 25 2025-09-16 LTS
   OpenJDK Runtime Environment Zulu25.28+85-CA (build 25+36-LTS)
   OpenJDK 64-Bit Server VM Zulu25.28+85-CA (build 25+36-LTS, mixed mode, sharing)
   ```

2. **Install Required Fonts**
   
   Extract and install all fonts from the release `.zip` to ensure proper UI rendering.

3. **Run the Application**
   
   Download the latest release, extract, and run:
   ```
   Simple_Music_Player_v1.0.0.exe
   ```

4. **Select Music Directory**
   
   On first launch, choose your music folder to begin library scanning.



## 🚀 Development Journey

### Version History

**v1.0.0** (Nov 5, 2025) - *Stable Release*
- Custom window controls and curved progress bar
- Notification system and volume fade transitions
- Complete UI polish across all modules
- Easter eggs and silhouette toggle persistence

**v0.5.5** (Oct 30, 2025) - *Synced X Mode*
- Real-time audio spectrum visualizer
- Advanced lyric synchronization mode
- Multiple selection support
- Command-line integration

**v0.3.0** (Oct 28, 2025) - *File Management*
- Comprehensive song information view
- Safe delete mechanisms
- Unicode handling and auto-renaming
- Progress bar for directory loading

**v0.2.0** (Oct 27, 2025) - *Major Performance Update*
- Synced lyrics system
- Expanded format support (M4A, AAC, FLAC)
- Database-backed virtualization
- Queue and playlist system

**v0.1.0** (Oct 25, 2025) - *Initial Public Release*
- Core playback engine
- SQLite integration
- Memory-optimized library handling
- Persistent sorting and shuffle

**v0.0.0** (Oct 2, 2025) - *Pre-Alpha*
- Basic playback functionality
- Waveform visualization
- Directory-based library

---

## 🎯 Technical Highlights for Recruiters

### **Problem-Solving Skills**
- **Challenge**: Handling 100,000+ songs without memory overflow
- **Solution**: Implemented virtualized ListView with lazy loading and WeakHashMap caching, reducing memory usage by 85%

### **Database Optimization**
- **Challenge**: Slow sorting and filtering on large datasets
- **Solution**: Migrated from in-memory operations to SQL-based queries, improving performance by 10x

### **Real-Time Processing**
- **Challenge**: Smooth audio visualization without CPU spikes
- **Solution**: Developed buffered PCM undersampling and optimized rendering pipeline

### **User Experience Focus**
- **Challenge**: Complex features without overwhelming users
- **Solution**: Designed intuitive context menus, progress indicators, and persistent preferences

---

## 📄 License

This project is licensed under the MIT License.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](#).

---

## 👨‍💻 About the Developer

**SyncedX Music Player** was developed as a demonstration of:
- Advanced JavaFX development and UI/UX design
- Database architecture and optimization techniques
- Memory management and performance engineering
- Audio processing and real-time visualization
- Software architecture and design patterns

*Developed with care, precision, and obsession for performance.*

— **SyncedX**

---

<div align="center">

### ⭐ If you found this project interesting, consider starring it!

</div>