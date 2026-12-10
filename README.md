# Kemal Beganović – Developer Portfolio

Personal portfolio of **Kemal Beganović**, a mobile and software developer from Vitez, Bosnia and Herzegovina, and a third-year Software Engineering student at the University of Zenica.

🔗 **Live site:** [kemal-beganovic.onrender.com](https://kemal-beganovic.onrender.com)

---

## About

A single-page portfolio that presents my projects, experience and skills. The site is in Bosnian and is built as plain HTML, CSS and JavaScript, with no framework and no build step.

### Sections

- **Hero:** who I am, what I build, and links to contact, projects and CV
- **Selected work:** interactive project list; picking a project shows its details and an illustrated phone screen
- **Impact:** apps built for the local community, platforms covered, project leadership
- **Experience:** expandable timeline of work, study and sport
- **About me:** short bio and certificates
- **Tools:** technologies, filterable by area (Mobile, Web & backend, Data & ML, Tools)
- **Photography:** my work behind the camera
- **Contact**

### Features

- Light and dark mode that follows the system setting (`light-dark()`)
- Fully responsive, from phones to wide desktops
- Keyboard navigation through the project list (arrow keys)
- Respects `prefers-reduced-motion`
- Accessible markup: ARIA roles for tabs, visible focus states
- The selected tool filter is remembered between visits (`localStorage`)

---

## Tech

| Area | Used |
|---|---|
| Markup & style | HTML5, CSS (Grid, Flexbox, custom properties, `clamp()`) |
| Interactivity | Vanilla JavaScript |
| Fonts | DM Sans, IBM Plex Mono (Google Fonts) |
| Hosting | Render (static site), auto-deploy from `main` |

---

## Project structure

```
.
├── index.html                # the whole site: markup, styles and scripts
├── favicon.svg               # browser tab icon
├── apple-touch-icon.png      # icon for the iOS home screen
├── kemal.jpg                 # portrait in the hero section
├── sport.jpg                 # photography section
├── dogadaji.jpg              # photography section
├── portret.jpg               # photography section
└── Kemal_Beganovic_CV.pdf    # downloadable CV
```

Projects, experience and tools are stored as JavaScript arrays (`P`, `E`, `T`) at the bottom of `index.html`. To add or change a project, edit an entry in `P`.

---

## Run locally

No installation is needed. Open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000

# or Node
npx serve .
```

Then open `http://localhost:8000`.

## Deploy

The site is a **Render Static Site** connected to this repository:

| Setting | Value |
|---|---|
| Branch | `main` |
| Build Command | *(empty)* |
| Publish Directory | `.` |

Every push to `main` deploys a new version automatically.

> File names are case-sensitive on Render. `kemal.jpg` and `Kemal.JPG` are different files.

---

## Contact

- 📧 [kemalbeganovic77@gmail.com](mailto:kemalbeganovic77@gmail.com)
- 💻 [github.com/kemalbeganovic24](https://github.com/kemalbeganovic24)
- 📷 [kemal-photography.onrender.com](https://kemal-photography.onrender.com)

© 2026 Kemal Beganović
