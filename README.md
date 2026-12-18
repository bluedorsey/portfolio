<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1C1B,50:D9603A,100:FFD0B8&height=220&section=header&text=Ashutosh%20Sahu&fontSize=64&fontColor=F4EFE6&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%C2%B7%20Android%20Developer&descSize=22&descAlignY=60" alt="Ashutosh Sahu portfolio banner" width="100%"/>

<a href="https://github.com/bluedorsey/portfolio">
  <img src="https://readme-typing-svg.demolab.com?font=DM+Mono&weight=500&size=22&duration=2800&pause=900&color=D9603A&center=true&vCenter=true&width=720&lines=Building+practical+AI-powered+products;RAG+systems+%C2%B7+On-device+AI+%C2%B7+Kotlin;A+3D%2C+scroll-driven+portfolio+experience;Hover.+Scroll.+Press+%E2%8C%98K." alt="Typing animation" />
</a>

<br/>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![Lottie](https://img.shields.io/badge/Lottie-00DDB3?style=for-the-badge&logo=airbnb&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

**A portfolio that behaves like a product, not a page.**
Cinematic intro, live clock and FPS meter, a command palette, 3D scenes and a "skill bill" that prints as you scroll.

</div>

---

## ✨ What's inside

| | Section | What you'll find |
|---|---|---|
| 🎬 | **Intro** | A loading counter and animated entrance (skipped automatically if you prefer reduced motion) |
| 👋 | **About** | Who I am, what I build, and the tools I reach for |
| 🧰 | **Projects** | A "depot" of 7 containers: pick one to open its case study |
| 💼 | **Experience** | Internships, co-founding ViaSpaze, and community leadership |
| 🧾 | **Skills** | Printed as skill bills: Android, GenAI and RAG, on-device ML, backend, data, cloud |
| 🏆 | **Achievements** | Hackathon finalist, entrance-exam rank, studio delivery record |
| 🎓 | **Education** | B.Tech CSE at Guru Ghasidas Vishwavidyalaya |
| 📬 | **Contact** | "Let's talk" call to action and résumé link |

## 🚀 Featured case studies

- **Pragya**: multi-tenant RAG chatbot (Gemini, Pinecone namespaces, source-cited answers), built at ViaSpaze
- **VitalVault**: offline-first healthcare information app with on-device Gemma 2B, ObjectBox vector search, FTS5 and ML Kit OCR
- **NeuroPocket**, **RaahMitra**, **OiLens**, **SoulDream** and more, each with screenshots in `assets/shots/`

## 🎨 Design notes

- Dark, warm palette: `#1C1C1B` charcoal, `#F4EFE6` paper, `#D9603A` ember accent
- Typography: **Playfair Display** for headlines, **DM Mono** for the technical details, **Montserrat** for the display type
- Three.js (loaded as an ES module through an import map) for the 3D layer, Lottie for the coin-flip micro-interaction
- Honors `prefers-reduced-motion` and keeps keyboard access, including `⌘K` / `Ctrl+K` for the command palette
- Résumé links open in a new tab with accessible labels

## 🗂️ Repository map

```text
portfolio/
├── Portfolio.html               # Main site (served at "/")
├── Portfolio-standalone-src.html# Source of the single-file build
├── Portfolio Standalone.html    # Fully self-contained offline build
├── assets/                      # Logos, avatar, Lottie JSON, project screenshots
├── documents/                   # Résumé PDF
├── screenshots/                 # Preview captures
├── uploads/                     # Source uploads used while designing
└── vercel.json                  # Rewrites "/" to Portfolio.html
```

## 🛠️ Run it locally

No build step, no dependencies. It's plain HTML, CSS and JS.

```bash
git clone https://github.com/bluedorsey/portfolio.git
cd portfolio
python3 -m http.server 8080
# open http://localhost:8080/Portfolio.html
```

Or just double-click `Portfolio Standalone.html` for the offline single-file version.

## ☁️ Deploy

The repo is ready for [Vercel](https://vercel.com): import it as a static project and `vercel.json` rewrites the root URL to `Portfolio.html`.

## 📫 Say hello

[![GitHub](https://img.shields.io/badge/GitHub-bluedorsey-181717?style=for-the-badge&logo=github)](https://github.com/bluedorsey)
[![ViaSpaze](https://img.shields.io/badge/Co--founder-ViaSpaze-D9603A?style=for-the-badge)](https://viaspaze.in)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFD0B8,50:D9603A,100:1C1C1B&height=120&section=footer" alt="footer wave" width="100%"/>

<sub>Designed and built by Ashutosh Sahu · If you like it, drop a ⭐</sub>

</div>
