# 🏢 Core Balance: IT Services Company Landing Page

A clean, modern **one-page website for an IT services company**. 💼 It has a hero with floating service icons, a services grid, an "About us" block, a team section, a contact form and a full footer. There is a **light / dark theme switch** 🌙 that remembers your choice.

Plain **HTML, CSS and JavaScript**. No build step, no frameworks, no backend. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font%20Awesome-6.5-528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome 6.5">
  <img src="https://img.shields.io/badge/Theme-Light%20%7C%20Dark-1a2444.svg?style=for-the-badge" alt="Light and dark theme">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🎨 Customizing](#-customizing)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🚀 **Hero section** with a photo background, a headline, two call-to-action buttons, quick stats (150+ clients, 98% satisfaction, 24/7 support) and animated floating icons.
- 💻 **Six service cards:** web development, mobile apps, cloud services, digital marketing, cybersecurity and tech support.
- 🏆 **"Why choose us?" block** with an icon grid and a checklist of strengths.
- 👥 **Team section** with four experts, their roles and social links.
- 📩 **Contact section** with phone, email, address and working-hours cards, plus a validated contact form that shows *Sending…* and *Message Sent!* states.
- 🌙 **Light / dark theme** switch. The choice is saved in `localStorage` and restored on the next visit.
- ✨ **Scroll animations:** cards fade in as they enter the screen (IntersectionObserver).
- 🧭 **Smooth scrolling** for every in-page link.
- 📱 **Responsive layout** with a hamburger menu on phones (down to 360 px).
- 🎨 **Easy theming:** all colors live in CSS variables at the top of `style.css`.

## 📸 Screenshots

### 💡 Light theme

| Hero | Services |
| :---: | :---: |
| ![Hero](./screenshots/desktop-hero.png) | ![Services](./screenshots/desktop-services.png) |

| About us | Team |
| :---: | :---: |
| ![About us](./screenshots/desktop-about.png) | ![Team](./screenshots/desktop-team.png) |

| Contact | Footer |
| :---: | :---: |
| ![Contact](./screenshots/desktop-contact.png) | ![Footer](./screenshots/desktop-footer.png) |

### 📩 Contact form

| Sending… | Message sent |
| :---: | :---: |
| ![Form sending](./screenshots/desktop-contact-sending.png) | ![Form sent](./screenshots/desktop-contact-sent.png) |

### 🌙 Dark theme

| Hero | Services |
| :---: | :---: |
| ![Dark hero](./screenshots/dark-hero.png) | ![Dark services](./screenshots/dark-services.png) |

| Team | Contact |
| :---: | :---: |
| ![Dark team](./screenshots/dark-team.png) | ![Dark contact](./screenshots/dark-contact.png) |

### 📱 Mobile (390 px)

| Light | Menu open | Dark |
| :---: | :---: | :---: |
| <img src="./screenshots/mobile-hero.png" alt="Mobile, light theme" width="240"> | <img src="./screenshots/mobile-menu.png" alt="Mobile menu open" width="240"> | <img src="./screenshots/mobile-dark.png" alt="Mobile, dark theme" width="240"> |

## 🧭 Page Sections

| Anchor | Section |
| --- | --- |
| `#hero` | 🚀 Headline, call-to-action buttons and stats |
| `#services` | 💻 Six service cards |
| `#about` | 🏆 Why choose us |
| `#team` | 👥 Our experts |
| `#contact` | 📩 Contact cards and form |
| `footer` | 🔗 Brand, social links and link columns |

> ℹ️ The contact form is a front-end demo. It validates the fields and simulates sending, but it does not send anything anywhere. Connect it to your own backend or a form service to receive messages.

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-core-balance.git
cd html-core-balance
```

### 2️⃣ Run it

Open `index.html` in a browser. It works straight from disk.

Or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

It runs as is on GitHub Pages or any static host. The Inter font, Font Awesome icons and the hero photo load from CDNs, so an internet connection is needed for the full look.

## 🎨 Customizing

- 🎨 **Colors:** edit the variables in `:root` (light) and `[data-theme="dark"]` at the top of `assets/style.css`.
- ✏️ **Texts:** all content is in `index.html`, one block per section.
- 🖼 **Hero photo:** change the `url(...)` in the `.hero` rule of `assets/style.css`.
- 📨 **Contact form:** replace the simulated send in `assets/script.js` with a real `fetch()` to your backend.

## 🗂 Structure

```text
html-core-balance/
├── index.html          # the whole page: header, hero, services, about, team, contact, footer
├── assets/
│   ├── style.css       # theme variables, layout, animations, responsive rules
│   └── script.js       # theme switch, mobile menu, contact form, smooth scroll, scroll animations
├── screenshots/        # images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5:** semantic sections and a native form.
- 🎨 **CSS3:** custom properties, Flexbox, Grid, keyframe animations and media queries.
- ⚙️ **Vanilla JavaScript:** `localStorage`, `IntersectionObserver` and `scrollIntoView`.
- 🔤 **Google Fonts (Inter)** and **Font Awesome 6.5** icons.

## 🤝 Contributing

Ideas and fixes are welcome! 🙌

1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/my-idea`.
3. 💾 Commit your changes: `git commit -m "Add my idea"`.
4. 📤 Push the branch and open a pull request.

Some ideas: 🔌 a real form backend, 🌍 more languages, 🖼 team photos, 💬 a testimonials section.

## 📄 License

This project is open source under the [MIT License](./LICENSE).

## 📬 Connect with Me

<p align="left">
  <a href="https://iqbolshoh.uz" target="_blank"><img src="https://img.shields.io/badge/Website-iqbolshoh.uz-0A66C2?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website"></a>
  <a href="mailto:iilhomjonov777@gmail.com" target="_blank"><img src="https://img.shields.io/badge/Email-iilhomjonov777@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/iqbolshoh" target="_blank"><img src="https://img.shields.io/badge/GitHub-iqbolshoh-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://linkedin.com/in/iqbolshoh" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-iqbolshoh-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://t.me/+998997799333" target="_blank"><img src="https://img.shields.io/badge/Telegram-+998997799333-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://wa.me/998997799333" target="_blank"><img src="https://img.shields.io/badge/WhatsApp-+998997799333-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <a href="https://instagram.com/iqbolshoh.dev" target="_blank"><img src="https://img.shields.io/badge/Instagram-iqbolshoh.dev-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://x.com/iqbolshoh_dev" target="_blank"><img src="https://img.shields.io/badge/X-iqbolshoh__dev-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.youtube.com/@iqbolshoh_dev" target="_blank"><img src="https://img.shields.io/badge/YouTube-@iqbolshoh__dev-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>
