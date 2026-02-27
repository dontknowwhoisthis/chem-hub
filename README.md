# Chem Hub — CBSE Chemistry Interactive Learning Platform

Chem Hub is an educational web app for Class 9–12 (and early undergraduate bridge learners) to learn chemistry through interactive simulations, guided problem-solving, adaptive practice, and clear visual explanations.

---

## 1) Recommended Tech Stack (Confirmed)

Based on your assumptions, this stack is a strong fit for fast MVP delivery + future scalability:

### Frontend
- **React + TypeScript + Vite** for fast development and type-safe UI.
- **Tailwind CSS + Headless UI** for responsive, accessible components.
- **State management**:
  - **Zustand** for UI/session state (lightweight, simple).
  - **TanStack Query** for server data (lessons, quizzes, progress).
- **Routing**: React Router.

### Interactive Visualizations
- **D3.js** for 2D charts and dynamic concept visualizations (gas laws, rates, equilibria).
- **Canvas/WebGL** for higher-performance simulations (particle/reaction animation).
- **3D molecular viewer** (optional in MVP): `3Dmol.js` or `NGL` integration.

### Backend/API
- **Node.js + NestJS** (or Express/Fastify) with TypeScript.
- **PostgreSQL** via Prisma ORM.
- **Redis** for quiz/session caching and adaptive engine quick lookups.
- **Auth**: Clerk/Auth0 or custom JWT.

### Content/Data Layer
- Lessons structured as modular JSON/MDX bundles by:
  - `board -> class -> chapter -> concept -> activity`.
- Searchable glossary with synonyms (e.g., “ionic bond” = “electrovalent bond”).

### Accessibility & Quality
- WCAG 2.1 AA oriented implementation:
  - Full keyboard navigation.
  - ARIA labels and semantic landmarks.
  - Screen-reader friendly explanation text + alt for visual components.

### Deployment
- **Frontend**: Vercel / Netlify.
- **Backend**: Render / Railway / Fly.io.
- **DB**: Supabase/Neon/Postgres managed service.
- **Monitoring**: Sentry + PostHog (optional analytics).

---

## 2) Product Architecture Plan

## 2.1 High-Level Modules
1. **Learning Experience Module**
   - Topic pages
   - Interactive simulations
   - Step-by-step solution flow
2. **Assessment Module**
   - Adaptive quizzes
   - Hint engine
   - Attempt history
3. **Progress & Motivation Module**
   - Mastery levels per chapter
   - Badge awarding engine
   - Streaks and revision recommendations
4. **Content Management Module**
   - Lesson metadata
   - Glossary and formula sheets
   - Curriculum mappings to CBSE chapters
5. **Analytics Module (Phase 2+)**
   - Concept confusion detection
   - Time-on-task and drop-off insights

## 2.2 Data Flow
- User opens chapter page → UI fetches chapter metadata + progress snapshot.
- User launches simulation → local simulation state updates in real-time in client.
- User submits quiz answer → backend evaluates, updates adaptive difficulty, returns hint/next question.
- Progress service updates mastery score + badge eligibility asynchronously.

## 2.3 State Management Strategy
- **Local component state**: sliders, toggles, simulation parameters.
- **Global app state (Zustand)**: auth profile, current class/chapter context, UI preferences.
- **Server state (TanStack Query)**: lessons, quizzes, progress, glossary search results.
- **Persistence**: optimistic UI for quiz attempts, eventual consistency with retry.

---

## 3) MVP Feature List (Prioritized)

At least 5 core features included below (MVP includes 6):

1. **Interactive simulations with adjustable parameters** (P0)
2. **Step-by-step problem walkthroughs with hints** (P0)
3. **Adaptive quizzes** (P0)
4. **Synchronized visualizations with explanations** (P0)
5. **Sandbox mode (guided exploration)** (P1)
6. **Progress tracking + mastery badges** (P1)

## 3.1 Prioritized User Stories + Acceptance Criteria

### US-01 (P0): Reaction Rate Simulator
As a student, I can change concentration/temperature and instantly see reaction rate changes.
- **Acceptance Criteria**:
  - Given parameter changes, graph updates in <100ms on modern devices.
  - Explanation panel updates with plain-language interpretation.
  - Keyboard control works for sliders.

