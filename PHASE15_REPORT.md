# Phase 15 — Build Workspace Premium Experience

## 1. Phase

**Phase 15 — Build Workspace Premium Experience.**
Scope: `build.html` and the Build-specific CSS/JS only. No backend feature work, no
Projects or Settings redesign, no Phase 16 work.

## 2. Implemented

The Build page is now a single coherent working surface ordered
**project → idea → configuration → action → connections**, with the live run in a
companion panel.

- **Project context first.** When the page is opened with `?project=<id>` the
  project is stated before anything else ("Building from project", the project's
  name, and its status), with "All projects" and "Clear" to leave it. With no
  project the block is absent entirely rather than showing an empty frame.
- **The prompt composer is the visual centre of the page.** Labelled textarea,
  live character count, "Use an example", and idea chips that only fill the
  composer. It is a writing surface, not a chat box: no bubbles, avatars,
  threads, typing indicators, or message history.
- **Configuration is explicit and self-describing.** A readiness note states
  "Ready to build" (or "Configuration required" with what is missing), the
  provider and model are two real selects fed from the server catalogue, the API
  key field explains its own lifetime, and a credential line beneath reports
  `Not configured | Checking | Valid | Invalid | Unavailable` in words, not only
  colour.
- **The primary action sits directly under the configuration** and reads the
  state machine: `Build Game → Building (disabled) → Stopping… → Build again` /
  `Try again` on failure. Its supporting line always says what will happen
  ("Runs on the BuildMind server", "Real run — stop any time").
- **Connections are honest.** Roblox and Roblox Studio render as
  "External integration required — Not available on this server" when the
  backend reports them unconfigured. Nothing is invented to look connected.
- **The run panel** carries the BuildMind-native visualisation, the current stage
  as the largest thing on screen ("Planning — Structuring gameplay and systems",
  "2 of 7"), real progress, the seven-step timeline, and the live activity feed.
  When the run completes the pipeline steps aside and the result card becomes the
  conclusion.
- **Result** reports only what exists: game concept name, `Complete`, validation
  `Passed`, created `Just now`, plus **Open project** (deep link into Projects)
  and **Build again** (same project, real new run).

Dead surface removed this phase: `.result__note`, `.result__link`,
`.field__state` and the unused `el.feedPanel` reference.

## 3. Real Integration

Unchanged and preserved end to end:
`UI → page/controller → mode selector → remote services → transport → backend`.

- `apiClient.js` remains the only HTTP transport. No page-level `fetch`.
- `sseClient.js` remains the only `EventSource` owner — one stream, with run id,
  sequence tracking, `?after=` replay, reconnect, cleanup on `pagehide`, logout,
  session expiry and terminal frames. Server-confirmed stop
  (`Stop → Stopping… → server confirmation → Stopped`) and a retry that produces a
  genuinely new `runId` were both re-verified against the live backend.
- Provider catalogue, model lists and credential validation come from the real
  `/api/v1/ai/*` endpoints. The model list is derived from the selected provider
  and never fabricated.
- Roblox and Studio states come from `/api/v1/roblox/status` and
  `/api/v1/studio/status`.
- Activity feed entries are exactly the `activity` strings the backend emits for
  real SSE frames. Nothing is synthesised, and no percentage is invented — the
  discrete values (2, 12, 28, 58, 74, 84, 94, 100) originate on the server.

**One display-only normalisation.** When a run enters `testing` / `fixing` /
`validating` the server emits the bare slug as the activity text
(`emit(..., \`${target}\`)` in `buildOrchestrator.ts`). Rather than surface the
internal word "validating" to the user, the Build renderer maps a message that is
*exactly* a known stage slug to that stage's own human label
("Validating the result"). Every other message is passed through byte-for-byte.
This is presentation of a real event, not replacement of one.

## 4. UX

- Prompt block is generous (148px minimum) with a clear focus ring, an accessible
  label, a counter and inline validation; it stays the dominant control at every
  width.
- Configuration explains itself before the controls and again beneath them, so a
  disabled action is never a mute dead end.
- The action bar sits **in flow immediately after configuration**. It is not
  docked, not fixed and not sticky — see §9 for the measurements that forced that
  decision.
- Desktop reading order: idea → configuration → action → connections, with the
  live panel alongside. Mobile collapses to one column in the required priority
  order (project → prompt → configuration → action → status → timeline →
  activity → result) with the timeline vertical.
- Errors are calm sentences ("Describe the game you want to build.",
  "Add a provider key to run a build.", "The service is unavailable").

