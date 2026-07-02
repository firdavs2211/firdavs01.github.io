# Portfolio Website — Firdavs Samadov
## Multilingual DevOps & Cloud Engineer Portfolio

Professional portfolio with full multilingual support (English, Russian, Tajik), hosted on GitHub Pages.

## Features

- **3 languages** — English, Russian, Tajik with instant switching
- **Language remembered** — saved in localStorage, auto-loads on revisit
- **Resume download modal** — choose CV language before downloading
- Dark/Light theme toggle
- Terminal typing animation
- Smooth scroll animations (AOS)
- Responsive mobile-first design
- GitHub contribution stats
- Contact form (Formspree)

## File Structure

```
portfolio/
├── index.html              # Main page (all data-i18n attributes)
├── style.css               # Styles including language switcher & modal
├── script.js               # Animations, theme, terminal
├── i18n.js                 # Translation engine
├── assets/
│   ├── lang/
│   │   ├── en.json         # English translations
│   │   ├── ru.json         # Russian translations
│   │   └── tj.json         # Tajik translations
│   ├── resume/
│   │   ├── CV-English.pdf  # English CV
│   │   ├── CV-Russian.pdf  # Russian CV
│   │   └── CV-Tajik.pdf    # Tajik CV
│   └── images/
│       ├── profile.jpg     # Your photo
│       └── project-*.png   # Project screenshots
└── README.md
```

