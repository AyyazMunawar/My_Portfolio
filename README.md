# Ayyaz Munawar — Portfolio

My personal portfolio, hand-built with plain HTML, CSS and JavaScript — no template, no framework.

**Live:** https://ayyaz-portfolio-kappa.vercel.app

## What's inside

- **GameVault featured showcase** — my gaming library product (5,435 games, Firebase login + cloud sync, 199 tests) with real screenshots
- **Hero** with odometer stats, rotating role text and my signature slow-spinning photo ring
- **Micro-interactions** — magnetic buttons, pill-glide navigation, spotlight cards, subtle 3D tilt, scroll-reveal stagger, skills marquee, cursor glow, copy-email toast with checkmark draw
- **Project cards** — Currency Converter and Calculator (both live), Quote Generator (DummyJSON API + offline fallback), plus a collapsible archive of my six early learning projects
- **Honest story** — learning timeline, process, and skills linked to where each was actually used
- **Contact form** that opens your email app with the message ready

## Tech

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

- Typography: Space Grotesk (display) + Inter (body)
- Identity: dark navy with amber + sky accents
- Responsive, keyboard-friendly, `prefers-reduced-motion` respected
- Deployed on Vercel

## Run locally

Open `index.html` in a browser. That's it — no build step.

## What I learned

Motion is a system, not decoration: every animation here (reveal, tilt, magnetic pull, odometer) shares the same easing language, and all of it switches off cleanly for reduced-motion users. It is also defensive — content is visible without JavaScript, each script feature is isolated so one failure cannot blank the page, and hover effects only apply where a real hover exists. Filling a page with real numbers and a real story beats any amount of generic sections.