## 5. Animation

- Animation only marks real transitions. The active timeline step fades and
  expands; completed steps settle statically; the connector rail fills as stages
  are actually reached.
- During a run exactly one indeterminate clock exists: a single 200ms interval
  that updates the elapsed-time readout and retires itself the moment the build
  leaves a running status. There is no second timer, no `setTimeout` chain and no
  simulated stage advance.
- The earlier "sliced text" defect is fixed structurally rather than with a
  timer: the description now grows its box first and fades in after
  (`opacity 140ms ... 110ms` on open), and fades out before collapsing on close.
  Verified with a per-frame sampler: **0 sliced-text frames** across a full run.
- Elapsed time is labelled (`Running 0.4s` / `Ran 4.1s`) instead of a bare "0.4s"
  that read like a stage duration.
- Reduced motion: `{running: 0, total: 0}` — every animation and transition is
  neutralised, all `[data-reveal]` content is visible, and a full build still
  reaches `100%` and 7 completed steps with the result shown.

## 6. Accessibility

- One `aria-live` region (`#build-live`) announces meaningful build-state
  changes; the activity feed is `aria-live="off"` so it cannot drown it.
- Progress is a real `role="progressbar"` with `aria-valuenow` maintained from
  real progress; the timeline is an ordered list with `aria-current="step"` on
  the active stage.
- Fields carry labels (`for`/`id`), `aria-invalid` on failure and inline error
  text linked by id. The API key field has a labelled visibility toggle.
- Buttons keep button semantics through every state (`Ready / Hover / Pressed /
  Disabled / Building / Stopping / Error`); duplicate submission is blocked by a
  single run lock, not by a dataset side channel.
- Focus is visible on every control; the header controls and composer controls
  are all reachable and none are hidden at any scroll offset.

## 7. Security

- API keys are never written to `localStorage`, `sessionStorage`, the URL, DOM
  attributes, `console`, logs or global state. The field is cleared within 120ms
  of submit and the credential line only ever says that the server holds it.
- Validation is not per keystroke; it happens on deliberate actions.
- CSP unchanged, no external requests, no new scripts, no tracking.
- No unsafe `innerHTML` with user-controlled values — the feed builds nodes and
  assigns `textContent`.
- Raw backend errors, SQL, stack traces, filesystem paths, secrets and raw JSON
  never reach the UI; every failure maps to a human sentence.
- Auth gates, CSS variables, CSRF header usage, HttpOnly cookie session and the
  existing route guards are untouched.

## 8. Performance

Measured at 1280×800 against the live backend:

| Measurement | Idle | After a completed run |
|---|---|---|
| DOM nodes | 425 | 461 |
| Forced reflows during render | 0 | 0 |
| JS heap | 10 MB | 10 MB |
| Running segments in `document.getAnimations()` | 13 | 17 (residual CSS `ambient-drift` / `pulse-dot`) |

- Timers scheduled during a run: **1 interval + 31 timeouts + 40 rAF**. The
  interval count returns to **0** once the run settles.
- A truly idle page schedules **0** rAF. The 18-40 rAF seen inside an
  evaluation window are the harness's own continuation, confirmed by tracing a
  wrapped `requestAnimationFrame` with captured stacks, not page behaviour.
- The feed only inserts entries it has not painted, prepends, and is capped at
  40 nodes; it never rebuilds the whole list. Text and `hidden` writes are
  guarded so a 200ms tick does not re-layout unchanged values.

## 9. Verification

All numbers below were measured this phase with the real backend, a real
PostgreSQL database and a real Chromium.

**Browser E2E — `./scripts/e2e.sh` (42 + 70, both green)**
- `browserE2E.cjs`: **42 passed, 0 failed**
- `phase12FrontendE2E.cjs`: **70 passed, 0 failed** — the Phase 12 Build UI
  contract survived the DOM reorder (§5–§6 exercise `#build-button`, chips,
  `#build-config-status`, progress, feed, result and stop/retry).

**Backend — `npm test`**
- Fresh database (`buildmind_fresh3`, migrated): **137 passed, 0 failed**
  (api 23, auth 13, authorization 7, buildLifecycle 16, concurrency 7,
  providers 16, roblox 11, secretLeak 5, security 22, studio 17).
- A single `api.test.ts` failure appeared once while my local QA stack held
  port 3100, which the SSE streaming test needs. Re-run on a clean database with
  the port free: 137/0. The base commit was also verified at 137/0 for
  comparison.

