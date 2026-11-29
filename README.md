# Timer-Based Automatic Earbuds

> Listen Smart. Take Breaks. Stay Healthy.

A web app that helps earbud users manage listening time. You set a listening duration and a break interval. When the time is up, the app pauses the audio and reminds you to rest.

Course project for **AGB1211 – Design Thinking**, Department of Artificial Intelligence and Data Science, K. Ramakrishnan College of Engineering (Autonomous), Trichy.

## Features
- Register and log in
- Connect earbuds over Bluetooth (Web Bluetooth) and show the battery level
- Set listening duration (5–120 min) and break interval (1–30 min)
- Countdown timer with automatic audio pause and resume
- Break reminders: banner, sound, vibration and LED indicator
- Usage history, 7-day chart, points and badges
- Dark and light mode, demo speed for quick testing

## Modules
1. User & Authentication
2. Bluetooth Connectivity & Pairing
3. Timer Settings & Customization
4. Automatic Audio Control
5. Break Reminder & Notification
6. Usage Tracking & History

## How to run
1. Download `index.html`.
2. Open the folder in VS Code and use the **Live Server** extension, or host it on GitHub Pages.
3. Open it in **Chrome or Edge** (desktop or Android). Real Bluetooth needs HTTPS or localhost.
4. Turn on **Demo speed** in Settings to see the pause and reminder in seconds.

## Limitations
- It controls only the audio playing inside the page, not other apps.
- Web Bluetooth does not work on Safari or iPhone browsers.
- Many earbuds use classic Bluetooth, so the browser may not show their name.
- Login and history are stored in the browser only, with no server.

## Future scope
AI listening analysis, smart sensors, volume alerts, a mobile app, voice reminders, smartwatch support and cloud storage.

## Team
- Deeptikaa K R (8115U25AD013)
- Dharshini T (8115U25AD020)
- Kirujaa H (8115U25AD051)
-Jeevanaa B (8115U25AD037)

**Supervisor:** Mrs. C. Rani, M.E., Assistant Professor, AI&DS
