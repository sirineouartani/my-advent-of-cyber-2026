# 🎄 Day 7: Dissecting the Phishing URL & Web Basics

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-HTML_CSS_JS_%26_HTTP-orange)

> Day 7 zoomed in on the malicious link from the Wareville holiday lure (`https://tbfc-holiday-2026.thm/confirm`)—breaking down how browsers render pages, how domain names resolve to servers, and how HTTP requests carry data to the **GET Bandits**. ✨

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room showed how HTML, CSS, and JavaScript build web pages and how DNS and HTTP carry traffic between a browser and a malicious phishing server. |
| **What was new for me** | Seeing how **DNS** resolves a domain name (`tbfc-holiday-2026.thm`) into an IP address (`10.10.87.42`) before any HTTP `GET` or `POST` request is even sent—and how `User-Agent` headers and status codes (`200`, `404`) appear inside raw HTTP traffic. |
| **Where I got stuck** | Nothing tricky—just checking the source/request tabs carefully to pull the background hex color (`#fdf6e3`), resolved IP, `User-Agent` header (`Mozilla/5.0`), and status code (`200`). |
| **Real-life example** | When investigating a suspicious login or credential-harvesting page in a SOC, checking the page source reveals what form fields collect sensitive data, while inspecting HTTP methods (`GET` vs. `POST`) and status codes shows whether users actually submitted information to the server. |

---

### 🌐 Web Building Blocks: HTML, CSS & JavaScript

- **HTML (Structure):** Uses tags like `<html>`, `<head>`, `<body>`, `<h2>`, `<p>`, and `<img>` to organize page content and define what each element is.
- **CSS (Presentation):** Uses style rules (such as `background-color` or `color`) to control layout, fonts, spacing, and colors—like the `#fdf6e3` background value found in the demo code.
- **JavaScript (Behavior):** Adds dynamic actions, animations, and interactivity to modern web applications, even when a basic phishing form only needs HTML and CSS to capture submitted fields.

---

### 📡 Behind the Scenes: DNS & HTTP

1. **DNS Resolution:** Translates a readable domain name (`tbfc-holiday-2026.thm`) into a routable IP address (`10.10.87.42`) so the client knows where to connect.
2. **HTTP / HTTPS Exchange:** Once connected, the browser sends an HTTP request—such as `GET` to load a page or `POST` to submit form data—along with headers like `User-Agent` (`Mozilla/5.0`).
3. **Server Response:** The server replies with headers, a status code (such as `200` for OK or `404` for Not Found), and the page content over an encrypted HTTPS channel when TLS is used.

---

### 🔍 Investigation Findings

- **Target Link:** `https://tbfc-holiday-2026.thm/confirm` (tied to the **GET Bandits** campaign).
- **Resolved IP:** `10.10.87.42`
- **Observed `User-Agent` & Status:** `Mozilla/5.0` with HTTP status code `200`.
