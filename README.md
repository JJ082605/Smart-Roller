<div align="center">

<img src="App/ICON.jpg" width="140" alt="Smart-Roller logo"/>

# Smart-Roller

**A smart toilet-paper holder built for the RoboRAVE robotics competition.**

It keeps track of how much paper is left, plays relaxing music while you use it, and plays wood-chopping sounds if you take too much.

![ESP32](https://img.shields.io/badge/ESP32-Dev%20Module-E7352C?logo=espressif&logoColor=white)
![Mixly](https://img.shields.io/badge/Mixly-2.0-4C9AFF)
![MIT App Inventor](https://img.shields.io/badge/MIT%20App%20Inventor-Android-A4C639?logo=android&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Bluetooth-Serial-0082FC?logo=bluetooth&logoColor=white)

[Watch the video](#-introduction-video) · [Features](#-features) · [How it works](#-how-it-works) · [Getting started](#-getting-started) · [Posters](#-posters)

</div>

---

## 🎬 Introduction video

<div align="center">

[![Smart-Roller team project introduction](https://img.youtube.com/vi/DpkYuB1YJyc/maxresdefault.jpg)](https://www.youtube.com/watch?v=DpkYuB1YJyc)

*Click the image to watch it on YouTube.*

</div>

## ✨ Features

| | Feature | What it does |
|---|---|---|
| 📊 | **Keeping tabs** | Measures how much paper is left on the roll and sends the readings to the phone app, so you don't run out without warning. |
| 🪓 | **Never waste** | If you pull off too much paper, the holder plays wood-chopping sounds as a friendly reminder to save trees. |
| 🎵 | **Soothing soundscape** | A built-in speaker plays calm music while you're taking care of business. |

## ⚙️ How it works

```
 Ultrasonic sensor ─┐                    ┌─► 8×8 LED matrix (status)
                    ├─► ESP32 ──────────┼─► YX5300 MP3 module ─► speaker
 Sensor inputs ─────┘   (Mixly blocks)   └─► Bluetooth "GWS_BT" ─► Android app
```

**Hardware**
- **ESP32 Dev Module**: the main controller
- **Ultrasonic distance sensor**: measures the roll so the robot knows how much paper is left
- **YX5300 UART MP3 module + speaker**: plays the music and the wood-chopping sound
- **8×8 LED matrix**: shows the current status
- Aluminum-extrusion and acrylic frame

**Software**
- **Robot firmware** is written in Mixly 2.0 block code (`GWS_1031.mix`). It reads the sensors, decides when to play which sound, and sends data over Bluetooth Serial as the device `GWS_BT`.
- **Companion app** is built with [MIT App Inventor](https://appinventor.mit.edu/) (`GWS_1031.aia`). It connects to the robot over Bluetooth and shows the live readings.

## 🚀 Getting started

**Install the app (Android)**
1. Download [`App/GWS_1031.apk`](App/GWS_1031.apk) to your phone and install it. You may need to allow installs from unknown sources.
2. Pair your phone with the Bluetooth device **`GWS_BT`**.
3. Open **Smart Roller** and connect to `GWS_BT` from the app.

**Edit the app**
- Go to [MIT App Inventor](https://ai2.appinventor.mit.edu/) and choose **Projects → Import project (.aia)**, then pick [`App/GWS_1031.aia`](App/GWS_1031.aia).

**Flash the robot**
1. Open [`Robots Software/GWS_1031.mix`](Robots%20Software/GWS_1031.mix) in **Mixly 2.0** with the board set to **Arduino ESP32 → ESP32 Dev Module**.
2. Copy the two audio files onto the YX5300's micro-SD card, keeping their numbered names:
   - `001流水音樂.MP3`: flowing-water music (the relaxing track)
   - `002 砍樹一下.wav`: the wood-chopping sound
3. Upload to the ESP32.

## 📁 Repository layout

```
.
├── App/
│   ├── GWS_1031.aia        # MIT App Inventor source
│   ├── GWS_1031.apk        # Installable Android app
│   └── ICON.jpg            # App icon / logo
├── Posters/
│   ├── A1 Flyers/          # Chinese, English, Japanese
│   └── A4 Poster/          # Japanese, English, Chinese
└── Robots Software/
    ├── GWS_1031.mix        # Mixly firmware for the ESP32
    ├── 001流水音樂.MP3      # Relaxing music
    └── 002 砍樹一下.wav     # Wood-chopping sound
```

## 🖼️ Posters

We made posters in three languages: English, Chinese and Japanese.

### A1 flyers

| English | 中文 | 日本語 |
|:---:|:---:|:---:|
| <img src="Posters/A1%20Flyers/02English.png" width="260" alt="English A1 flyer"/> | <img src="Posters/A1%20Flyers/01Chinese.png" width="260" alt="Chinese A1 flyer"/> | <img src="Posters/A1%20Flyers/03Japanese.png" width="260" alt="Japanese A1 flyer"/> |

### A4 posters

| English | 中文 | 日本語 |
|:---:|:---:|:---:|
| <img src="Posters/A4%20Poster/02English.png" width="260" alt="English A4 poster"/> | <img src="Posters/A4%20Poster/03Chinese.png" width="260" alt="Chinese A4 poster"/> | <img src="Posters/A4%20Poster/01Japanese.png" width="260" alt="Japanese A4 poster"/> |

## 🏆 About RoboRAVE

[RoboRAVE International](https://stemworks.wested.org/program/roborave-international/) ("Robots Are Very Educational") is a robotics competition for school teams that design, build and program their own robots. Each country runs its own events and picks its own challenges. Smart-Roller was our team's entry.
