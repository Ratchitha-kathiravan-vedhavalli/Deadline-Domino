# Deadline Domino

Deadline Domino is a dark-first student workload planner that auto-schedules weekly assignments and reveals how changing one estimate ripples across upcoming deadlines. Built as a single, self-contained HTML/CSS/JavaScript dashboard (`index.html`), it runs directly in the browser with no backend required.

## Key Features

- **Dark-first design with persistent theme toggle** — Built with CSS custom properties (`#0B0D14` background, `#151927` navy panels, violet/cyan accents, coral for at-risk deadlines, and mint for completed work). Remembers dark or light mode preference in `localStorage`.
- **Weekly overview & live stats** — Highlights the next upcoming deadline, a weekly workload utilization bar, and three live computed metrics: **hours scheduled**, **assignments at risk**, and **available study time**.
- **Interactive 7-day timeline** — Displays daily capacity bars, color-coded assignment blocks, and deadline markers across Monday–Sunday. Automatically stacks into vertical day cards on mobile.
- **Domino Effect ("What if?") simulator** — Pick any active assignment and adjust its estimated hours via slider or quick buttons (`-1h`, `+1h`, `+2h`, `+4h`). Preview changes recalculate instantly, highlight shifted blocks with smooth animations, explain the impact in plain English, and compare original vs. revised unscheduled hours. Nothing is saved until you click **Apply changes**.
- **Upcoming assignments panel & slide-over editor** — Filter by `All`, `Active`, `At risk`, or `Done`. Mark work complete, edit details with inline validation, or delete with an Undo toast. Supports keyboard navigation (`Escape` to close, focus trapping inside the editor).
- **One-click demo week** — Preloads a balanced 7-assignment sample week (`20.5 / 24.0 hrs`, `0 at risk`) crafted so sliding `+2 hrs` on **Algorithms Problem Set** triggers a clear chain reaction across the week.
- **Local persistence & capacity controls** — Adjust weekday and weekend daily study limits anytime; all data saves automatically in your browser.

## Tech Stack

- **Frontend:** Self-contained single-file HTML5, modern CSS (custom properties, Flexbox/Grid, `prefers-reduced-motion` support), and readable vanilla JavaScript (`index.html`).
- **Typography:** Google Fonts (`Plus Jakarta Sans` & `JetBrains Mono`) with system font fallbacks.
- **Tooling & Template:** Built and hosted in **Google AI Studio** with **Vite**, **TypeScript**, and **Express** configured in `package.json`.
- **Gemini API / `@google/genai`:** The workspace includes the `@google/genai` (`^2.4.0`) SDK and `GEMINI_API_KEY` environment variable template from the Google AI Studio starter. **Deadline Domino currently makes zero live Gemini API calls at runtime**, so the app works completely offline and without an API key.

## Local Setup & Installation

### Option 1: Open directly (fastest)
Because the entire dashboard lives in `index.html`, you can double-click `index.html` or open it directly in any modern browser—no install required.

### Option 2: Run with Vite dev server
1. Install dependencies:
   ```bash
   npm install
   ```
2. *(Optional — only needed if you later add Gemini AI features)* Create a local `.env` file from `.env.example` and add your API key:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and set:
   ```env
   GEMINI_API_KEY="YOUR_ACTUAL_GEMINI_API_KEY"
   ```
   `.env` is excluded by `.gitignore` so your key is never committed to GitHub.
3. Start the dev server:
   ```bash
   npm run dev
   ```
4. Build for production into `dist/`:
   ```bash
   npm run build
   ```

## Usage

1. **Review your week** — Check the hero workload indicator, next deadline, and three stat cards at the top.
2. **Test the Domino Effect** — In the **What if?** panel, select **Algorithms Problem Set** and slide to `+2 hrs` (or tap `+2h`). Watch **Chemistry Lab Report**, **Calculus III Quiz Prep**, and **Statistics Data Project** shift across the timeline.
3. **Commit or discard** — Click **Reset preview** to snap back to the saved schedule, or **Apply changes** to save the new estimate.
4. **Manage assignments** — Use **Add assignment** to create tasks, or click any timeline block / sidebar row to edit, mark complete, or delete (with Undo).
5. **Adjust daily limits** — Change weekday or weekend study caps near the top to immediately recalculate risk and available study time.
6. **Reset anytime** — Click **Load demo week** to restore the sample schedule.

## How the Scheduling Logic Works

All scheduling code lives cleanly inside the `<script>` tag of `index.html`:

- `createDemoAssignments()` — Generates the sample week designed to demonstrate the Domino Effect.
- `sortForScheduling(list)` — Sorts incomplete tasks by earliest due day, then priority, then title.
- `buildSchedule(assignments, weekdayCap, weekendCap)` — Runs a greedy earliest-deadline-first pass across Mon–Sun and flags any work landing after its due day or left unscheduled as **At risk**.
- `getPreviewAssignments(targetId, delta)` — Builds a non-mutating copy of your tasks for live previewing.
- `compareSchedules(baseline, preview, targetTask, delta)` — Computes which assignments shifted day spans, detects new at-risk items, and generates the plain-English summary.
- `renderTimeline(displaySchedule, diff, isPreview)` — Renders day columns, capacity bars, deadline markers, and smooth FLIP animations (`transform`) for shifted blocks.
