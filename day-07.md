# 🎄 Day 7: How Websites Work & Investigating the Phishing URL

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Web_Basics_%26_HTTP-orange)

> In Day 7, we took apart the suspicious link from the Wareville holiday email (`https://tbfc-holiday-2026.thm/confirm`) to understand how the page is built, how the browser talks to the server, and what the **GET Bandits** were trying to collect.

---

### 🧑‍🏫 How a Web Page Is Built (The 3 Pillars)

Think of a web page like a house:
1. **HTML (The Structure):** Uses tags (`<html>`, `<head>`, `<body>`, `<p>`, `<img>`) to put the walls and rooms in place—text, buttons, images, and form inputs.
2. **CSS (The Style):** Acts like the paint and decoration—controlling colors, fonts, and layout using rules (for example, setting the demo page background to `#fdf6e3`).
3. **JavaScript (The Interactivity):** Adds electricity and movement—handling animations, pop-ups, and dynamic actions. A simple phishing page doesn't even need JavaScript; HTML and CSS alone are enough to display a fake form and collect user input.

---

### 📡 How the Browser Talks to the Server

When someone clicks `https://tbfc-holiday-2026.thm/confirm`, two quick steps happen:
- **Finding the server:** The domain `tbfc-holiday-2026.thm` resolves to the IP address `10.10.87.42`.
- **Exchanging HTTP messages:**
  - Opening the page sends an **HTTP `GET`** request, along with headers like `User-Agent` (`Mozilla/5.0`) that tell the server what browser is connecting.
  - Clicking "Confirm" sends an **HTTP `POST`** request, which carries the victim's entered data straight to the attackers' server.
  - The server replies with a status code—like **`200` (OK)** when the page loads properly, or **`404` (Not Found)** if it's missing.

---

### 🛡️ Why This Matters in Security

Anyone can view a web page's source code and inspect its HTTP requests. By checking the HTML form fields and watching whether a button triggers a `POST` request, we can quickly see what information a phishing site is trying to steal.
