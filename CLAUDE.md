# Raj Ranjit Yadav – Portfolio Website

Personal portfolio for Raj Ranjit Yadav (MS CS @ Northeastern, Seattle).
Live at **https://rajryadav4.github.io**, hosted on GitHub Pages from the `main` branch of
`github.com/rajryadav4/rajryadav4.github.io` (public). "Publish" means commit + push; Pages updates in about a minute.

**The address is exactly `https://rajryadav4.github.io`.** Never publish the site under a subpath or a version
(`/v2`, `/new`, `/rajranjityadav-portfolio`, …). A redesign replaces `index.html` in place at the root.
The old Netlify site (`rajranjityadav.netlify.app`) only 301-redirects here (`netlify.toml`).

## Structure
- `index.html`: the entire site. HTML, CSS (in `<style>`) and JS (in `<script>` at the bottom) in one file. No build step, no framework.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.
- `assets/raj_ranjit_yadav_resume.pdf` (lowercase): the resume every "Résumé" link opens. Replace it and keep the name.
  Master copy: `~/Documents/Resumes/universal/Raj_Ranjit_Yadav_Resume.pdf`.
- `netlify.toml`: only the redirect from the old Netlify address. Don't put site settings in it.
- `README.md` + `docs/`: the GitHub readme and its screenshots. Retake the screenshots when the hero or the Work section changes.
- Repo files (`CLAUDE.md`, `README.md`, `docs/`) are public on GitHub Pages too, so never put anything private in them.

## Page sections (in order, by id)
Sticky header (Work, Experience, Skills, Contact, Résumé) → `#top` hero (name, summary, credentials strip, interactive terminal) →
`#work` (Projects: five cards, CrimeRadar full width, then a two-column grid) → `#experience` (Industry / Education / Leadership) →
`#skills` (filterable tools; clicking one lists where it was used) → `#research` (paper, awards, certifications) → `#contact` → footer.

## Project cards
Raj asked for modern project cards (Dec 26, 2026; this replaces the earlier "snippets, not screenshots" rule). Each card in `#work`
(`.proj`) has a picture, a 2–3 line description, a stack line and buttons (`.pbtn`) for Live demo, GitHub and YouTube, each only
when a real link exists. A `data-yt` attribute on a YouTube button opens the video in the page's dialog.
- Pictures are screenshots of the live demos in `assets/projects/` as WebP, 1200×750 and 640×400 (`cwebp -q 78 -resize 1200 750`).
- Where no screenshot exists (Toxic Comment Classifier, Job Match Assistant), the picture slot is a small panel drawn in HTML/CSS
  (`.proj-art`) that shows only real facts. Swap in a real screenshot when Raj has one.
- Only the projects on Raj's current résumés, in this order: CrimeRadar, WANDERERS, Pre-Mortem, Toxic Comment Classifier, Job Match Assistant.

## Interactive terminal (hero)
- Markup: `.term`; buttons in `#termKeys` with `data-cmd` attributes; outputs in the `commands` object.
- To add a command, add a button with a new `data-cmd` and a matching key in `commands`. Fun facts rotate from `facts`.
- The intro auto-runs `whoami` and then `python automate.py`.

## Skills explorer
The `W` (places) and `S` (skills) arrays in the "Skills explorer" script. Each skill lists only projects or jobs that really used it,
and each place points at an element id on the page (`w-…` for work, `x-…` for experience).

## Style rules
- Light only (Raj's choice, Dec 2026): no dark mode, no theme toggle. Colors are CSS variables on `:root`; add new ones there.
- Fonts: Newsreader (headings, big numbers), IBM Plex Sans (text), IBM Plex Mono (labels, meta, stacks, terminal).
- Calm, résumé-like layout: paper background, thin rules, one accent. No gradients, glows, emoji or stock illustrations.
- Respect `prefers-reduced-motion`. Check that nothing scrolls sideways at 390px.

## Content rules
- Facts come from the master resume bank (`~/job-hunter/skill/raj-jd-resume-tailor/references/master-resume-bank.md`). Never invent metrics, employers or results.
- Projects (Dec 26, 2026): CrimeRadar (2nd Place, $3,000, of 107 projects, IBM x BeMyApp AI Builders Challenge; team of three; Raj built
  the backend and AI; Trevor did the data pipeline, the Granite switch and Ready Check, Purvesha built Juno and the interface), WANDERERS
  (Local Finalist, NASA Space Apps 2026, five-person team), Pre-Mortem (3rd Place, Breaking Barriers @ FYUZ 2026 with AWS; say "team",
  never Raj's own role), Toxic Comment Classifier, Job Match Assistant. Write "2nd Place", "3rd Place" and "Local Finalist", never "won" alone.
- Job Hunter is not listed (Raj, Dec 2026).
- The phone number stays off the site.

## Workflow
1. Make the change.
2. Preview: `python3 -m http.server` in this folder, then open http://localhost:8000.
3. Raj commits and pushes himself (Claude gives him the git commands). GitHub Pages deploys in about a minute.
