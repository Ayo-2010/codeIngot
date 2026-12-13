# codeIngot

Learn HTML, CSS and JavaScript by writing real code — every lesson ends in a running editor with tests that either pass or tell you why they didn't.

[![codeIngot homepage](docs/preview.jpg)](https://codeingot.vercel.app)

**Live:** https://codeingot.vercel.app

## Screenshots

### Homepage
![Homepage](./assets/screenshots/homepage.png)

### Coding workspace
![Coding workspace](./assets/screenshots/workspace.png)

### Mobile view
![Mobile view](./assets/screenshots/mobile.png)

## The problem

Most beginner programming courses show a video, print a snippet, and ask you to copy it. The learner can follow along and still freeze when faced with a blank file, because nothing in the course ever asks them to produce code that is checked.

codeIngot flips that: the lesson is the editor. You write the code, you run it, and a test suite decides whether the concept actually landed. Lessons build toward challenges and five complete capstone projects rather than ending at a multiple-choice quiz.

## What it is

- **Guided courses and learning paths** — structured HTML, CSS and JavaScript lessons with a table of contents and next/previous navigation.
- **In-browser code workspace** — editor, live preview and a console side by side, so every change is visible immediately.
- **Real tests, not self-reporting** — lesson challenges run assertions and report pass/fail, with XP awarded for completed work.
- **Challenges and capstone projects** — shorter exercises plus five complete projects that combine everything into a working application.
- **Reference library** — searchable HTML and CSS references (tags, attributes, selectors, properties, units, colours, entities and more) that stay open beside the lesson.
- **Accounts and progress sync** — email, Google and phone sign-in through Firebase; progress, XP and streaks follow the learner between devices. The app still works without Firebase configured.
- **Command palette** — keyboard-first navigation across lessons, references and projects.
- **Admin view** — a protected area for reviewing course content and platform activity.

## Stack

| Concern | Choice |
| --- | --- |
| Framework | Nuxt 4 (Vue 3, file-based routing, SSR/SSG) |
| Language | TypeScript |
| Styling | Tailwind CSS through Nuxt UI conventions and local design tokens |
| Editor | Custom in-browser code workspace with sandboxed preview and test runner |
| Auth and data | Firebase Authentication + Cloud Firestore |
| Analytics | Vercel Analytics |
| Testing | Vitest (unit) and Playwright (end-to-end) |
| Hosting | Vercel |

The course content, lesson checks and reference data live in the repository, so the app is useful even before a backend is connected.

## Run it locally

```bash
npm install
cp .env.example .env      # optional: add Firebase keys to enable sign-in
npm run dev               # http://localhost:3000
```

Firebase is optional for local reading. With `NUXT_PUBLIC_FIREBASE_ENABLED=false`, lessons and the editor still run; only accounts and cloud sync are unavailable.

| Script | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run generate` | Static generation |
| `npm run preview` | Preview the production build |
| `npm run typecheck` | Vue and TypeScript checks |
| `npm run test` | Unit tests |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run check:bundle` | Bundle-size check |

## Structure

```
app/
  components/editor/     # editor, preview, console, test runner
  components/learn/      # lesson shell, table of contents, progress
  pages/                 # courses, lessons, challenges, projects, reference
  composables/           # auth, progress, courses, command palette, SEO
  data/                  # course and reference content
server/                  # API routes and Firebase admin helpers
e2e/                     # Playwright specs
tests/                   # Vitest specs
```

## What I'd do next

1. **Make the test runner explain failures better.** A failing assertion should name the concept it checks and link to the relevant section of the lesson, not just print an expected/actual diff.
2. **Add a review queue.** Spaced repetition for concepts a learner failed twice would turn one-off lessons into retained knowledge.
3. **Publish a course-authoring format.** Right now content and checks live together in the repo; a documented schema plus a validation script would let other people contribute lessons safely.
4. **Offline lessons.** Cache the current lesson and editor so a dropped connection doesn't end a session, then sync progress when it returns.
5. **Instrument the funnel.** Track lesson start → first run → tests passed → next lesson, so weak lessons can be found from data instead of guesswork.

## License

MIT for the application code. Course copy and reference content are original to this project.
