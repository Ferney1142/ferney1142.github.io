# Yeferson Culma — Portfolio

A static portfolio site for **Yeferson Culma**, AI & Automation Engineer in Melbourne. Built with plain HTML, CSS, and a tiny sprinkle of vanilla JS — no build step.

## Sections

- **Hero** — positioning, CTAs, tech stack at a glance
- **Projects (IT & Automation)** — WebAlive WebCommander UI automation, LLM Text Classifier (cloud + local), Medication Reminder (Android + TV), plus an e-commerce quality wins panel
- **Certifications** — AWS, UdeA mobile/programming programs, MisiónTIC mentor, UMB monitor/tutor, SoloLearn (Python, Java, JS, HTML, CSS, C++), Figma delivery, Digital Activism, RSA, General Compliance
- **Coursework** — BEng Software Engineering (UMB, remote), Diploma of Cyber Security (Melbourne), self-directed focus areas, and teaching/mentoring experience
- **Video (Adobe)** — edited Premiere Pro projects: Kanban vs XP & Scrum, Market Research, Entrepreneurship pitch
- **Contact** — email, LinkedIn, GitHub, phone

Dark mode and a mobile menu are included.

## Deploy to GitHub Pages

The simplest, free route. You'll end up with a site at `https://ferney1142.github.io`.

### Option A — User site (cleanest URL)

1. Create a new **public** repo on GitHub named exactly `ferney1142.github.io`.
2. From this folder:

   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin git@github.com:Ferney1142/ferney1142.github.io.git
   git push -u origin main
   ```

3. Open the repo → **Settings → Pages** → **Source: Deploy from a branch** → **Branch: `main` / root** → Save.
4. Wait ~1 minute. Your site will be live at **https://ferney1142.github.io**.

### Option B — Project site

1. Create a repo named `portfolio` (or anything).
2. Push the same way as above.
3. **Settings → Pages → Branch `main` / root**.
4. Site will be at `https://ferney1142.github.io/portfolio/`.

### Custom domain (optional)

Add a `CNAME` file containing your domain (e.g. `yeferson.dev`), configure DNS to point at GitHub Pages, then set the custom domain in Pages settings.

## Deploy to Netlify (alternative)

1. Create a free Netlify account.
2. Drag the whole `portfolio` folder onto `https://app.netlify.com/drop` — done.
3. Or: `netlify deploy --prod --dir=.` from the CLI.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Editing

- Text changes → `index.html`
- Colours / typography → `styles.css` (CSS custom properties at the top)
- Behaviour → `script.js`
- Favicon → `assets/favicon.svg`

All content is hand-written from the CV plus the user's local project and certification files.
