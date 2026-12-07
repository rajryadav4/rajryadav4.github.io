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
`#work` (three cards with snippets, then a list of other projects) → `#experience` (Industry / Education / Leadership) →
`#skills` (filterable tools; clicking one lists where it was used) → `#research` (paper, awards, certifications) → `#contact` → footer.

## Snippets, not screenshots
Raj asked for no full screenshots of projects (Dec 2026). Each featured card shows a small snippet built in HTML/CSS
(`.snip`) that restates one real result from the project's live site or evaluation: Pre-Mortem's checkpoint decision
(✓/✗ per check, DENIED, 47% → 207%), WANDERERS' Barnard's Star motion (10.55″/yr measured vs 10.39″/yr Gaia),
CrimeRadar's backtest (1.54 vs 0.99 crimes per trip, 36% fewer). Every number in a snippet must come from the real output.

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
- Featured work (Dec 2026): Pre-Mortem (3rd place, Breaking Barriers @ FYUZ 2026, AWS), WANDERERS (Local finalist, NASA Space Apps 2026,
  five-person team), CrimeRadar (CS 5200, team of three, Raj built the backend and AI). Write "3rd place" and "Local finalist" exactly.
- Job Hunter is not listed (Raj, Dec 2026).
- The phone number stays off the site.

## Workflow
1. Make the change.
2. Preview: `python3 -m http.server` in this folder, then open http://localhost:8000.
3. Raj commits and pushes himself (Claude gives him the git commands). GitHub Pages deploys in about a minute.
