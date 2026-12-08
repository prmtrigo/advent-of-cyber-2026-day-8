# Day 08 — Web Enumeration, Directory Brute-Forcing & Exposed Configs

## 📌 Overview & Scenario
Suspecting that **The GET Bandits** (Echo and Techno) target unlinked or poorly protected web paths on *The Wareville Gazette*, McSkidy audited the newspaper's website (`http://10.67.137.186`) to uncover hidden administrative doors before the bandits did. The goal of this challenge is to understand directory brute-forcing (dictionary vs. pure brute-force attacks), use **Gobuster** to enumerate hidden directories and exposed `.env` configuration files, and leverage leaked credentials to access the admin dashboard.

## 🛠️ Tools & Concepts Used
* **Tools & Commands:** `gobuster dir`, `/usr/share/wordlists/dirb/common.txt`, `-x env`, Web Browser
* **Concepts:** Directory Brute-Forcing, Dictionary Attack vs. Pure Brute-Force, Security by Obscurity, HTTP Status Codes (`200`, `301`, `403`, `404`), Sensitive Information Exposure (`.env` files)

---

## 🔍 Investigation & Walkthrough

### Step 1: Enumerating Hidden Directories with Gobuster
Ran Gobuster in directory enumeration mode against the Gazette web server using a common wordlist:
```bash
gobuster dir -u [http://10.67.137.186](http://10.67.137.186) -w /usr/share/wordlists/dirb/common.txt
```
* Evaluated HTTP response status codes (`200` for accessible resources, `301` for redirects, `403` for forbidden/restricted paths, while filtering out `404` not found).
* Identified `/admin` returning a `301` redirect to the Gazette's admin login panel.

### Step 2: Discovering Exposed Configuration Files (`.env`)
Ran a second Gobuster scan appending the `.env` extension (`-x env`) to check for configuration files inadvertently left in public web directories:
```bash
gobuster dir -u [http://10.67.137.186](http://10.67.137.186) -w /usr/share/wordlists/dirb/common.txt -x env
```
* Discovered `/config.env` returning `Status: 200` and accessed `http://10.67.137.186/config.env` directly in the browser to read its plain-text environment variables (`CMS_USERNAME` and `CMS_PASSWORD`).

### Step 3: Accessing the Admin Panel
Returned to the `/admin` login page, authenticated using the `admin` account and the password retrieved from `config.env`, and accessed the admin dashboard to retrieve the challenge flag (`THM{WEBSITE_HACKED001}`).

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly? | `directory brute-forcing` |
| What is the path of the hidden admin panel that Gobuster discovered? | `/admin` |
| What is the admin password disclosed in the `config.env` file? | *(Insert password found in `/config.env`)* |
| What is the flag value after logging in to the admin panel's dashboard? | `THM{WEBSITE_HACKED001}` |

---

## 🛡️ Mitigation & Defensive Takeaways
* **Do Not Rely on Obscurity:** Unlinked routes or hidden URLs are not security controls; enforce proper authentication and authorization on every sensitive endpoint, such as `/admin`.
* **Block & Remove Sensitive Config Files:** Never leave `.env`, backup, or configuration files inside web-accessible directories, and configure web server rules to deny access to dotfiles and sensitive extensions.
* **Monitor Web Logs for Brute-Force Scans:** Watch HTTP/web server logs for high-volume automated requests returning `404` or `403` bursts against common paths and wordlists to detect reconnaissance early.