**Ten viewports — 320×800, 360×800, 375×812, 390×844, 430×932, 768×1024,
1024×768, 1280×800, 1440×900, 1600×900**
- Horizontal overflow: **0** at all ten (`scrollWidth - clientWidth`, not masked
  by `overflow-x: hidden`).
- Action bar opacity `1`, primary button visible, provider enabled,
  `#build-config-status` text `Ready`, readiness `ready` at all ten.
- Console errors: **[]** at all ten.
- The only elements reported as "clipped" are `sr-only` (by design) and the
  intentional `build-world` scale band.

**Obstruction sweep — every scroll offset, six viewports**
A dedicated test scrolls the page in 40px steps and hit-tests every control in
the composer against the action bar's box:
`1280×800: [], 1440×900: [], 1024×768: [], 768×1024: [], 375×812: [], 320×800: []`
→ **zero obstructions**. The same sweep against the sticky variant found
`api-key`/`api-key-toggle` at 1280×800 and `provider`/`model`/`api-key`/
`api-key-toggle` at 1024×768, which is why the bar is in flow.

**Lifecycle**
- Real transition sequence observed:
  `ready p0 → preparing p2 → building p2 → stage0 p12 → stage1 p28 → stage2 p58
  → testing stage3 p74 → validating stage5 p94 → complete stage6 p100`.
- Stop: `{"status":"stopped","labels":["Stopping…","Stopping…","Stopping…",
  "Build again"],"streams":0,"resultHidden":true}`.
- Retry: distinct `runId`, `100%`, 7 done steps, result
  `Multiplayer Floating Survival`, validation `Passed`, feed 12, errors `[]`.
- Feed authoring after the fix:
  `["Validation passed","Checking the generated result","Validating the result",
  "All checks passed","Testing the result","Produced 2 artifact(s)",…]`.

**Failure paths** — empty prompt (`#prompt-error` + `aria-invalid="true"`), no
key (`Add a provider key to run a build.`), backend outage (gate
`The service is unavailable`, workspace hidden, providers `unavailable`), empty
catalogue (`No providers available`), invalid deep link (calm state, projects
unchanged, no raw error surfaced), session expiry.

**Deep links** — bare, `?project=<valid-id>` (context + restored prompt),
`?project=<invalid-id>` (context hidden, active cleared, no project created, no
body-level error).

**Reduced motion** — `{running: 0, total: 0, reveals: true}`; full build still
completes.

**Text integrity** — per-frame sampler over a full run: **0** frames with
partially clipped timeline text.

## 10. Git

- Branch: `arena/19f125fa-buildmind`
- Base commit: `a0c3fad` ("Phase 14 report")
- Report: `PHASE15_REPORT.md`
- Pull request: **#2**
- Working tree: clean after the Phase 15 commit.
- Changed files: `build.html`, `css/components.css`, `css/main.css`,
  `css/responsive.css`, `js/build.js`, `js/services/ai/remoteAIService.js`,
  `.gitignore` (ignores local QA tooling under `.tools/`).

## 11. Known Limitations

**Verified**
- Everything in §9 was executed against the real backend, real database and real
  Chromium in this environment. No number above is estimated.

**Blocked by environment**
- Roblox and Studio cannot be genuinely connected here: there is no Roblox
  client, no Studio install and no OAuth application. The page reports
  `External integration required`, which is the honest state, not a placeholder
  for a working flow.
- The end-to-end suite needs PostgreSQL and Chromium provided by the environment;
  `scripts/e2e.sh` requires `DATABASE_URL`, `CHROMIUM_PATH` and `PUPPETEER_CORE`.
- Backend tests must run against a freshly migrated database. Re-running them on
  a database that earlier QA runs have touched produces mass failures that look
  like a regression but are row pollution.

**Requires external credentials**
- A real OpenAI (or other catalogue) key is required for a genuine model call.
  The E2E suite uses the repository's fake provider stand-in so that the adapter,
  orchestrator and validation gates are still exercised for real.
- Real Roblox Open Cloud credentials would be needed to move Connections from
  "External integration required" to "Connected".

**Not externally certifiable here**
- Screen-reader behaviour was verified structurally (roles, labels, live regions,
  `aria-current`, `aria-invalid`) and by keyboard traversal, not with a
  screen-reader application.
- Contrast is maintained through the existing token system; no automated
  contrast audit tool was available in this environment.
- Cross-browser behaviour was verified in Chromium only. Firefox and Safari were
  not available.