### US-02 (P0): Guided Problem Walkthrough
As a student, I can solve numericals step-by-step and request hints.
- **Acceptance Criteria**:
  - Each step has reveal + rationale.
  - Hints are progressive (Hint 1 < Hint 2 < full solution).
  - Final answer verification supports tolerance for decimal rounding.

### US-03 (P0): Adaptive Quiz Engine
As a learner, quiz difficulty should adjust based on my recent performance.
- **Acceptance Criteria**:
  - 3 consecutive correct answers increases difficulty tier.
  - 2 incorrect answers lowers tier and gives remediation concept link.
  - User can view correctness explanation after each question.

### US-04 (P0): Synchronized Explanation + Visual
As a learner, when reading a concept explanation, visuals update with the highlighted step.
- **Acceptance Criteria**:
  - Clicking text step highlights corresponding graph/model region.
  - Screen readers receive equivalent textual update.

### US-05 (P1): Titration Sandbox
As a learner, I can run guided titration and observe pH curve behavior safely.
- **Acceptance Criteria**:
  - User can change acid/base concentration and volume increment.
  - Endpoint visualization clearly indicates equivalence point.

### US-06 (P1): Progress and Badges
As a learner, I can see chapter mastery and earned badges.
- **Acceptance Criteria**:
  - Mastery score shown per chapter (0–100).
  - Badge awarded on thresholds (e.g., 80% mastery + quiz streak).

---

## 4) Wireframe / Component Outline (ASCII)

```text
+--------------------------------------------------------------------------------+
| Top Nav: [Class] [Chapter] [Search Glossary] [Profile/Progress]              |
+--------------------------------------------------------------------------------+
| Left Sidebar (Desktop)        | Main Learning Canvas                           |
| - Concepts list               | +--------------------------------------------+ |
| - Formula sheet               | | Simulation Panel                            | |
| - Practice set                | | sliders: T, concentration, pressure         | |
|                               | | graph/model output                           | |
|                               | +--------------------------------------------+ |
|                               | +--------------------------------------------+ |
|                               | | Explanation + Steps + Hint Buttons          | |
|                               | +--------------------------------------------+ |
|                               | +--------------------------------------------+ |
|                               | | Quick Quiz (adaptive)                       | |
|                               | +--------------------------------------------+ |
+--------------------------------------------------------------------------------+
| Mobile: Sidebar collapses into bottom tabs: [Learn] [Sim] [Quiz] [Progress]  |
+--------------------------------------------------------------------------------+
```

### Key React Components
- `AppShell`
- `ChapterLayout`
- `SimulationPanel`
- `ParameterControls`
- `ConceptExplanationPanel`
- `StepWalkthrough`
- `AdaptiveQuizCard`
- `ProgressDashboard`
- `GlossarySearch`

---

## 5) Sample Code Snippets (Core Interactives)

## 5.1 Reaction Rate Simulator (simplified)

```tsx
import React, { useMemo, useState } from "react";

type Params = { concentration: number; temperatureC: number };

function estimateRate({ concentration, temperatureC }: Params) {
  const tempFactor = Math.exp((temperatureC - 25) / 15); // pedagogical approximation
  return concentration * tempFactor;
}

export default function ReactionRateSimulator() {
  const [concentration, setConcentration] = useState(1.0);
  const [temperatureC, setTemperatureC] = useState(25);

  const rate = useMemo(
    () => estimateRate({ concentration, temperatureC }),
    [concentration, temperatureC]
  );

  return (
    <section aria-label="Reaction rate simulator">
      <h2>Reaction Rate Simulator</h2>

      <label>
        Concentration (mol/L): {concentration.toFixed(2)}
        <input
          type="range"
          min={0.1}
          max={2.0}
          step={0.1}
          value={concentration}
          onChange={(e) => setConcentration(Number(e.target.value))}
        />
      </label>

      <label>
        Temperature (°C): {temperatureC}
        <input
          type="range"
          min={0}
          max={100}
          step={1}
          value={temperatureC}
          onChange={(e) => setTemperatureC(Number(e.target.value))}
        />
      </label>

      <p>Estimated relative rate: <strong>{rate.toFixed(2)}</strong></p>
    </section>
  );
}
```

