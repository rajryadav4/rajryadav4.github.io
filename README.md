# Raj Ranjit Yadav

**Software engineer · MS Computer Science at Northeastern University, Seattle · Open to co-ops from May 2027**

I build backend, data, and AI systems that replace slow manual work.

**[rajryadav4.github.io](https://rajryadav4.github.io)** · [LinkedIn](https://www.linkedin.com/in/rajx463) · [GitHub](https://github.com/rajryadav4)

<a href="https://rajryadav4.github.io"><img src="docs/site-hero.jpg" alt="The portfolio's first screen: name, summary, credentials and an interactive terminal" width="100%"></a>

## Projects

<img src="docs/site-work.jpg" alt="The Projects section: CrimeRadar as a wide card, then WANDERERS, Pre-Mortem, Toxic Comment Classifier and Job Match Assistant, each with a picture, a short description and buttons" width="100%">

| Project | What it is | Links |
|---|---|---|
| **CrimeRadar** · 2nd Place ($3,000) of 107 projects, IBM x BeMyApp AI Builders Challenge · team of 3 | Safest-reasonable walking and cycling routes in Seattle from ~229,000 police reports; in a backtest, its routes passed 36% fewer real crimes. | [Live demo](https://rajryadav4.github.io/crimeradar-demo/) · [Video](https://youtu.be/lA3VZBZ5Tf0) · [Code](https://github.com/Trevorkaaya21/crimeradar) · [Challenge build](https://github.com/Trevorkaaya21/crimeradar-ai-builders) · [Live API](https://crimeradar-0dvf.onrender.com/docs) |
| **WANDERERS** · Local Finalist, NASA Space Apps 2026 · team of 5 | Finds objects moving across the infrared sky in real NASA data: 28.3 billion NEOWISE detections streamed from NASA's public AWS S3 data. | [Live site](https://rajryadav4.github.io/wanderers/) · [Code](https://github.com/kneha07/WANDERERS) |
| **Pre-Mortem** · 3rd Place, Breaking Barriers @ FYUZ 2026 with AWS · team | Governed multi-agent AI on AWS: every agent call passes one checkpoint (guardrails, a digital twin, a risk score, Cedar policy, human approval and audit). | [Live demo](https://premortem-one.vercel.app/#/) (sign in `noc@demo` / `premortem`) · [Video](https://youtu.be/hvyUwNxniSE) · [Code](https://github.com/rajryadav4/preMORTEM) |
| **Toxic Comment Classifier** | A Bidirectional LSTM that scores a comment on six toxicity labels at once, served in Gradio. | |
| **Job Match Assistant** | Loads 750+ job postings into PostgreSQL and ranks them against a résumé with embeddings and pgvector. | [Code](https://github.com/rajryadav4/job-match-assistant) |

## About this site

<img align="right" width="200" src="docs/site-phone.jpg" alt="The site on a phone">

- One `index.html`, no framework, no build step. Hosted on GitHub Pages.
- Laid out like a résumé: summary, work, experience, skills, research, contact.
- Each project is a card with a screenshot of its live demo, a short description and buttons for the demo, code and video where they exist.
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
