# TETRIS

![TETRIS Cover](tetris_cover_630x500.png)

Classic arcade **TETRIS** game for Android built in **Android Studio** using **Java**, featuring **100 levels**, progressive drop speed, level-scaled scoring, high-score persistence, and programmatic tense background music.

---

## Features

* **100 Levels**: Progressively faster block falling speed as you clear lines and advance toward Level 100.
* **Classic 10x20 Grid**: Color-coded tetrominoes with left, right, rotate, and soft-drop controls.
* **Menus & Persistence**: Start menu, pause/resume toggle, game-over / completion screen, and automatic `BEST SCORE` saving via `SharedPreferences`.
* **Procedural Tense Music**: Real-time background rhythm and bass generated via `AudioTrack` that speeds up at higher levels.

---

## Tech Stack

* **Language**: Java (Java 11)
* **IDE**: Android Studio
* **UI & Rendering**: XML layouts (`activity_main.xml`) and custom `View` / `Canvas` drawing (`MainActivity.java`)
* **Audio**: Android `AudioTrack` procedural synthesis

---

## Build & Installation

1. Open the `Tetrsi` project in **Android Studio**.
2. Run **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** (or search `Build APK`).
3. Locate `app-debug.apk` in `app/build/outputs/apk/debug/` and install it on an Android emulator or device.

---

## Македонски преглед

Класична аркадна игра **TETRIS** за Android изработена во **Android Studio** со **Java**, со **100 левели**, забрзување со секој нов левел, зачувување на најдобар резултат (`BEST SCORE`) и тензична позадинска музика што го следи темпото на играта.

* **Контроли**: поместување лево/десно, ротирање, забрзано спуштање и пауза.
* **Поени и левели**: повеќе поени за исчистени линии на повисоки левели сѐ до завршување на сите 100 левели.
* **APK**: се генерира преку `Build APK(s)` во `app/build/outputs/apk/debug/app-debug.apk`.
