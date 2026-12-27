# Panda3D Game Engine

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:00C9FF&height=220&section=header&text=Panda3d%20Game%20Engine&fontSize=65&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Build%20Stunning%203d%20Games%20With%20Python%20And%20C%2B%2B&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-1.10.14-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.6K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-BSD--3--Clause-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-windows%20%7C%20linux%20%7C%20macos-00E676?style=flat-square&logo=python&logoColor=black)

</div>

---

## 🐼 The Power Of Python In 3D

Building 3D games is hard. Engines like Unreal and Unity are powerful, but they force you to learn complex editors, proprietary scripting languages, and bloated workflows. For Python developers, there has always been a gap: how do you build a 3D game without leaving the language you love?

**Panda3D Game Engine** is the solution. This is a powerful, open-source 3D game engine developed by Disney and Carnegie Mellon University. It is written in C++ for performance, but it is designed to be scripted entirely in Python.

This repository is a comprehensive collection of examples, tutorials, and starter projects for Panda3D. It covers everything from basic 3D rendering to advanced physics, shaders, and AI. Whether you are a Python developer wanting to explore game development, or a student learning computer graphics, this toolkit provides the knowledge and code you need.

---

## 🏗️ The Three Layers Of The Engine

We have structured the repository to be educational, practical, and inspiring.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Core** | Scene graph, rendering, and input | C++, Python |
| **The Physics** | Bullet physics integration | Bullet3, Panda3D |
| **The Shaders** | Custom GLSL shaders for stunning visuals | OpenGL, GLSL |

<img width="1800" height="1009" alt="lYiWbB" src="https://github.com/user-attachments/assets/b8719f1b-eb30-450f-955a-71017544b05b" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Python-First** | Script everything in Python, no C++ required |
| **Cross-Platform** | Runs on Windows, Linux, and macOS |
| **Advanced Graphics** | Supports PBR, shadows, and custom shaders |
| **Bullet Physics** | Industry-standard physics engine included |
| **Open Source** | Fully transparent, BSD-3-Clause licensed, and free to use |
| **Rich Examples** | 50+ example projects to learn from |

---

<div align="center">

### 🔗 Ready to build your 3D game?

[![Get Toolkit](https://img.shields.io/badge/🐼_GET_TOOLKIT-0F2027?style=for-the-badge&logoColor=white)](https://share.google/XDK5vtdNYMxoQypQU)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and `pip` installed.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/panda3d-game-engine.git

# Step 2: Install Panda3D
pip install panda3d

# Step 3: Run an example
cd panda3d-game-engine/examples/hello-world
python main.py
```

Once the example runs, a window will open showing a 3D scene. You can use the WASD keys to move around.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/XDK5vtdNYMxoQypQU)

</div>

---

## 🧠 Under The Hood: The Scene Graph

How does Panda3D render a 3D world? It uses a **Scene Graph**.

The Scene Graph is a tree structure that represents everything in your game. The root node is the world. Children of the root are objects like models, lights, and cameras. Each node has a transform (position, rotation, scale). When you move the root, everything moves.

Panda3D uses a highly optimized **Culling System**. Before rendering, it checks which objects are visible in the camera's view. Objects outside the view are skipped, dramatically improving performance.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square&logo=opengl&logoColor=white)
![Bullet](https://img.shields.io/badge/Bullet_Physics-000000?style=flat-square&logo=bullet&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that game development should be accessible to Python developers. If you have created a new example, improved the shaders, or found a bug in the physics engine, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-example`).
3. **Commit** your changes (`git commit -m 'Add new example'`).
4. **Push** to the branch (`git push origin feature/new-example`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your games, ask for help with Panda3D, and discuss the latest trends in game development.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@panda3d-examples.dev.

---

<div align="center">

### ⭐ If this toolkit inspires your game dev journey, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/panda3d-game-engine)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/XDK5vtdNYMxoQypQU)

<sub>Crafted with precision and ❤️ by the Panda3D Game Engine community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:0F2027&height=120&section=footer)

</div>