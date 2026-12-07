# Raj Ranjit Yadav

**Software engineer · MS Computer Science at Northeastern University, Seattle · Open to co-ops from May 2027**

I build backend, data, and AI systems that replace slow manual work.

**[rajryadav4.github.io](https://rajryadav4.github.io)** · [LinkedIn](https://www.linkedin.com/in/rajx463) · [GitHub](https://github.com/rajryadav4)

<a href="https://rajryadav4.github.io"><img src="docs/site-hero.jpg" alt="The portfolio's first screen: name, summary, credentials and an interactive terminal" width="100%"></a>

## Selected work

<img src="docs/site-work.jpg" alt="Three project cards: Pre-Mortem, WANDERERS and CrimeRadar, each with a snippet of a real result" width="100%">

| Project | What it is | Links |
|---|---|---|
| **Pre-Mortem** · 3rd place, Breaking Barriers @ FYUZ 2026 | Multi-agent AI on AWS that diagnoses network faults, where every agent call passes one checkpoint: guardrails, a digital twin, a risk score, Cedar policy, human approval and audit. | [Live demo](https://premortem-one.vercel.app/#/) (sign in `noc@demo` / `premortem`) · [Video](https://youtu.be/hvyUwNxniSE) · [Code](https://github.com/rajryadav4/preMORTEM) |
| **WANDERERS** · Local finalist, NASA Space Apps 2026 | Finds objects moving across the infrared sky in real NASA data: 28.3 billion NEOWISE detections streamed from NASA's public AWS S3 data. | [Live site](https://rajryadav4.github.io/wanderers/) · [Code](https://github.com/kneha07/WANDERERS) |
| **CrimeRadar** · CS 5200, team of three | Safest-reasonable walking and cycling routes in Seattle from ~229,000 police reports; in a backtest, its routes passed 36% fewer real crimes. | [Live demo](https://rajryadav4.github.io/crimeradar-demo/) · [Code](https://github.com/Trevorkaaya21/crimeradar) |

## About this site

<img align="right" width="200" src="docs/site-phone.jpg" alt="The site on a phone">

- One `index.html`, no framework, no build step. Hosted on GitHub Pages.
- Laid out like a résumé: summary, work, experience, skills, research, contact.
- Each featured project shows a small snippet of a real result instead of a screenshot.
- The skills section links every tool to the projects and jobs that used it.
- The terminal in the hero runs a few commands; `automate.py` replays the 5–6 hour → 10 minute check from LTM.
- Light only, keyboard friendly, respects reduced motion, and fits a 390px phone.

<br clear="right">

## Run it locally

```bash
git clone https://github.com/rajryadav4/rajryadav4.github.io.git
cd rajryadav4.github.io
python3 -m http.server
```

Then open <http://localhost:8000>.
