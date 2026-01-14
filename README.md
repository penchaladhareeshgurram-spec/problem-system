# Zenitsu Smart Complaint OS ⚡

A high-performance, real-world community service and complaint management system inspired by the "Thunder Breathing" aesthetic. This application is built using a modern **single-file architecture** for maximum performance and zero external dependencies (pure HTML5, CSS3, and Vanilla JavaScript).

## 🚀 Features

- **Dual-Role System**: 
  - **Mizunoto (User)**: Submit reports, track mission status, and tag GPS locations.
  - **Hashira (Admin)**: Oversee global intel, manage mission statuses (Pending -> In Progress -> Resolved).
- **Thunder OS UI**: A bespoke, high-fidelity dark interface using Tailwind CSS and the "Zenitsu" yellow lightning theme.
- **Smart Reporting**: 
  - **GPS Tagging**: Real-time geolocation attachment to reports using browser APIs.
  - **Interactive States**: Visual feedback for mission progression.
- **Zero-Latency Persistence**: Uses browser `localStorage` for instant data retrieval and offline-first capability.
- **Visual Effects**: Custom CSS-based "Thunder Strike" animations triggered upon successful data deployment.

## 🛠️ Technical Stack

- **Core**: Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS (Utility-first framework)
- **Icons**: Font Awesome 6.4 (Solid/Brands)
- **Typography**: Google Fonts (Orbitron & Rajdhani)
- **Persistence**: Web Storage API (localStorage)

## 📁 Project Structure

```text
├── index.html       # The entire application (Logic, View, Styles)
├── metadata.json    # App manifest & browser permissions (Camera/GPS)
└── README.md        # Documentation
```

## 🚥 Getting Started

1. **Launch**: Simply open `index.html` in any modern web browser.
2. **First Login**:
   - Use the **Signup** tab to register a new account.
   - Choose your rank: **Mizunoto** for reporting or **Hashira** for managing.
3. **Default Admin**: 
   - Email: `admin@corps.com`
   - Rank: `Hashira` (Pre-configured for testing).

## ⚡ Thunder Breathing Forms (UX Principles)

1. **First Form: Thunderclap and Flash**: The interface is optimized for speed; every action happens within a single frame.
2. **Sixth Form: Rumble and Flash**: Real-time status updates ensure users are never in the dark about their requests.

---

*“I’ve only ever been able to do one thing. But I’ve mastered that one thing to the absolute limit.” — Zenitsu OS*
