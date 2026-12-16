# 🎄 Day 8: Behind Every Door

![Difficulty](https://img.shields.io/badge/Difficulty-Easy_for_me-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Gobuster_%26_Exposed_Configs-orange)

> In Day 8, I helped McSkidy check the **Wareville Gazette** website before the **GET Bandits** do. The goal: find hidden pages and a leftover config file.

---

### 🧑‍🏫 How This Room Connects Together

A page with no link is like an unlisted phone number. Nobody shows it to you, but it still works if you dial it.

Instead of guessing addresses one by one, **Gobuster** tries a whole wordlist and tells me how the server answers:
- **`200`**: the page is open.
- **`301`**: the page exists and redirects.
- **`403`**: the page exists, but it is locked.

---

### 🛠️ What I Ran & Found

1. **Scan for hidden folders:**
   ```bash
   gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
   ```
   Result: a hidden admin page appeared.

2. **Scan again for hidden files** with the `-x env` option:
   ```bash
   gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
   ```
   Result: a `.env` file was sitting in the public folder, so anyone could open it.

3. **Open the file in the browser.** It contained the admin login, so I could enter the admin panel.

---

### 💭 My Thoughts

This room was **easy for me**. I already practise this in my summer course for the **eJPT** (eLearnSecurity Junior Penetration Tester) certification and in other TryHackMe rooms.

What I liked: it shows that one forgotten file can be more dangerous than a hidden page.

---

### 🛡️ How to Defend

- Hiding a page is not protection. Add a real login.
- Delete old config and backup files from public folders.
- Watch for many fast requests from the same IP. That is what a scan looks like.

---

### 🔑 Key Takeaways

- Hidden does not mean secure.
- A wordlist finds in seconds what guessing by hand finds in hours.
- Status codes tell you what you found.
- `.env` files must never be public.
