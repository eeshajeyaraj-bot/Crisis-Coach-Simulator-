<img src="docs/brand/banner.svg" alt="CrisisCoach — scenario-based practice with AI-assisted feedback" width="100%">

**CrisisCoach is a scenario-based practice app that turns a decision into feedback, and a session into a reflection.**

<p>
  <a href="#getting-started"><strong>Run it locally</strong></a> &nbsp;·&nbsp;
  <a href="#how-it-works"><strong>How it works</strong></a>
</p>

## Why it exists

Knowing what to do in an emergency is different from deciding under stress. CrisisCoach lets a learner practise that decision in a calm setting, then explains why a response helps or harms, and shows how their choices add up over a session.

## What it does

- **Scenarios** — 60 multiple-choice scenarios across 12 categories: women safety, animal safety, road accidents, campus emergencies, natural disasters, fire emergencies, mental and emotional crisis, laboratory safety, environmental hazards, home safety, medical emergencies and electrical hazards.
- **AI-assisted feedback** — after each answer, a coach returns a tone, a key takeaway, an explanation, a practical tip and a realistic consequence of the learner's specific choice.
- **Training aids** — a training-mode toggle, a confidence meter, a consequence display and a decision-pattern insight.
- **After-action report** — a reflection built from the decisions stored for the session.
- **Progress** — accounts with per-category progress and a dashboard.

## How it works

```mermaid
flowchart LR
    A[React + TypeScript UI] --> B[Scenario and quiz flow]
    B --> C[Supabase Auth session]
    C --> D[evaluate-answer Edge Function]
    D --> E[Verify user and validate input]
    E --> F[AI model]
    F --> G[Structured feedback JSON]
    G --> H[(decision_logs)]
    H --> I[After-action report]
```

| Look at | To see |
|:--|:--|
| [`src/data/scenarios.ts`](src/data/scenarios.ts) | The scenario content model and the scenarios themselves |
| [`src/pages/Quiz.tsx`](src/pages/Quiz.tsx) | The decision flow, the Edge Function call and decision logging |
| [`supabase/functions/evaluate-answer`](supabase/functions/evaluate-answer/index.ts) | Session check, input validation and the model call |
| [`src/pages/AfterActionReport.tsx`](src/pages/AfterActionReport.tsx) | The report assembled from stored decisions |
| [`src/components/training`](src/components/training) | Confidence meter, consequence display and decision-pattern insight |
| [`supabase/migrations`](supabase/migrations) | The `profiles`, `user_progress` and `decision_logs` tables |

**A note on authentication.** The `evaluate-answer` function is configured with `verify_jwt = false` in [`supabase/config.toml`](supabase/config.toml), because it performs its own check instead: it requires an `Authorization` header and rejects the request unless Supabase confirms a signed-in user.

## Built with

| Layer | Technologies |
|:--|:--|
| Frontend | React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui |
| Backend | Supabase Auth and Postgres · Edge Functions (Deno) |
| AI | Gemini 2.5 Flash through the Lovable AI Gateway |

The project was originally scaffolded in [Lovable](https://lovable.dev).

## Getting started

```bash
git clone https://github.com/eeshajeyaraj-bot/Crisis-Coach-Simulator-.git
cd Crisis-Coach-Simulator-
npm install
cp .env.example .env   # then add your own Supabase values
npm run dev
```

The app reads these variables:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_PROJECT_ID=
```

**AI feedback.** Deploy the Edge Function to your own Supabase project and set its secret there. The function reads `LOVABLE_API_KEY` from the function environment, so the key never reaches the browser.

```bash
supabase functions deploy evaluate-answer
supabase secrets set LOVABLE_API_KEY=your-key
```

Other scripts: `npm run build`, `npm run lint`, `npm run preview`.

## Security

Only the Supabase **publishable** key belongs in the browser. Never commit service-role keys or the AI gateway key; keep them in Supabase secrets.

## About

A team project. See the [commit history](https://github.com/eeshajeyaraj-bot/Crisis-Coach-Simulator-/commits/main) for individual contributions.

---

<sub>Part of the <a href="https://github.com/eeshajeyaraj-bot">EB.</a> project portfolio.</sub>
