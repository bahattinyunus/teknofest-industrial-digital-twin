# 🛰️ SKYGUARD AMR-OS
### Autonomous Mobile Robot Operating System | Teknofest 2026

![Status](https://img.shields.io/badge/Status-Beta-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Tech](https://img.shields.io/badge/Tech-FastAPI%20%7C%20WebSocket%20%7C%20Chart.js-green?style=for-the-badge)

**SKYGUARD AMR-OS** is a high-performance, real-time command and control interface designed for Autonomous Mobile Robots (AMRs) in industrial environments. Initially developed for the **Teknofest "Digital Technologies in Industry"** competition, this system provides a digital twin representation, real-time telemetry analytics, and precision navigation control.

---

## 🚀 Key Features

- **💎 Glassmorphism Dashboard**: A stunning, premium UI designed for maximum situational awareness.
- **🚛 Fleet Management**: Coordination and real-time monitoring for multiple AMRs (SKYGUARD-01, 02, etc.).
- **📊 Real-time Analytics**: Live telemetry tracking with Chart.js integration.
- **🧊 3D Digital Twin**: Perspective-correct 3D visualization mode using Three.js.
- **🗄️ Persistent Logging**: Integrated SQLite database to store and analyze mission history.
- **🧠 Advanced Diagnostics**: Real-time anomaly detection engine with visual alerts.
- **🛤️ Path Visualization**: dynamic A* path breadcrumbs on the navigation map.

---

## 🛠️ Technical Stack

- **Backend**: Python 3.10+, FastAPI (Asynchronous Web Server)
- **Real-time**: WebSocket (Bi-directional telemetry stream)
- **Frontend**: HTML5, Vanilla CSS (Modern Glassmorphism), JavaScript (ES6+)
- **Visualization**: Three.js (3D), Chart.js (Charts) & HTML5 Canvas API
- **DevOps**: GitHub Actions (CI), Docker support

---

## 🚦 Getting Started

### Prerequisites
- Python 3.10 or higher
- Git

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/bahattinyunus/teknofest_sanayide_dijital_teknolojiler.git
   cd teknofest_sanayide_dijital_teknolojiler
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Launch the Mission Control:
   ```bash
   python src/main.py
   ```
   *Access the dashboard at `http://localhost:8000`*

---

## 📐 Architecture

SkyGuard uses a modern **Digital Twin** architecture. The backend maintains the state of the physical robot (simulated), which is mirrored to the frontend via a low-latency WebSocket connection.

For deeper technical details, see [ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <i>Developed with ❤️ for the AI Era Technicians</i>
</p>
