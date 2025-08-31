<h1 align="center">🎯 ich_gunrecoil</h1>

<p align="center">
  A lightweight and configurable weapon recoil system for FiveM — focused on realism and balance.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lua-100%25-blueviolet?logo=lua&logoColor=white" alt="Lua" />
  <img src="https://img.shields.io/github/license/ichsoftware/ich_gunrecoil" alt="License" />
</p>

---

## 🧩 About The Project

**ich_gunrecoil** is a modular recoil management script designed specifically for FiveM servers. This script dynamically adjusts weapon recoil, providing a more immersive and realistic shooting experience while keeping gameplay balanced and fair.

The system is lightweight and performance-optimized to ensure it works smoothly even on busy servers. It's easy to configure and extend, making it a perfect choice for server owners who want to add realistic weapon behavior without sacrificing server performance.

---

## 🛠️ Built With

| Technology | Description                       |
|------------|---------------------------------|
| ![Lua](https://img.shields.io/badge/-Lua-2C2D72?logo=lua&logoColor=white) | Core scripting language used for recoil logic |

---

## ⚙️ Getting Started

Getting started with **ich_gunrecoil** is straightforward. No build tools or complex dependencies are required. Simply clone the repository, add it to your FiveM resources, configure it, and start using.

---

## 📁 Project Structure

ich_gunrecoil/<br>
├── __resource.lua # FiveM resource manifest<br>
├── recoil.lua # Recoil customization & weapon settings<br>
└── README.md Project documentation<br>

### 📦 Installation

1. Clone or download the repository.
2. Place the `ich_gunrecoil` folder in your `resources` directory.
3. Add the following line to your `server.cfg`:

```cfg
ensure ich_gunrecoil
