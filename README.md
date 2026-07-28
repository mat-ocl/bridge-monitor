# Øresund Bridge Monitor

A lightweight, zero-dependency dark-mode web application designed to continuously monitor traffic on the Øresund Bridge via live webcam feeds.

🔗 **Live Deployment:** [https://mat-ocl.github.io/bridge-monitor/](https://mat-ocl.github.io/bridge-monitor/)

---

## 📌 Overview

The official Øresund Bridge website provides static webcam snapshots, but viewing live traffic conditions requires manually reloading the page. This project solves that by aggregating the live feeds into a clean, automated dashboard that continuously reloads and displays the images in real time without user intervention.

Designed for low latency and minimal resource consumption, the monitor runs entirely client-side without requiring back-end infrastructure, build tools, or API keys.

---

## 🛠️ How It Works

### 1. **Automated Live Refreshing**
The core function of the application is a continuous polling engine (`setInterval`) running on a **5-second loop**. Every 5 seconds, the application updates the UI and fetches the newest visual snapshots from both the **Pylon West** and **Pylon East** towers, updating their respective timestamps in real time.

### 2. **Camera Endpoint Handling**
Because the two camera endpoints respond differently to standard URL requests, the application utilizes two distinct fetching strategies to ensure seamless reloading:

* **Pylon West:** Uses standard image element updating. A timestamp parameter (`?t=...`) is appended to the request URL on every cycle to trigger an immediate stream update.
* **Pylon East:** The East camera server endpoint breaks if URL query parameters (like `?t=`) are appended. To bypass this server limitation without altering the URL path structure, the page issues a background `fetch()` to update the underlying resource before assigning the source using a fragment hash (`#...`).

### 3. **Hotlink & CORS Security**
Both camera requests use `referrerPolicy: "no-referrer"` alongside `mode: "no-cors"` background fetches. This prevents the request from being blocked by host-level hotlink restrictions, allowing smooth streaming directly from GitHub Pages.

### 4. **Minimalist UI**
* Dark-themed aesthetic (`#121212`) engineered for passive, low-glare, full-day desktop monitoring setups.
* Fully responsive Flexbox design that scales image cards cleanly across desktop and mobile screens.

---

## 🏗️ Architecture & Stack

* **Frontend:** Standard HTML5, CSS3, Modern JavaScript (ES6+)
* **Dependencies:** None (Zero external libraries or frameworks)
* **Hosting:** GitHub Pages

---

## 🚀 Local Development

Due to cross-origin `fetch` browser policies, opening the file directly from disk via `file://` will cause browser security blocks on the East camera script. Running via a local HTTP server is required:

1. Clone the repository:
   ```bash
   git clone [https://github.com/mat-ocl/bridge-monitor.git](https://github.com/mat-ocl/bridge-monitor.git)
   cd bridge-monitor
   python -m http.server 8000
   ```
2. Open http://localhost:8000 in your browser.

---

## ⚖️ Disclaimer
This is an independent project. The webcam streams are the property of Øresundsbron. This monitor is for informational viewing purposes and utilizes the publicly accessible image endpoints provided by the official website.
