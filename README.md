# CrowdWise: A Calm Festival Planner

CrowdWise is a front-end web app that helps visitors plan a calmer, safer and more accessible visit to large Indian festivals such as Diwali, Durga Puja, Rath Yatra and Holi. It was built as a Customer Experience (CX) design capstone project.

> **Note:** This is a prototype. Crowd levels and venue details are sample data, not live measurements.

## Features

- **When to Go:** hourly crowd forecasts for nine festivals (weekday and weekend), with the calmest two-hour window picked automatically
- **Find My Way:** an SVG venue map with Shortest, Comfort, Calm and Wheelchair-Friendly routes and estimated walking times
- **Visitor profiles:** Regular, Elderly, Family with Kids and Wheelchair User, each with its own route default, walking speed and tips
- **Rest and Help Points:** water, toilets, first aid, seating and help desks, with step-free badges
- **Family Safety Card:** a card with an offline-generated QR code that can be saved, printed or shared
- **Emergency help:** a floating Lost Child / Companion button on every screen, a quick pass form and one-tap call buttons
- **Bilingual:** switch between English and Hindi without reloading
- **Festival themes:** colours change with the selected festival
- **Privacy:** personal data stays in your browser and is not sent to a server

## Tech Stack

- HTML5, CSS3, JavaScript
- Bootstrap 5.3.3 and jQuery 3.7.1
- qrcode.js (qrcode-generator by Kazuhiko Arase)
- JSON files and browser `localStorage` for data
- Web Crypto API and Web Share API

## Getting Started

You need a recent version of Chrome, Edge, Firefox or Safari. The app loads JSON files with AJAX, so **run it through a local server** instead of double-clicking the HTML files. An internet connection is needed to load Bootstrap, jQuery and Google Fonts.

1. Clone or download this repository.
2. Open a terminal in the project folder (the one containing `index.html`).
3. Start a server:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.

You can also use the **Live Server** extension in VS Code.

## How to Use

1. Register, sign in or continue as a guest.
2. Take the short welcome tour (shown to first-time users).
3. Choose a festival.
4. Choose who is visiting.
5. From the dashboard, plan your time and route, view tips and facilities, and create a safety card.

## Project Structure

```
├── index.html                # Login
├── register.html             # Create account
├── tour.html                 # Welcome tour
├── choose-festival.html
├── who-is-visiting.html
├── home.html                 # Dashboard
├── when-to-go.html
├── find-my-way.html
├── tips.html
├── rest-and-help.html
├── family-card.html
├── emergency.html
├── feedback.html
├── about.html                # About and privacy
├── css/
│   └── style.css
├── data/
│   ├── crowd.json            # Festivals, crowd values, zones, routes, tips
│   └── lang.json             # English and Hindi text
└── js/                       # Page scripts, common.js and qrcode.js
```

## Screenshots

_Screenshots will be added here._

## Known Limitations

- There is no backend or database, so accounts and cards do not sync across devices. Clearing browser data deletes them.
- Login is for demonstration only (unsalted SHA-256 hashes in `localStorage`). Do not use a real password.
- The official lost-and-found booth list on the emergency page is empty because `lostBooths` is missing from `crowd.json`.
- Family card member names are inserted into the page without escaping. This must be fixed before real use.
- Each visitor profile currently has only two tips.

## Future Scope

- Backend and database for cross-device accounts and central feedback
- Real-time crowd data
- Secure authentication
- Progressive Web App support for true offline use
- Live lost-child alerts to volunteers and officials
- Voice-guided navigation and more regional languages
- Organiser dashboard with crowd analytics

## Author

**Your Name**
Course: Course Name | Institution: College Name
Guide: Guide Name | Academic Year: 2026–27

## Acknowledgements

- [Bootstrap](https://getbootstrap.com)
- [jQuery](https://jquery.com)
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT License)
- [Google Fonts](https://fonts.google.com): Archivo, Inter, Noto Sans Devanagari
