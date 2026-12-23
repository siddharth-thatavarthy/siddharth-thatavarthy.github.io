# AGENTS.md

Guide for any AI coding agent (and for Siddharth) to maintain this site.

## 1. Project summary

- Siddharth Thatavarthy's one-page portfolio: UC Riverside psychology, pre-med. Healthcare, teaching, events and student leadership.
- Live: https://siddharth-thatavarthy.github.io
- Code: https://github.com/siddharth-thatavarthy/siddharth-thatavarthy.github.io (**public**: anyone can read every file and its history)
- Built with Astro 7 (a tool that turns source files into a plain website), hosted on GitHub Pages.

```
src/pages/index.astro         All text, content lists, colors and layout
src/components/Role.astro     The card used for each role
src/assets/headshot.jpg       The photo
public/favicon.svg            Browser tab icon ("ST")
.github/workflows/deploy.yml  Automatic publishing
astro.config.mjs              Site address
package.json                  Commands and dependencies (outside code the site uses)
```

## 2. Setup and commands

You need [Git](https://git-scm.com) and [Node.js](https://nodejs.org) **version 24** (the version the live deploy uses).

First time only:

```bash
git clone https://github.com/siddharth-thatavarthy/siddharth-thatavarthy.github.io.git
cd siddharth-thatavarthy.github.io
node -v
npm ci
```

`npm ci` installs the exact dependency versions the project has recorded.

Before starting any change, get the latest version:

```bash
git pull
```

Local preview (only on your computer). Open the address it prints, usually http://localhost:4321. Press Ctrl+C to stop.

```bash
npm run dev
```

Check for errors. This is the only automated check; there are no tests, linter or type check.

```bash
npm run build
```

See the built version exactly as it will publish:

```bash
npm run preview
```

## 3. Common tasks

Unless noted, edit `src/pages/index.astro`. After any change: preview, build, then get approval (section 7). Text goes inside quotes; use the curly apostrophe `’` inside single-quoted text.

### Bullet or role

1. Find the `experience` list (jobs) or `leadership` list near the top.
2. Bullet: add or edit a line in that role's `points`. The first two show; the rest sit under "Show details".
3. New role: copy a whole `{ ... },` block and change `title`, `org`, `dates`, `points`.
4. The order in the list is the order on the page. If you reorder, check the short line under the section heading (for example "Patient support first, then teaching and AI evaluation.").
5. If it changes what he does overall, check the four words in `<ul class="areas">`, the About paragraph and `description`.

### Certification or skill

- Skill: add or remove a quoted item in `skills`.
- Certification: add `{ name: '...', detail: 'Provider · Mon YYYY' },` to `certifications`. Use `detail: ''` if unknown. Never add certificate numbers.

### "What I'm looking for"

It appears **twice**. Change both:

1. `<p class="status">Looking for internships or part-time jobs</p>`
2. `<strong>I’m currently looking for internships or part-time jobs.</strong>`

### Photo

1. Use a photo Siddharth has approved and has the right to use. No watermarks.
2. Best: a portrait JPG at least 720 wide and 1080 tall, face centered. The page crops it to a tall rounded pill (2:3), so leave room at the sides.
3. Resize, compress and remove hidden data such as GPS location (replace `PATH-TO-NEW-PHOTO`):

```bash
node -e "require('sharp')('PATH-TO-NEW-PHOTO').rotate().resize({height:1600,withoutEnlargement:true}).jpeg({quality:82}).toFile('src/assets/headshot.jpg')"
```

4. Keep the name `headshot.jpg`. Aim for under 500 KB. Never commit the original file.
5. Alt text (the description read aloud to blind visitors) is `alt="Siddharth Thatavarthy"`. Keep it, or describe the new photo briefly.
6. Preview on a wide window and a narrow one.

### Email

Change `const email = '...'` at the top. The buttons and the visible address update together.

### A role ends

1. In that role's `dates`, replace `Present` with the end month, for example `'Jan 2025 – May 2027'`.
2. Check wording: finished work should be in past tense.
3. Education dates are separate, in the About section.

## 4. Deploying

Every push (upload) to the `main` branch starts GitHub Actions (GitHub's automation), which builds and publishes the site.

After approval:

```bash
npm run build
git status
git add src/pages/index.astro
git commit -m "Add new volunteer role"
git push
```

Add every file you changed, by name. Read `git status` first so nothing unexpected goes in.

**Confirm it worked**

1. Open https://github.com/siddharth-thatavarthy/siddharth-thatavarthy.github.io/actions
2. The newest "Deploy to GitHub Pages" run should get a green check, usually within a few minutes.
3. Open the live site, refresh, and check the change on a computer and a phone.

**If it fails**

1. Click the failed run, then the red step, and copy the error into your AI tool.
2. Run `npm run build` locally, fix, and push again. The previous version usually stays live meanwhile.

**Undo the last published change** (adds a new commit; history is kept):

```bash
git revert HEAD
git push
```

**Settings:** in the repo, Settings → Pages → Source must stay on **"GitHub Actions"**. Only the repo owner changes settings; agents never do.

## 5. Design rules

Keep the existing look unless Siddharth asks to change it: calm, minimal, Apple-style, navy and cobalt, with "liquid glass" (frosted, see-through) menu and cards.

| Name | Value | Use |
|---|---|---|
| `--bg` | `#0b1220` | Navy page background |
| `--ivory` | `#edf2f9` | Light text, top panel |
| `--brand` | `#1f3f8f` | Cobalt accent on light areas |
| `--ink` | `#101a2e` | Dark text on light areas |
| `--muted` | `#b4bfd3` | Secondary text on navy |
| `--link` | `#a9c3ff` | Links on navy |

- **Theme:** a dark navy page with a light top panel.
- **Fonts:** Instrument Serif (headings), Manrope (everything else), self-hosted through Fontsource.
- **No third-party requests:** no external fonts, scripts, analytics, embeds or hot-linked images.
- **Spacing:** generous and consistent, mostly multiples of 8px. Rounded pills and soft corners (20–32px). Content width about 1040px; top panel 1224px.
- **Contrast:** meet WCAG AA (the common accessibility standard): 4.5:1 for normal text, 3:1 for large text and focus outlines.
- **Keep:** keyboard access, visible focus outlines, "Skip to content", the phone menu below 760px, and the reduced-motion and reduced-transparency rules.
- No sideways scrolling at 320px wide.

## 6. Privacy and safety rules (non-negotiable)

- Never publish his phone number, street address, or any ID or certificate number. His location is city only: Riverside, CA. (Cities of schools and employers are fine.)
- Never commit his resume, certificate images or screenshots. Resumes often contain a phone number.
- No patient information or patient stories. No Kaiser or other organization logos. Nothing implying an employer or organization endorses him.
- Don't add clinical duties beyond what `src/pages/index.astro` already says.
- Don't add a photo, email or organization name without Siddharth's approval. No watermarked or unlicensed images.
- Never invent or exaggerate: no made-up hours, scores, GPA, research, shadowing, application status, awards or metrics. Ask him, and add only what he confirms.
- Never commit secrets, tokens or passwords.
- Deleting something later does not remove it from public history. Check before committing.

## 7. Working rules for the agent

1. Read this file and the files you will change first.
2. Explain in plain language. Ask when a fact is missing.
3. Make small changes, one topic at a time.
4. Run `npm run build`.
5. Show a local preview and a summary of what changed. **Wait for Siddharth's approval before committing to `main` or pushing.**
6. Use clear commit messages.
7. Never force-push or rewrite history.
8. Don't change repo settings or the deploy workflow without explaining why and getting approval.
9. Don't add dependencies without saying why.

## 8. Maintenance

**Every few months**

- Are all "Present" roles still current? Any new role, skill or certification?
- Is the "looking for" line still true?
- Click every button and link, including the email.
- Check the live site on a phone and with the keyboard (Tab key).
- Run a Lighthouse check (a free page-quality test in Chrome's developer tools) for performance and accessibility; aim for 95+. Check contrast after any color change.
- Dependencies: `npm outdated` lists newer versions, `npm audit` lists known security warnings. Update carefully, build, preview. **Don't run `npm audit fix --force`**; it can break the site.

**When life changes**

- Graduation: education dates, "Pre-med", "Psychology at UC Riverside", `title`, `description`, About.
- New role: add it, end the old one, review the top four words.
- Applying to medical school: change the goal line only with his wording. Don't state application status unless he asks.

## 9. Troubleshooting

| Problem | First thing to try |
|---|---|
| Build fails | Read the first error line. Usually a missing comma or quote near your edit. |
| Site not updating | Check `git status` shows nothing unpushed, then check the Actions page. Then hard-refresh and wait 10 minutes. |
| Photo too large or slow | Rerun the photo command in section 3. |
| Photo badly cropped | Use a taller photo with the face centered. |
| Broken link | Check the full address, including `https://` or `mailto:`. |
| Wrong Node version | `node -v`; install Node 24, then `npm ci`. |
| `npm` not found | Install Node.js, then reopen the terminal. |
| `git push` refused | Sign in to GitHub. If it says you're behind, run `git pull`. Never force. |

## 10. First message to your AI tool

> Read AGENTS.md, then help me update my site. I'm not a developer, so explain each step simply. Here's what I want to change: [describe it]. Don't make anything up, show me a preview before pushing, and wait for my OK.
