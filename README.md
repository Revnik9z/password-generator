<div align="center">

# 🔑 Password Generator

A polished, single-file password generator that creates strong, random passwords in one click — with a live strength meter, flexible character options, and a copyable history.

[![Live Demo](https://img.shields.io/badge/Live_Demo-revnik9z.github.io-181717?style=flat-square)](https://revnik9z.github.io/password-generator/)
[![GitHub](https://img.shields.io/badge/GitHub-Revnik9z-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Revnik9z/password-generator)
[![Instagram](https://img.shields.io/badge/Instagram-diones._santos-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/diones._santos)

</div>

---

## Features

- **Length slider (8–64 characters)** — drag to pick exactly the length you need
- **Character toggles** — uppercase, lowercase, numbers and symbols, each independently switchable
- **Exclude ambiguous characters** — optionally removes `0 O 1 l I` so passwords are easier to read and type
- **Strength meter** — live rating of **Weak / Fair / Strong / Very Strong**, based on password entropy, with a plain-language explanation
- **History** — your last 5 generated passwords, each with its own copy button, saved on your device only
- **Copy button with feedback** — one-click copy to clipboard with a clear "Copied ✓" confirmation
- **Secure randomness** — uses `crypto.getRandomValues()` with rejection sampling, and guarantees at least one character from each selected set
- **Fully private** — everything runs in your browser; no password is ever sent anywhere

## How to use

1. Set the **length** with the slider (16+ characters is recommended).
2. Choose which **character types** to include, and whether to exclude ambiguous characters.
3. Press **Generate Password** — the strength meter updates instantly.
4. Press **Copy** (or copy any entry from the History) and paste it where you need it.

Or open `index.html` directly in any modern browser — no build step, no server, no dependencies.

## Tech stack

- HTML
- CSS
- JavaScript

---

## Author


**Diones · Revnik9z · Brazil** — [Instagram](https://instagram.com/diones._santos) · [GitHub](https://github.com/Revnik9z)