## 5.2 Adaptive Difficulty Logic (simplified)

```ts
type Difficulty = "easy" | "medium" | "hard";

export function nextDifficulty(
  current: Difficulty,
  recentResults: boolean[]
): Difficulty {
  const last3 = recentResults.slice(-3);
  const last2 = recentResults.slice(-2);

  if (last3.length === 3 && last3.every(Boolean)) {
    return current === "easy" ? "medium" : "hard";
  }

  if (last2.length === 2 && last2.every((x) => !x)) {
    return current === "hard" ? "medium" : "easy";
  }

  return current;
}
```

## 5.3 Titration Curve Data Generator (simplified pedagogical model)

```ts
export function titrationCurvePoints({
  acidM,
  acidVolumeMl,
  baseM,
  maxBaseAddedMl,
}: {
  acidM: number;
  acidVolumeMl: number;
  baseM: number;
  maxBaseAddedMl: number;
}) {
  const acidMoles = acidM * (acidVolumeMl / 1000);
  const points: Array<{ baseAddedMl: number; pH: number }> = [];

  for (let ml = 0; ml <= maxBaseAddedMl; ml += 1) {
    const baseMoles = baseM * (ml / 1000);
    const excessH = acidMoles - baseMoles;

    let pH: number;
    if (excessH > 0) {
      pH = -Math.log10(excessH / ((acidVolumeMl + ml) / 1000));
    } else if (Math.abs(excessH) < 1e-9) {
      pH = 7;
    } else {
      const excessOH = -excessH;
      const pOH = -Math.log10(excessOH / ((acidVolumeMl + ml) / 1000));
      pH = 14 - pOH;
    }

    points.push({ baseAddedMl: ml, pH: Number(pH.toFixed(2)) });
  }

  return points;
}
```

---

## 6) Phased Delivery Plan

## Phase 0 (1 week): Foundations
- Define CBSE chapter coverage (start with 2 pilot chapters/class).
- Build design system tokens, accessibility baseline, and content schema.
- Setup CI, linting, testing harness.

## Phase 1 (3–4 weeks): MVP Build
- Core chapter pages + glossary.
- 2–3 interactive simulations (gas laws, rates, equilibria).
- Step-by-step walkthrough module.
- Adaptive quiz engine (basic tiering rules).
- Progress dashboard + initial badges.

## Phase 2 (2–3 weeks): MVP Hardening
- Improve simulation performance.
- Add sandbox titration and pH visualizer.
- Better hint quality and explanation authoring tools.
- Cross-device QA and accessibility audit.

## Phase 3 (post-MVP enhancements)
- Learning analytics and concept confusion heatmaps.
- Offline mode (PWA + cached lessons/quizzes).
- Multilingual support (English + Hindi starter).
- Teacher dashboard and classroom assignment mode.

---

## 7) Testing Strategy

### Frontend
- Unit tests: Vitest + React Testing Library.
- E2E: Playwright (critical flows: simulation interaction, quiz progression, profile progress).
- Accessibility checks: axe-core automation + keyboard-only QA.

### Backend
- Unit/integration tests: Jest.
- API contract tests for quiz + progress endpoints.

### Suggested Quality Gates
- Lint + Typecheck + Unit tests on every PR.
- E2E smoke tests on main branch merges.
- Lighthouse score target: 85+ mobile performance on core pages.

---

## 8) Local Run & Build Steps (Suggested)

```bash
# frontend
pnpm install
pnpm dev

# backend
pnpm install
pnpm prisma migrate dev
pnpm dev

# checks
pnpm lint
pnpm test
pnpm build
```

---

## 9) Suggested Hosting and DevOps

- Use monorepo (`apps/web`, `apps/api`, `packages/content`, `packages/ui`).
- Separate preview environments for each PR.
- Nightly backup for learner progress database.
- Observability baseline: error rate, quiz API latency, simulation render FPS metrics.

---

## 10) Final Recommendation

Proceed with the stack above (React + TypeScript + D3/Canvas + Node/Nest + Postgres). It is balanced for rapid iteration, educational interactivity, and long-term maintainability. The MVP should focus on **high-impact interactivity + adaptive learning loop**, then add analytics, offline, and multilingual enhancements in Phase 3.
