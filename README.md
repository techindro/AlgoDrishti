<div align="center">

# AlgoDrishti

**Interactive, Step-by-Step Visual Engine for Data Structures, Algorithms & Neural Networks**

[![Platform](https://shields.io)](https://android.com)
[![UI](https://shields.io)](https://android.com)
[![Language](https://shields.io)](https://kotlinlang.org)
[![Offline](https://shields.io)](#)
[![License](https://shields.io)](LICENSE)

</div>

---

## Overview

**AlgoDrishti** replaces passive code memorization and static textbook diagrams with real-time, interactive visual execution. Built natively for Android, it enables students and engineers to inspect every state transition in sorting, searching, and neural network forward passes at 60fps—completely offline.

## Core Capabilities

| Module | Capabilities | Engine |
| :--- | :--- | :--- |
| **DSA Visualizers** | Step-by-step execution of Bubble Sort, Selection Sort, and Binary Search with live pointer tracking and array swaps. | Pure Java (`SortEngine`, `SearchEngine`) |
| **AI & Neural Visuals** | Real-time visualization of data propagation across Input, Hidden, and Output layers during a forward pass. | Pure Java (`NeuralEngine`) + Compose Canvas |
| **Custom Sandbox** | Input custom comma-separated datasets to test edge cases and observe algorithmic behavior dynamically. | Kotlin State Management |
| **Playback Engine** | Granular execution control with Play, Pause, Single-Step Forward, Reset, and `1x` / `2x` speed toggles. | Kotlin Coroutines |
| **Revision Cheat-Sheets** | Concise exam and interview reference cards detailing Time Complexity, Space Complexity, and core intuition. | Material 3 UI |

## System Architecture

AlgoDrishti separates deterministic algorithm state generation (Pure Java) from reactive UI rendering (Kotlin + Jetpack Compose):

```text
┌──────────────────────────────────────────────────────────┐
│                     USER INPUT LAYER                     │
│          Custom Arrays • Target Values • Topic           │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                 PURE JAVA ALGORITHM ENGINE               │
│   Generates immutable step-by-step execution snapshots   │
└──────────────┬─────────────────────────────┬─────────────┘
               │                             │
               ▼                             ▼
┌────────────────────────────┐ ┌───────────────────────────┐
│   COMPOSE ANIMATION STAGE  │ │   CONTEXT & CHEAT-SHEET   │
│  Bars • Pointers • Nodes   │ │  Live Step Logs • Big-O   │
└────────────────────────────┘ └───────────────────────────┘
```

## Project Structure

```text
com.algodrishti.app
├── engine/                  # Decoupled Java algorithm state generators
│   ├── SortEngine.java
│   ├── SearchEngine.java
│   └── NeuralEngine.java
├── ui/
│   ├── theme/               # Dark-first color tokens & typography
│   └── screens/             # HomeDashboard & Interactive VisualizerScreen
└── MainActivity.kt          # Compose Navigation host
```

## Local Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd AlgoDrishti
   ```
2. **Open in Android Studio**
   Launch **Android Studio** (Hedgehog `2023.1.1` or newer) and select **Open an Existing Project**.
3. **Sync & Run**
   Allow Gradle to sync dependencies, then deploy to an Android device or emulator running **Android 8.0 (API 26)** or higher.

## Roadmap

- [x] Core Sorting & Binary Search visualizers
- [x] 2-3-1 Neural Network Forward Pass canvas
- [ ] Graph Traversals (BFS / DFS) & Dynamic Programming tables
- [ ] Gradient Descent loss curve interactive playground

## License

Distributed under the **MIT License**. See `LICENSE` for more information.
