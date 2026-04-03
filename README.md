# Build-Your-Own-Portfolio
Tried to explain how things work while making your own Portfolio, and shared Learning Materials to ease your Tech Journey. Happy Building!!

# 🏛️ Digital Architecture & Engineering Masterclass

[![Next.js](https://img.shields.io/badge/Next.js-14.x-black?style=flat&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.x-blue?style=flat&logo=react)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-white?style=flat&logo=three.js)](https://threejs.org/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-Physics-f509b5?style=flat&logo=framer)](https://www.framer.com/motion/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38bdf8?style=flat&logo=tailwind-css)](https://tailwindcss.com/)

> **Welcome to the official repository for the Digital Architecture Guest Lecture.** > This repository contains the slide deck, architectural blueprints, and starting code required to engineer a high-performance, interactive digital portfolio.

Presented by **Siddhartha Dheer** | M.S. Data Science, University at Buffalo

---

## 📖 Table of Contents
- [The Mission](#-the-mission)
- [Lecture Materials](#-lecture-materials)
- [Core Engineering Concepts](#-core-engineering-concepts)
- [Quick Start Guide (Build Your Own)](#-quick-start-guide)
- [Project Architecture](#-project-architecture)
- [Contact & Support](#-contact--support)

---

## 🎯 The Mission
A standard PDF résumé is merely a list of *claimed* competencies. In modern engineering, recruiters and hiring managers are looking for undeniable **proof of execution**. 

As Data Architects and Engineers, our job is to translate complex, chaotic datasets into clear narratives. Building a system that visualizes your technical history proves you can do the same for a company's data. **This repository is your blueprint to stop telling, and start showing.**

---

## 📂 Lecture Materials
All assets used during the Masterclass are available in this repository for offline review.

* 📄 **[Download the Masterclass Slide Deck (PPTX)](./Digital_Architecture_Masterclass.pptx)**
* 🌐 **[View the Live Portfolio Case Study](https://siddhartha-dheer.dev/)**

---

## 🧠 Core Engineering Concepts
During the lecture, we deconstructed the portfolio into six distinct technical pillars. Review the code in your own time focusing on these concepts:

1. **Routing & Layouts:** Utilizing the Next.js App Router to enforce the DRY (Don't Repeat Yourself) principle and maintain persistent UI states.
2. **React State Machines:** Using strict string-based state (`idle` → `scanning` → `critical` → `breached`) to prevent chaotic Boolean overlaps and manage complex unmount animations.
3. **WebGL & Direct GPU Access:** Bypassing React's `useState` bottleneck by mutating `Float32Arrays` directly in memory to achieve 60-FPS 3D particle morphing (Linear Interpolation).
4. **Memory Management (Garbage Collection):** Utilizing `useRef` to safely store and destroy `setInterval` IDs, preventing catastrophic memory leaks during rapid user interaction.
5. **Procedural CSS Generation:** Utilizing mathematical `linear-gradient` formulas to render infinite, high-resolution grid architectures without relying on heavy, network-blocking image files.
6. **Scroll Physics:** Implementing `framer-motion` to move scroll-listening events off the main thread, differentiating between continuous mathematical binding (Thermometers) and intersection observers (Tripwires).

---

## 🚀 Quick Start Guide
Ready to build your own? Follow this strict protocol to initialize a modern, high-performance React environment.

### Prerequisites
* [Node.js](https://nodejs.org/en) (v18.17 or higher)
* Git installed on your local machine.

### 1. Initialize the Environment
Open your terminal and run the following command to scaffold the exact architecture used in the Masterclass:

```bash
npx create-next-app@latest my-portfolio
```


### 2. Install the Physics & Interaction Engines
Navigate into your new directory and install the necessary animation libraries:

```bash
cd my-portfolio
npm install framer-motion lucide-react
```

### 3. Boot the System
Start your local development server:

```bash
npm run dev
```

## 🏗️ Project Architecture
When building your application, adhere to this strict file structure to maintain component isolation and scalability:

```text
my-portfolio/
├── app/                  # Application Router (The Floor Plan)
│   ├── layout.tsx        # The Root Shell (Navbars, SEO, Fonts)
│   ├── page.tsx          # Homepage (The Breach Sequence)
│   └── process/          # Sub-routes
│       └── page.tsx      
├── components/           # Reusable UI (The Furniture)
│   ├── ui/               # Buttons, Cards, HoloPanels
│   └── 3d/               # WebGL Canvas, DataSculpture
├── lib/                  # Utility functions and math
└── public/               # Static assets (Favicons)
```

## 📡 Contact & Support
`SYSTEM_ONLINE // ACCESS_LEVEL: UNRESTRICTED`

The world is built by people who show up and ship. If you run into deployment issues, architecture bugs, or want to discuss Data Science and Frontend Engineering, initiate a connection below:

* **LinkedIn:** [Siddhartha Dheer](https://linkedin.com/in/siddhartha-dheer)
* **GitHub:** [@sidddheer](https://github.com/sidddheer)
* **Portfolio:** [siddhartha-dheer.dev](https://siddhartha-dheer.dev)

> *"Never ship an engine without a manual."* — End of Protocol.
