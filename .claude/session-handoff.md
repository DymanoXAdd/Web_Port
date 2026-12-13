# Session Handoff — 2026-12-13 — "Games quit" leaderboard tab

## State when this session ended
- **Shipped, live:** T-039 "Games quit" tab on the `/minecraft` leaderboard (PR #51, merged to `main` at `d4f7d9b`, then `docs: T-039 shipped`). Production serves real counts for all 12 players (1–165), checked via the git-main Vercel URL. Luis has not yet looked at luisaruiz.xyz/minecraft on his phone.
- `main` clean, no open PRs, nothing in "Now".
- **Open, waiting on others:** T-038 Spectrum block (Luis's recategorization request, filed 2026-11-23, no answer yet); T-028 step 5 TypeScript 7 (ts-jest 29.4.15 still peers `typescript <7`, checked 2026-12-13).
- **Suggested next:** review the `npm audit` warnings (40, none critical, not a task yet). Report first; dependency upgrades need Luis's yes.

## Things to know next time
- Games quit = vanilla `minecraft:custom` → `minecraft:leave_game`. It counts every disconnect, normal log-outs included, not only rage quits.
- New leaderboard stats touch 7 files: `scripts/orbis-stats.py` + `test_orbis_stats.py`, `lib/minecraft.ts`, `lib/sanity-queries.ts` (use `coalesce(field, 0)` so old docs don't break), `sanity/schemaTypes/minecraftStats.ts`, `components/Leaderboard.tsx` + its test. Then scp the script to the box.
- Orbis box: the new script is live, old copy at `~/orbis-stats/orbis-stats.py.bak-2026-12-13`. Cron runs it every **5** min (crontab checked), not 15.
- The site caches Sanity data 60 s (`lib/sanity.ts`), so a fresh push shows up a minute or two later.
- Integration tests need a running server: `npm run build`, then `next start -p 3100` with a dummy `RESEND_API_KEY`, and `TEST_BASE_URL=http://localhost:3100`. After `TaskStop`, kill the leftover node process on port 3100 by PID.
- Before starting a task, `git switch main` and pull first. This session began on the stale, already-merged `task/T-038-spectrum-notes` branch.
- Left uncommitted on purpose: `graphify-out/` (graph rebuild state) and the deleted `.claude/settings.json`.

---

# Session Handoff — 2026-11-17 — Orbis leaderboard, compliance, whitelist requests

## State when this session ended
- **Shipped today, all live:** T-035 leaderboard with crown + pixel fire (PR #42), T-036 compliance fixes: `/privacy`, footer, Mojang notice, skip link, alt text, font licenses, Sentry `dataCollection` off, axe scan in E2E (PR #43, D-008), T-037 Orbis whitelist + "request to join" form (PR #45, D-009). Luis confirmed each on the preview.
- `main` clean, no open PRs, nothing in "Now". Only open task: T-028 step 5 (TS 7, blocked on ts-jest). `npm audit` 40 non-critical, not a task yet.
- **Orbis server** (Luis's Manjaro box, user `luisdev`, SSH key via Windows ssh-agent; ask Luis for its address): whitelist on (8 players; tunestay and Kivl left off on purpose), RCON on 25575 (password `~/.config/orbis-stats/rcon`; must not be port-forwarded). `~/orbis-stats/orbis-stats.py` runs from crontab every 5 min: pushes stats, whitelists approved requests, honours `~/.config/orbis-stats/hidden.txt` opt-outs. Log `~/orbis-stats/log.txt`. Backups `server.properties.bak-2026-11-17`, `whitelist.json.bak-2026-11-17`.
- A change to `scripts/orbis-stats.py` in the repo must be copied to the box with scp; nothing syncs it.

## Things to know next time
- Approving a join request: Studio → Whitelist requests → Status Approved → Publish. Delete = deny. Requests use ids `whitelist-requests.<uuid>`, hidden from the public API (checked).
- Vercel secrets need **both Production and Preview** ticked; `SANITY_WRITE_TOKEN` was Production-only at first and the preview failed with "SANITY_WRITE_TOKEN is not set". Check with `npx vercel env ls`.
- Restarting Orbis: ask RCON `list` who is online first (log scraping missed a player once). Find the PID with `ps -eo pid,args | grep "[s]erver.jar nogui"`, not `pgrep -f` (it matched the SSH command). Start: `cd ~/"Desktop/Minecraft Server" && nohup ./start.sh > output.log 2>&1 &`.
- Keep `/privacy` true: any new service or data the site collects needs a line there and a "Last updated" change.
- Sentry 11 has no `sendDefaultPii`; privacy is `dataCollection` in both inits, guarded by `__tests__/unit/sentry-privacy.test.ts`.
- SSH from Claude: `/c/Windows/System32/OpenSSH/ssh.exe -o BatchMode=yes` in the Bash tool (PowerShell 5.1 mangles quotes; Git Bash's ssh can't see the agent).
- Pixel fire art is generated: two-frame SVGs in `public/leaderboard-fire.svg` and `leaderboard-embers.svg`, animated in `app/globals.css`.
- `next dev` drops an untracked `AGENTS.md` and edits `next-env.d.ts`; remove/revert before committing.

---

# Session Handoff — 2026-11-15/16 — major upgrades, Sentry source maps, /minecraft page

## State when this session ended
- **Live on `luisaruiz.xyz`:** Next 16 + React 19 + Sanity 6 + Tailwind 4 (T-028 steps 1–4), Sentry readable traces (T-031), `/minecraft` page for Luis's Java server "Orbis": status, players online / max, player table with skin heads (T-033, T-034).
- **`main` is clean and green** (last merge `5fb7e07`, PR #40). No open PRs, nothing in "Now".
- **Next when Luis wants it:** Minecraft player stats + leaderboard. Needs data from the server itself (plugin or stats files); ask Luis what the server runs (vanilla/Paper/Fabric) and plan before building.
- **Blocked:** T-028 step 5 (TypeScript 7) until ts-jest supports it.
- **Not looked at:** `npm audit` shows 40 vulnerabilities, none critical.

## Things to know next time
- `/minecraft`: status from mcstatus.io (server-side, cached 30 s) for `MC_SERVER_ADDRESS` (Vercel Production + Preview; value is trimmed because the first one ended in `\r\n`). Skins: Mojang sessionserver → textures.minecraft.net via `next/image`, face cropped in CSS (`components/PlayerHead.tsx`). mc-heads.net blocks Vercel; minotar returns only the default head.
- Sentry: org `luis-ruiz`; token, org and project in Vercel Production only (D-007). Bypass secret kept so Claude can `vercel curl` deploys.
- `vercel ls` prints to stderr: check once with `2>&1`, no polling loops. Stop leftover `next start` processes on port 3100 (TaskStop can leave the node process running).
- Luis moved `sentrykey.txt` out of the repo; never commit secrets.

---

# Session Handoff — 2026-11-12/13 — audit fixes, redesign, monitoring

## State when this session ended
- **Live on `luisaruiz.xyz`:** concept A "Query" redesign in green, contact form working (Luis confirmed a send from his phone), Sentry error monitoring + uptime check.
- **`main` is clean and green.** No open PRs. CI (type-check, lint, unit 54, components 47, integration 27, Playwright E2E 8, build) + gitleaks run on every PR.
- **Only task needing a decision:** T-028 major upgrades. The 5-step plan is in `docs/TASKS.md`; wait for Luis's yes, start with step 1 (Next 15 + React 19).
- **Small cleanups:** T-031 (unused `@heroicons/react`, Vercel bypass secret, optional Sentry auth token).

## What shipped (all PRs squash-merged, no co-author/footer lines)
- T-015 visitor confirmation email removed · T-016 missing Sanity image can't crash the page · T-017 blocked font links removed · T-018 shared API guards in `lib/api-guards.ts` · T-019 dead code + 2 unused packages · T-020 one source for Luis's email · T-021 error screen hides raw errors · T-022 experience dates · T-023 project card a11y · T-024 one metadata block · T-025 security headers · T-003 CI · T-005 Dependabot + gitleaks · T-006 next/image · T-010 privacy line · T-011 redesign (D-005) · T-012 Playwright E2E · T-029 local fonts · T-004 Sentry (D-006) · T-030 uptime (Luis).
- Infra fixes outside the code: Vercel Bot Protection Challenge → Log (D-003, this was the "Unexpected token '<'" form bug); DNS moved from Cloudflare to Vercel nameservers, Cloudflare zone deleted (D-004).

## Things to know next time
- **Testing the live site from Luis's PC:** Spectrum blocks `luisaruiz.xyz` there. Use `npx vercel curl "https://luis-portfolio-git-main-dymanoxadds-projects.vercel.app/..."` from PowerShell (Git Bash mangles `/api/...` paths). Luis checks the real domain on his phone.
- **Vercel CLI is linked** (`.vercel/`, gitignored). Free plan keeps runtime logs ~1 hour; Sentry is the long-term record.
- **Commit/PR text:** write messages to files (Write tool) and pass with `-F` / `--body-file`. PowerShell 5.1 breaks embedded double quotes and `Set-Content` adds a BOM. Merge Dependabot PRs with an explicit `--subject`/`--body-file` so no bot trailers land.
- **Luis's approval rule for this project:** ask only when a task changes more than 4 files, adds a feature, or changes the UI; dependencies and outward actions still get an explicit yes.
- **Hero copy** lives in Sanity Page Info (`heroKicker`, `headline`, `heroIntro`, `status`); empty fields fall back to the approved mockup wording.
- `.claude/settings.json` is deleted locally on purpose (Luis was fixing permission prompts); keep it out of commits.

---

# Session Handoff — 2026-07-21 — 🚀 SHIPPED

## What happened this session (2026-07-21)
**The site is LIVE.** Luis completed the user-side deploy work: new build is deployed on Vercel (replacing the old build), live and public on **`luisaruiz.xyz`**, and the **Resend contact form works end-to-end**. This clears the long-standing lone blocker carried since 2026-06-27. **The project's prime directive — "live and public on a real domain with a working contact form" — is now MET.**

### Done this session
- ✅ **Resend sender domain `luisaruiz.xyz` verified** — contact emails send (was the only blocker for 3+ weeks).
- ✅ **Vercel deploy** — new build (`02 Build/`) is the live Production deployment; `RESEND_API_KEY` + env vars set for Production.
- ✅ **Live end-to-end contact form test passes** (Luis confirmed "the resend system works").
- ✅ **`(C) DEPLOY CHECKLIST.md` → `status: done`**, all 🔴 blocking items checked.
- 📄 Wrote **`(C) SOP - Replace Old Vercel Build with New Build.md`** (project root, draft) — reusable runbook for swapping a new build onto an existing Vercel project without touching DNS/domain. Env var list + Root Directory trap + rollback documented. Offered to promote to `07 Skills/` once proven.
- ⚙️ **Tightened the Builder + Orchestrator agents** re: the recurring non-`(C)` test-file edits (Luis said "yes, tighten it"). `builder.md` now has a HARD-STOP rule: never edit a non-`(C)` file (incl. test files) — skip it and report it as a **blocking approval need**. `orchestrator.md` now surfaces those to Luis instead of silently approving. This closes the process issue that recurred across 2026-06-29 / 07-15.

### State of tracking files
- ✅ Project `CLAUDE.md` "Current Status" → updated to SHIPPED (2026-07-21).
- ✅ This handoff → new SHIPPED entry (you're reading it).
- ⚪ **Vault-level `CLAUDE.md`** (top-level Second Brain) still frames portfolio-website as "Just created" + Weekly Update is stale — Luis chose NOT to update it this session (it's likely outside this scoped vault anyway). Leave for a vault-level session.

## Next Step / state of `(C) TASK.md`
- **`status: idle`** — no open tasks; everything `[x]`. The site is shipped. Future work = add tasks + set `status: ready`, then spawn the orchestrator.
- **No blockers remain.** This is a clean, shipped state. Next work is purely optional polish/features whenever Luis wants them.
- ⚪ Optional/non-blocking leftovers (from prior handoffs, not urgent): pre-existing `<img>`/`no-img-element` lint warning in `Projects.tsx`; confirm custom domain DNS points at Vercel (implicitly true now that it's live).

---

# Session Handoff — 2026-07-15

## What happened this session (2026-07-15)
**One orchestrator run, 2 tasks COMPLETED (2 cycles each), 0 stalled.** `(C) TASK.md` back to `status: idle`, both `[x]`. These were the two open `[ ]` tasks Luis had added since the 2026-06-29 handoff.
1. **Update color background → white** (2 cycles) — the "Reach me: luisaruiz2734@gmail.com" element. ⚠️ Task note said `ContactMe.tsx`, but the real element is the **copy-email button in the Hero section**, not Contact. Builder correctly targeted the actual element: `bg-transparent` → `bg-white` on the copy-email button (`components/sections/Hero.tsx:220`). Border/hover-swap-to-black/clipboard handler all untouched. New covering test in `HeroHeader.test.tsx`.
2. **Skills language text → black** (2 cycles) — the skill title `<p>` under each round icon: `text-gray-200` → `text-black` (`components/Skill.tsx:87`). Size/weight/centering unchanged; percentage accent (`text-[#F7AB0A]`) untouched. New covering test in `Skills.test.tsx`.

**Gate:** type-check clean · lint clean (only pre-existing `<img>`/`no-img-element` warnings) · unit 35/35 · components 47/47 (incl. 2 new tests) · integration 24/24 · build green (6/6 pages). **Baseline unchanged — B1 only** (Resend env in test, non-blocking). Log: `11 Run Logs/Completed/(C) Completed - 2026-07-15.md`.

### ⚠️ Process note (repeat of prior sessions)
Orchestrator edited two **non-`(C)` test files** (`HeroHeader.test.tsx`, `Skills.test.tsx`) to add coverage — these were Claude-created in earlier runs so it's consistent with precedent, but flagged to Luis per the "ask before editing non-`(C)` files" rule. Still no decision from Luis on tightening the Builder to surface un-prefixed edits first (open since 2026-06-29).

### ⚪ Visual pass NOT yet done for these two changes
Automated gates prove the classes render, not how they look. Quick `npm run dev` eyeball still worth doing: the Hero copy-email button now has a solid white pill background (readable against the video), and skill titles under the icons are black. Offered to Luis; not yet run.

## Deploy status — UNCHANGED from 2026-06-29: code side DONE, 1 blocker left (USER-ONLY)
- 🔴 **Resend — verify `luisaruiz.xyz` sender domain** is STILL the lone blocker between here and live. Sender hardcoded `noreply@luisaruiz.xyz` in `02 Build/lib/email.ts`; until the domain shows **Verified** in Resend, contact emails silently fail. DNS steps in `(C) DEPLOY CHECKLIST.md`. Also confirm `RESEND_API_KEY` in Vercel (Production) + redeploy, then live end-to-end form test.
- ✅ Everything else (Sanity contactInfo, openGraph url, visual pass on prior work, code gate) done.

## Next Step / state of `(C) TASK.md`
- **`status: idle`** — **no open tasks.** All tasks `[x]`. Add tasks + set `status: ready` to run again. Do NOT spawn the orchestrator until Luis says go AND status is `ready`.
- **The ONLY thing between here and shipped = Resend domain verify** (user action).

---

# Session Handoff — 2026-06-29

## What happened this session (2026-06-29)
**One orchestrator run, 2 tasks COMPLETED (1 cycle each), 0 stalled.** `(C) TASK.md` back to `status: idle`, both `[x]`.
1. **Projects → 3D Tilt + Peek Stack hover gallery** (1 cycle) — replaced the `overflow-x-scroll` scrollbar with a fanned card stack; hover/focus lifts + tilts a card toward the cursor (framer-motion `useMotionValue`/`useTransform`/`useSpring`), neighbors slide aside, reveals title/summary/tech/"View Project". Real touch/keyboard fallback (`role="button"`, `tabIndex`, focus-triggered, Enter/Space). (`Projects.tsx`, new `Projects.test.tsx` — 10 tests)
2. **Skills → Staggered Cascade + Count-Up** (1 cycle) — cards stagger in, number counts 0→`progress%`, meter bar fills. **Replays every entry** (`useInView`/`viewport` now `{ once: false }`, was `once: true`). `prefers-reduced-motion` respected (instant final state). (`Skills.tsx`, `Skill.tsx`, new `Skills.test.tsx` — 7 tests)

**Gate:** type-check clean · lint exit 0 (only pre-existing `<img>` warnings) · test:all = unit 35/35, components 44/44, integration 24/24 · build green (6/6 pages). **Baseline unchanged — B1 only** (Resend env, non-blocking). Log: `11 Run Logs/Completed/(C) Completed - 2026-06-29 - Projects Tilt-Peek + Skills Cascade.md`.

### Pre-loop work this session (no loop run)
- 🎨 Built 3 Skills-animation concept mockups → `(C) Skills Animation Concepts/` (plain HTML, lettered circles): 1 radial-progress-rings, 2 infinite-marquee, 3 cascade-countup. **Luis chose Concept 3.** Then wrote it up as the real task and ran it (above).

### ✅ Visual smoke pass — DONE (Luis confirmed 2026-06-29, "looks good")
Covered the new Projects + Skills work AND the carried-over carousel/hero/nav/spacing from 2026-06-27. **This clears the long-pending eyeball pass — no longer outstanding.**

### ⚠️ Process note
During the loop the Builder edited a **non-`(C)` file** (`02 Build/__tests__/components/SectionLayout.test.tsx`) without asking — added framer-motion mock stubs only (no assertions changed), needed to keep the suite green. Flagged to Luis. Consider tightening the Builder agent to surface un-prefixed edits before making them (Luis hasn't decided yet).

### 📋 Deploy checklist created → `(C) DEPLOY CHECKLIST.md` (project root)
Single source of truth for "code green → actually live." Tracks the blocking items, what's done, and optional cleanup. Update its `status:` to `done` once the live contact form delivers.

## Deploy status — code side DONE, 1 blocker left (USER-ONLY)
- ✅ **Sanity `contactInfo` filled** — done 2026-06-29 (Luis).
- 🔴 **Resend — verify `luisaruiz.xyz` sender domain** — STILL OPEN, the lone blocker. Sender is hardcoded `noreply@luisaruiz.xyz` in `02 Build/lib/email.ts`; until the domain shows **Verified** in Resend, every contact email silently fails. DNS steps + gotchas are in `(C) DEPLOY CHECKLIST.md`. Also confirm `RESEND_API_KEY` is set in Vercel (Production) + redeploy if added late, then do a live end-to-end form test.

## Next Step / state of `(C) TASK.md`
- **`status: idle`** — **no open tasks.** Both queued tasks are done. Add tasks + set `status: ready` to run again. Do NOT spawn the orchestrator until Luis says go AND status is `ready`.
- **The ONLY thing between here and shipped = Resend domain verify** (user action, see checklist). Everything code-side is green and eyeballed.

---

# Session Handoff — 2026-06-27

## What happened this session (2026-06-27)
**One orchestrator run, 4 tasks COMPLETED, 0 stalled.** `(C) TASK.md` status back to `idle`.
1. **Update Carousel** (1 cycle) — removed mouse-side auto-advance; button/dot-click only; faded neighbor peeks; title no longer clips cards. (`WorkExperience.tsx`, `WorkExperience.test.tsx`)
2. **Update NAV_LINKS** (1 cycle) — nav links → spaced `rounded-full` bubble buttons, hrefs intact. (`Header.tsx`)
3. **Page spacing/centering** (2 cycles) — every section fits viewport, centered max-width containers, titles clear fixed header; Sanity wiring untouched. New `SectionLayout.test.tsx`. (`globals.css`, `About/WorkExperience/Skills/Projects/ContactMe.tsx`)
4. **Fix Hero text hover blur/swap** (1 cycle) — heading readable on load; hover swap is state-driven, resets cleanly on mouse-leave (no stuck blur). (`Hero.tsx`, `globals.css`, `HeroHeader.test.tsx`)

**Gate:** type-check clean · lint clean (only pre-existing `Projects.tsx <img>` warning) · unit 35/35 · components green · integration 24/24 · build green. Baseline unchanged — **B1 only** (Resend env, non-blocking). Log: `11 Run Logs/Completed/(C) Completed - 2026-06-27.md`.

### Also done this session (no loop run)
- 🗑️ **Deleted stale `02 Build/02 Build/`** path artifact (2 orphaned test-runner files, nothing referenced it). Outstanding item #4 → resolved.
- ✅ **Confirmed openGraph `url`** = `https://luisaruiz.xyz/` in `app/layout.tsx` (no stale `luisruiz.dev`). Outstanding item #3 → resolved.
- 🎨 **Built 6 Hover Gallery concept mockups** for replacing the Projects scrollbar → `(C) Hover Gallery Concepts/` (plain HTML, numbered squares, no images): 1 expanding-panels, 2 spotlight/coverflow, 3 tilt+peek-stack, 4 vertical-expanding-panels, 5 bento-grid-spotlight, 6 dock-magnify-filmstrip. See `(C) README.md` there.
- ✅ **Luis chose Concept 3 (3D Tilt + Peek Stack).** Added as a new OPEN task in `(C) TASK.md` ("Replace Projects scrollbar with a 3D Tilt + Peek Stack hover gallery"). Acceptance requires a touch/keyboard fallback + new component test.

## Next Step / state of `(C) TASK.md`
- **`status: idle`** — Luis is still adding more tasks before a run. **Do NOT spawn the orchestrator** until he says go AND `status: ready`.
- **1 open task queued:** the Concept-3 Projects hover gallery (above). More coming from Luis.
- When the batch is ready: flip `status: ready`, spawn the `orchestrator` agent pointed at the open `[ ]` tasks, then do ONE visual smoke pass after.

## ⚠️ Visual smoke pass STILL DUE (carousel + hero + nav + spacing all changed; Projects about to change too)
Run `npm run dev` and eyeball: carousel moves only on buttons + shows faded side cards; nav is spaced bubble buttons; hero heading readable + hover blur/swap behaves; everything centered/fits. (Worth holding until the Concept-3 Projects work lands so it's one pass, not two.)

---

# Session Handoff — 2026-06-26 (PM)

## Current Goal
Ship the portfolio site live on a real domain (Vercel + Sanity). The agent loop (Orchestrator → Builder → Checker) is built and proven. Feature/fix work flows through `(C) TASK.md`.

## The Method (how this project runs now)
- **`(C) TASK.md`** (project root) = main input. Write tasks, set `status: ready`, then run by **spawning the `orchestrator` agent pointed at the open tasks** (it spawns `builder` + `checker` itself — nested spawning WORKS here). Orchestrator marks tasks `[x]` and resets `status` to `idle` when done.
- **Orchestrator → Builder → Checker** loop, native subagents in `.claude/agents/`. Max 5 build→check cycles/task; PASS → verification pass → Completed log; 5th FAIL → Stalled log.
- **Checker is baseline-aware**: reads `02 Build/(C) checker-baseline.md`, blocks only on NEW failures, never baselines type-check/lint/build.
- Logs: `11 Run Logs/Completed/` and `11 Run Logs/Stalled (5-Cycle Stops)/`.
- Kept folders: `02 Build` (THE site), `07 Skills`, `10 Original Files` (reference only).

## What happened this session (2026-06-26)
**Two orchestrator runs, all 5 tasks COMPLETED, 0 stalled.** `(C) TASK.md` status is `idle` (no open tasks).

### Run 1 (3 tasks)
1. **Hero background video** (2 cycles) — `VIDEO_SRC` = Pixabay .mp4. Checker caught that site CSP would silently block it → added `media-src 'self' https://cdn.pixabay.com` to `siteCsp`. (`Hero.tsx`, `next.config.js`, `HeroHeader.test.tsx`)
2. **Light/dark toggle in navbar** (2 cycles) — `ThemeToggle` next to "Get in touch" (desktop + mobile); `useTheme()` now returns safe no-op default. (`Header.tsx`, `context/ThemeContext.tsx`, `HeroHeader.test.tsx`, `jest.setup.ts`)
3. **Remove Project Globe** (1 cycle) — deleted `app/projects-globe/`, `ProjectGlobe.tsx`, its test; removed button + unused `next/link` in `Projects.tsx`. Grep clean.

### Run 2 (2 tasks)
4. **Fix "Hey There, I'm Luis" blur** (1 cycle) — root cause: hardcoded inline `blur(4px)` with NO deblur keyframe → text permanently blurred. Added `@keyframes hero-deblur` + `.hero-intro` class with `both` fill-mode. (`globals.css`, `Hero.tsx`, `HeroHeader.test.tsx`)
5. **Experience → carousel** (1 cycle) — real file is `WorkExperience.tsx` (no `Experience*.tsx`). Replaced `overflow-x-auto` scrollbar with carousel: mouse-side auto-advance + left/right arrows + dot indicators. Sanity wiring intact; degrades at 0–1 items. (`WorkExperience.tsx`, new `WorkExperience.test.tsx`)

**Gate (all runs):** type-check clean · lint clean (only pre-existing `Projects.tsx` `<img>` warning) · unit 35/35 · components 21/21 · integration 24/24 · build green. **Baseline unchanged — B1 only** (missing `RESEND_API_KEY` in test env, non-blocking).

**Logs:** `11 Run Logs/Completed/(C) Completed - 2026-06-26.md` and `11 Run Logs/Completed/(C) Completed - 2026-06-26 - Hero Animation + Experience Carousel.md`.

## Next Step
**Visual `npm run dev` smoke pass before deploy.** Automated gates prove things mount/build, not how they look/feel. Confirm in-browser:
- Hero video actually plays/autoplays (remote Pixabay file)
- "Hey There, I'm Luis" deblurs and ends readable
- Theme toggle flips light/dark, sits next to "Get in touch"
- "View Project Globe" button is gone
- **Experience carousel** — arrows/dots tested & green, but the **mouse-side auto-advance timer is NOT unit-tested** (timing/browser-dependent) — eyeball the side-hover feel here.

`(C) TASK.md` is empty of open tasks (status `idle`) — add tasks + set `status: ready` to run again.

---

## Outstanding Before Deploy (carried forward)
1. 🔴 **Sanity — fill `contactInfo`** (`pageInfo` → `contactInfo`): phone, email and address (values kept in Sanity only). (user action)
2. 🟡 **Verify `noreply@luisaruiz.xyz` sender domain in Resend** or live contact emails will fail. (user action)
3. ✅ ~~openGraph `url`~~ — confirmed `https://luisaruiz.xyz/` (2026-06-27).
4. ✅ ~~Stale nested `02 Build/02 Build/` folder~~ — deleted (2026-06-27).
5. ⚪ **Visual pass** (see Next Step) — still not eyeballed; hold for the Concept-3 Projects work, then do one pass.
6. ⚪ Pre-existing non-blocking lint warning in `components/sections/Projects.tsx` (`@next/next/no-img-element` — `<img>` vs `next/image`). Optional cleanup. (Note: the Concept-3 rebuild of `Projects.tsx` may resolve this naturally.)
