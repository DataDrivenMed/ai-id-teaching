# AI-ID Teaching Studio

**Teaching infectious disease reasoning in the age of generative AI**

Primary tagline: **Reason first. Critique AI. Learn under faculty supervision.**

This is a synthetic, faculty-controlled educational prototype for infectious disease reasoning, antimicrobial stewardship, diagnostic uncertainty, and safe AI critique.

## Important safety boundary

AI-ID Teaching Studio is a synthetic educational prototype only. It is not intended for diagnosis, treatment, antimicrobial decision-making, triage, documentation, clinical decision support, or patient care. All cases are synthetic. AI outputs are static mock teaching artifacts, not clinical recommendations. The prototype is not clinically validated.

## Version

This package is the **Vercel Static Clean Build**.

It intentionally does not use npm, Next.js, React, Tailwind, TypeScript, node_modules, or a build pipeline. It is designed to deploy on Vercel as a static site from GitHub with the fewest possible failure points.

## Files

```text
index.html
styles.css
app.js
vercel.json
.gitignore
README.md
```

## How to run locally

Open `index.html` in a browser.

No install command is required.

## How to deploy to Vercel from GitHub

1. Upload these files directly to the root of a GitHub repository.
2. In Vercel, create a new project and import the GitHub repo.
3. Use these settings:

```text
Framework Preset: Other
Install Command: leave empty
Build Command: leave empty
Output Directory: leave empty or use ./
Root Directory: ./
```

4. Deploy.

## Key routes

This static app uses hash-based routing, so these pages are available after deployment:

```text
/#/
/#/cases
/#/student/demo
/#/case/case-003
/#/faculty/dashboard
/#/student/dashboard
/#/faculty/builder
/#/governance
/#/alignment
/#/about
```

## Prototype AI model status

No live AI model is used.

All AI recommendations are mock teaching artifacts stored in the seed data inside `app.js`. This keeps the prototype safe, deterministic, reproducible, and faculty-reviewable.

## Future roadmap

A future production version could be rebuilt with:

- Next.js and TypeScript
- Supabase or Postgres
- Authentication and role-based access
- Faculty case version control
- Learner progress tracking
- Faculty-approved RAG
- Live AI APIs limited to educational use
- Audit logs and governance workflows

## No patient-care use

This repository must not be used for clinical diagnosis, treatment, antimicrobial decision-making, triage, documentation, or patient care.
