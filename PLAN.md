# Focus Owl

*"Keeps watch while you work."*

**Build plan.** Android first, Flutter, 100% on-device, no accounts.
Status: planning only, no code written yet.

### Brand

The owl runs through the whole product, not just the icon. It gives the app a
character that explains the camera without having to justify it: something is
watching, kindly, on your behalf.

The voice follows from that:

| State | What the app says |
| --- | --- |
| Focused | Eyes on you |
| Face lost, inside grace | Lost sight of you |
| Grace expired | You wandered off |
| In another app | You wandered off. Chapter 3 has 9 minutes left |
| Camera promise | A watchful owl, not a nosy one |

**The mark.** An owl face built from four shapes: two brows sweeping out wide
from a centre peak, two ring eyes, and a beak below. The rings are deliberately
the same shape as the session dial, so the logo and the main screen speak the
same visual language. Four shapes is what makes it survive at 36px in a
notification tray.

Wordmark is **FOCUS OWL** set heavy with wide tracking, sitting under the mark.
The prototype uses a system font as a stand-in; a designer should draw the final
letterforms before launch.

### The discoverability problem, and what to do about it

Worth stating plainly because it shapes the launch plan. `Focus + noun` is the
most crowded naming pattern on Play: Focus Timer, Focus Keeper, Focus To-Do,
Focusmeter, Focus Tree, Focus Plant, Focus Bear, with Forest above them all at
over six million downloads and Study Bunny alongside. Search ranking for
"focus" is effectively unwinnable in year one.

So do not fight for that keyword. Three things that will actually move the
needle:

1. **Lead the listing with the camera, not with focus.** Nobody else on that
   shelf can say *"it knows whether you're actually at your desk."* Short
   description should say it in the first eight words.
2. **Let the icon do the differentiating.** Every competitor is a tree, a plant
   or a bear in soft green. A gold owl face on near-black will not be mistaken
   for any of them in a search results list.
3. **Long-tail keywords in the full description**: "camera focus timer",
   "presence detection study timer", "tells you which app distracted you".
   These are winnable and they describe features only you have.

**Before Phase 0:** confirm `focusowl` is clear on Play, as a domain and as a
social handle. Check the Play Store for an existing "Focus Owl" specifically. The
package id `com.<yourdomain>.focusowl` is permanent once published.

---

## 1. What we're building

Prop your phone up facing you. Set a daily focus goal. Start a session. The front
camera runs a face detector on-device; while you're present and facing the
screen, the focus clock runs. Look away and it pauses after a grace period.
Switch to another app and it stops, tells you which app you're in, and nudges
you back. Stop the session and you get: total focus time, focus %, how many
times you drifted, your longest unbroken stretch, and a breakdown of exactly
where your attention leaked. Plus history, streaks, and a weekly chart.

No account. No server. No internet permission in the release build. No photo or
video is ever created — frames live in RAM for a few milliseconds and are
discarded.

### The three attention signals

The app measures distraction three different ways, because they fail
differently:

| Signal | Source | Catches |
| --- | --- | --- |
| **Face attention** | Front camera + ML Kit | You walked away, turned around, put your head down |
| **App switching** | Android usage access | You're doom-scrolling instead of working |
| **App backgrounded** | Flutter lifecycle | Anything else that pulled you off — a call, the launcher |

The third is free and always available. The second is optional and needs a
permission Android won't let us request in a dialog. Together they cover the
real failure modes; the camera alone doesn't.

---

## 2. The constraint that shapes everything

Android blocks camera access from the background. Since Android 9 an app can't
touch the camera without a visible activity. Android 14 requires a `camera`
foreground-service type plus the `FOREGROUND_SERVICE_CAMERA` permission — and
even then the service must be *started while your app is visible*. On top of
that, Play requires a Console declaration with a written justification and a
demo video for any foreground service type.

Two possible designs follow from that:

**A — Session runs with the app open, screen on. ← chosen for v1**
No foreground service, no FGS declaration, no demo video, minimal review
surface. Screen stays awake via a wakelock; we ship a dimmed focus screen to
limit burn. This matches how the app is actually used — the phone is propped up
as a monitor, not sitting in your pocket.

**B — Session survives minimizing the app.**
Adds `FOREGROUND_SERVICE_CAMERA`, a persistent notification, the Play Console
FGS declaration + demo video, more battery drain, more rejection risk. Deferred
to v2, and only if users actually ask for it.

---

## 3. What you need — checklist

### Accounts & money

| Item | Cost | Notes |
| --- | --- | --- |
| Google Play developer account | $25 one-time | Register as **Personal** or **Organization** — see the testing gate below |
| Identity verification | free | Organization accounts need a D-U-N-S number; takes days to weeks |
| Privacy policy hosting | free | GitHub Pages or Netlify. Must be a public, stable, non-editable URL |
| Domain (optional) | ~$12/yr | Nicer than a `github.io` URL, not required |
| ML Kit face detection | free | On-device, no quota, no API key |
| **v1 total** | **~$25** | |

> **The testing gate.** Personal developer accounts created after 13 Nov 2023
> must run a closed test with **12 testers opted in for 14 continuous days**
> before they can even apply for production access. "Opted in" means the tester
> accepted the invite *and* installed the app under the matching Google account
> — invited-but-not-installed doesn't count. Organization accounts are exempt.
> Decide this before you register; it's 2+ weeks of calendar time.

### Hardware

- One real Android phone as the primary dev device. The emulator's virtual
  camera is not adequate for testing face detection.
- Ideally a second, low-end device (4GB RAM, older SoC) — that's where frame
  rate and battery problems actually show up.
- A phone stand or tripod. You're designing for a propped-up phone at ~50cm,
  and that changes the UI.
- USB cable, and a way to test in poor light.

### Software

- Flutter SDK (stable channel) + Dart
- Android Studio — for the Android SDK, emulator, and Logcat. JDK 17.
- VS Code with the Flutter/Dart extensions (optional, for editing)
- Git + a private GitHub repo
- Figma or similar (optional) for the ~8 screens

### Flutter packages

| Package | Role |
| --- | --- |
| `camera` | `CameraController` + `startImageStream` for raw frame access |
| `google_mlkit_face_detection` | On-device detection: bounding box, head pose angles, eye-open probability |
| `drift` + `sqlite3_flutter_libs` | Local database for sessions and segments |
| `flutter_riverpod` | State management |
| `fl_chart` | Daily / weekly focus charts |
| `wakelock_plus` | Keep the screen on during a session |
| `permission_handler` | Runtime CAMERA and POST_NOTIFICATIONS permissions with rationale |
| `flutter_local_notifications` | Distraction nudges and goal alerts, local only, **inexact scheduling** |
| `audioplayers` | The ten in-app alert tones (notification sounds ride on the channel) |
| `shared_preferences` | Settings |
| **custom platform channel (Kotlin)** | `UsageStatsManager.queryEvents()` — see note below |

The `usage_stats` package on pub.dev wraps the basic API but doesn't give clean
access to `queryEvents` with `ACTIVITY_RESUMED` / `ACTIVITY_PAUSED` filtering,
which is what you need to attribute a gap to specific apps. Budget for writing
roughly 120 lines of Kotlin behind a `MethodChannel`. This is the only
platform-specific code besides the camera pipeline.

**Deliberately excluded:** Firebase, Crashlytics, Sentry, any analytics or ad
SDK. Every one of those turns "No data collected" into a list of declarations
on the Data Safety form and adds a network dependency. If you want crash
reports later, that's a conscious trade we make in v2.

### Store assets you'll have to produce

- App icon — 512×512 PNG, 32-bit with alpha
- Feature graphic — 1024×500
- 2–8 phone screenshots, portrait, min 320px on the short side
- Short description — ≤80 characters
- Full description — ≤4000 characters
- App name, category (Productivity), contact email
- A ~30s screen recording — not required for v1 (no foreground service), but
  good for the listing

### Legal / policy documents

- **Privacy policy, hosted publicly.** Required because you request the CAMERA
  permission. On-device-only processing does *not* exempt you.
- **In-app prominent disclosure screen** — this is a screen, not a line in the
  policy. See §6.
- Content rating questionnaire answers
- Target audience declaration — set 13+ or 18+; do not target children

---

## 4. Architecture

Four layers with clean boundaries:

```
UI  (Flutter widgets, Riverpod providers)
     ↑  session state, live focus clock
Focus engine  (pure Dart, no plugins)      ← the part worth unit-testing
     ↑  AttentionSample stream
Vision pipeline  (camera → ML Kit → AttentionSample)
     ↓
Storage  (Drift / SQLite, local only)
```

The focus engine consumes a stream of `AttentionSample` and emits state
transitions and segments. Because it's pure Dart with an injected clock, you can
unit-test "a blink shouldn't break a streak" and "17 seconds away with a 15s
grace should close the segment" without ever opening a camera.

### Vision pipeline

- `CameraController` on the front camera, `ResolutionPreset.low` (~480p).
  Higher resolution buys nothing for face detection and costs battery.
- `startImageStream`, but **throttle to one analyzed frame per ~700ms** and drop
  everything else. Continuous 30fps detection is the number one way to cook the
  phone.
- Convert `CameraImage` (YUV_420_888 on Android) → `InputImage` with the correct
  rotation derived from `sensorOrientation` + device orientation. This is the
  fiddliest code in the app and it breaks differently across OEMs — it gets a
  dedicated spike in Phase 1.
- `FaceDetectorOptions(performanceMode: fast, enableClassification: true,
  enableTracking: true, enableLandmarks: false, enableContours: false,
  minFaceSize: 0.15)`. Classification is what gives you eye-open probability;
  landmarks and contours are pure cost here.
- Frames are never written to disk, never encoded, never leave the isolate.

### The focus definition

"Face visible" alone is a weak proxy — you can be facing the camera while
reading your phone. The rule:

```
attentive =
     face != null
  && face.trackingId == primaryFace      // locked to the largest face at session start
  && |headEulerAngleY| ≤ 30°             // yaw — not turned away
  && |headEulerAngleX| ≤ 25°             // pitch — not looking down at your lap
  && avg(leftEyeOpenProbability, rightEyeOpenProbability) ≥ 0.35
```

Head pose is the honest limit of what ML Kit gives you: it tells you where your
head is pointing, not where your eyes are pointing. That is good enough to catch
"walked away", "turned to talk to someone", and "head down on the phone". It
will **not** catch "staring at the screen thinking about lunch". The app should
say so plainly in onboarding rather than overclaiming.

`trackingId` locking matters: someone walking behind you shouldn't keep your
timer running after you've left.

### Off-app tracking — losing the camera is the signal, not the problem

When you switch to another app, Android immediately revokes our camera access.
That sounds like a failure mode. It's actually the cleanest possible signal:

1. Flutter's `AppLifecycleState.paused` fires the moment we lose foreground.
2. We release the camera (mandatory) and close the current focus segment.
3. We post an immediate notification naming where you went.
4. We schedule escalating nudges with **inexact** alarms.
5. On resume, we query `UsageStatsManager.queryEvents(gapStart, now)` and walk
   the `ACTIVITY_RESUMED` / `ACTIVITY_PAUSED` events to attribute every second of
   the gap to a package.

Because the whole feature only runs while you're actively using the phone, the
device is never in doze — so inexact alarms fire within seconds of their target.
No foreground service, no exact-alarm permission, no Play declaration.

**Resolving package names to app names is the one open technical risk.** Android
11+ package visibility means `getApplicationInfo()` throws for packages you can't
see. The standard workaround is a `<queries>` block matching
`MAIN` + `LAUNCHER`, which makes all launchable apps visible without
`QUERY_ALL_PACKAGES`. That is the plan — but Play reviewers have been known to
treat very broad `<queries>` as equivalent to `QUERY_ALL_PACKAGES`, which *does*
carry a declaration form and a narrow list of approved use cases. **Fallback if
that happens:** report aggregate off-app time without naming apps. The core
feature — "you lost 4m 12s to other apps" — survives intact; you just lose the
per-app breakdown. Build it so that degradation is a config flag, not a rewrite.

### Distraction alerts

Three tiers, all local notifications, all user-toggleable:

Every nudge names **the goal and what the distraction is costing it** — that's
the difference between a notification you dismiss and one that works.

| Trigger | Timing | Behaviour |
| --- | --- | --- |
| Grace period expires (face gone, app still open) | ~15s | Soft in-app chime, screen cools to blue |
| You open another app | immediate | Silent notification: *"Finish chapter 3 draft — 9m left"* |
| Still away | 60s | Vibrate: *"8m left. You've lost 1m to Instagram"* |
| Still away | 3 min | Sound: *"6m left. This goal has moved twice already"* — off by default |
| Still away | 8 min | Session auto-ends; the goal check-in fires when you return |

Notification actions go straight to the useful choices: **Back to focus**,
**Add 15m**, **Check in**.

#### Sound design

Ten distinct tones, one per event, so you can tell what happened without looking
at the screen. That is the whole point: the phone is propped up in your eyeline
and glancing at it costs you the thing the app is trying to protect.

| Event | Character | Shape |
| --- | --- | --- |
| Session starts | rises | C5 into G5, soft |
| Step ticked off | blip | short high triangle, D6 |
| You looked away | falls | A4 down to E4 |
| You opened another app | knocks | D5, D5, A4 |
| Still away after a minute | buzz | three even B4s |
| Still away after three | urgent | E5, C#5, A4 descending |
| Five minutes left | bell | single A5, long decay |
| Time's up | chord | E5, C5, G4 stacked |
| Goal finished | fanfare | C5 E5 G5 C6 arpeggio |
| All steps done early | sparkle | G5, C6, E6 |

**Implementation.** These are short synthesised tones, not recordings: sine and
triangle oscillators through a gentle lowpass, 16ms attack and an exponential
decay. In Flutter that is a handful of small `.ogg` assets rendered once from the
same envelopes, played through `audioplayers` or the notification channel's own
sound. Bundled assets total well under 100KB, which keeps the APK honest.

**Rules that keep them from being annoying:**

- Nothing plays outside a running session
- Every tier is individually switchable in Settings, and the whole set has one
  master toggle
- Notification channels are declared with the right importance so Do Not Disturb
  and per-channel volume work as users expect
- The three-minute escalation is off by default
- Settings has a preview list so people can hear each one before deciding, which
  is also the honest way to earn permission to make noise at all

Requires `POST_NOTIFICATIONS` (runtime permission on Android 13+). Explicitly
**does not** use `SCHEDULE_EXACT_ALARM` — Play restricts it to alarm-clock and
calendar apps and rejects other justifications. `flutter_local_notifications`
with `AndroidScheduleMode.inexactAllowWhileIdle` needs no special permission.
WorkManager is not an option here: its minimum periodic interval is 15 minutes.

### Goal system — tasks with a clock on them

A goal is **a named task plus a time budget**: "Finish chapter 3 draft — 90
minutes". Not an abstract daily number. Today's goals form an ordered queue; you
pick one when you start a session, and the session runs against *that goal's*
remaining time, not against a generic timer.

A goal accumulates focus across as many sessions as it takes. `spent_ms` is the
sum of focus segments attributed to it, so a 90-minute goal you've given 78
minutes shows 12 minutes left even if that came from three separate sittings.

**The rule that makes the whole thing work — and the one most likely to be
argued with:** the goal clock does *not* pause when you're distracted. Focus
time pauses. The deadline doesn't. A deadline that politely waits while you
scroll Instagram isn't a deadline, and the whole point of a time budget is that
spending it costs you something. This is called out explicitly in the UI so it
never feels like a bug.

#### Checklists, and the pace forecast they make possible

A goal can optionally carry an ordered list of steps, each with a name and a
rough time estimate. You tick them off as you work. Two things fall out of that:

**1. A completion percentage.** Counted **by step, not weighted by your
estimates.** Weighting by "~25m" guesses would let an optimistic number quietly
inflate how done you look, and those numbers are the least reliable data in the
app. Equal weight is dumber and more honest.

**2. A forecast — the genuinely useful part.** Compare how much of the checklist
is done against how much of the budget is gone:

```
pStep     = stepsDone / stepsTotal
projected = timeSpent / pStep          // linear extrapolation, nothing clever
ratio     = projected / target
```

| Ratio | Verdict | Copy |
| --- | --- | --- |
| — (0 steps done) | **No signal yet** | "Tick your first step and the app can start telling you whether this will fit." |
| ≤ 0.85 | **Ahead of the clock** | "At this pace you finish around 14m early." |
| 0.85–1.05 | **On pace** | "Projected 1h 28m against the 1h 30m you planned." |
| 1.05–1.30 | **Running tight** | "At this pace you need about 1h 48m — roughly 18m over." |
| > 1.30 | **This won't fit** | "You need about 2h 10m — 40m more than you planned. Add time or drop a step." |
| all done | **Every step ticked** | Offers to close the goal early. |

Deliberately a straight linear extrapolation. It's explainable in one sentence,
needs no model, no training data, and no network — and when it's wrong the user
can see exactly why. The two-bar visual (steps done vs time gone, stacked) makes
being behind legible at a glance: when the time bar is longer than the steps bar,
you're losing.

The forecast surfaces in three places: a compact strip on the session screen, the
full checklist screen, and the check-in at T−0.

**Ticking the last step does not close the goal.** You might still want to
polish. The app shows an "all steps done, 12 minutes to spare" screen and *asks*.
It never decides you're finished — same principle as the check-in below.

#### The check-in — the one thing the app can't infer

| When | What happens |
| --- | --- |
| **T−5 min** | Single chime + a slim in-app banner. No takeover — you're still working. Configurable, or off. |
| **T−0** | Full-screen checkpoint: *"Did you finish it?"* with the honest stats (focused time, focus rate, minutes lost to other apps). |
| **"Yes"** | Celebration screen: time banked, under/over budget, streak, goals done today, and the next goal teed up ready to start. |
| **"Not yet"** | Three ways forward, none of them framed as failure — **add time** (+15/30/45 and keep going), **move it to tomorrow** (goes to the top of tomorrow's queue), or **park it and start the next goal**. A quiet "mark it done anyway" sits underneath. |

The app never infers completion — it asks, and it says out loud that only you can
know. Anything else would be a guess dressed up as a feature.

**Overruns feed the estimates.** Every "not yet" is recorded against the goal.
After a few, the app stops letting you re-set the same number that keeps failing
and suggests a bigger one: *"Three of your last five sessions on this goal ran
over. Chapter drafts might just be a two-hour job for you."*

#### Streaks and carrying over

A streak counts **consecutive goal-days where you completed at least one goal.**
Moving a goal to tomorrow does *not* break it — the streak measures showing up,
not being perfect. A goal that's been carried more than once gets a visible
"moved twice" badge, which is quiet pressure without punishment.

Away time is likewise **logged alongside focus time, never deducted from it.** If
you lose four minutes to Instagram, the 18-minute run before it stays intact and
the four minutes appear as a separate red line — on the timeline, in the summary,
and in the weekly app report. The punitive alternative tests badly: people stop
opening the app rather than stop getting distracted.

| Setting | Default |
| --- | --- |
| Warn before time runs out | 5 min |
| Ask if I finished when time is up | on |
| Carry unfinished goals to tomorrow | on |
| Suggest better estimates | on |
| Auto-end session after away | 8 min |

### State machine — hysteresis is the whole trick

| From | Event | To | Effect |
| --- | --- | --- | --- |
| IDLE | user starts session | ARMING | show framing guide, wait for a face |
| ARMING | 3 consecutive attentive samples (~2.1s) | FOCUSED | open a segment, lock `primaryFace` |
| FOCUSED | eyes closed only, <1.5s | FOCUSED | ignored — that's a blink |
| FOCUSED | not attentive | DRIFTING | pause the clock, keep the segment open |
| DRIFTING | attentive again within grace (default 15s) | FOCUSED | segment continues, streak intact |
| DRIFTING | grace expires | PAUSED | close segment, log a distraction event |
| PAUSED | attentive again | FOCUSED | open a new segment |
| PAUSED | 3 min elapsed | ENDED | auto-end, save session |
| FOCUSED / DRIFTING / PAUSED | app loses foreground | OFF_APP | release camera, close segment, fire nudge, start usage window |
| OFF_APP | app regains foreground | ARMING | query usage events for the gap, write `app_usage_events`, show the "back on track" sheet |
| OFF_APP | 8 min elapsed | ENDED | auto-end, save session |
| any | goal remaining hits 5 min | *(unchanged)* | chime + slim in-app banner, no state change |
| any | goal remaining hits 0 | CHECKPOINT | close segment, stop the camera, ask "did you finish it?" |
| CHECKPOINT | "yes" | ENDED | mark goal `done`, celebration, tee up next goal |
| CHECKPOINT | "add time" | ARMING | bump `target_ms`, log a `time_added` event, resume |
| CHECKPOINT | "move to tomorrow" | ENDED | goal → `moved`, `carried_count++`, next goal offered |
| any | user taps stop | CHECKPOINT | close open segment, ask the same question early |

Note the goal clock is a **wall-clock deadline, not a focus counter** — it keeps
running through DRIFTING, PAUSED and OFF_APP. Only `focus_segments` pause.

Grace period is user-configurable, 5–60s. The default matters: too short and
every glance at your notes ends a streak; too long and the number is a lie.

### Data model (SQLite via Drift)

```
goals(id, title, notes, target_ms, planned_for_day, order_index,
      status, carried_count, created_at, completed_at)
      -- status: pending | active | done | moved | parked
goal_steps(id, goal_id, title, est_ms, order_index, done_at)
goal_events(id, goal_id, step_id, at, kind, delta_ms)
      -- kind: created | started | time_added | step_ticked | step_unticked
      --     | checked_in_done | checked_in_not_done | moved | parked
sessions(id, goal_id, started_at, ended_at, end_reason)
focus_segments(id, session_id, started_at, ended_at)      -- source of truth
distraction_events(id, session_id, at, duration_ms, kind) -- face_lost | left_app
app_usage_events(id, session_id, package, app_label, started_at, ended_at, ms)
daily_rollups(day, total_focus_ms, off_app_ms, session_count,
              goals_planned, goals_done, longest_streak_ms)
settings(key, value)
```

`goals.target_ms` is the *current* budget — every `time_added` event bumps it and
leaves a trail in `goal_events`, which is what powers the estimate suggestions.
A goal's spent time is derived: sum the focus segments of every session whose
`goal_id` matches. Nothing is double-counted and nothing needs a running
counter.

`goal_steps.done_at` is a nullable timestamp rather than a boolean, so ticking a
step records *when* — which is what lets the app say "your longest step took 22m
against a 25m guess" and, over time, learn which kinds of step you routinely
underestimate. Unticking clears it and writes a `step_unticked` event; the
history stays intact.

Focus time is **derived by summing segments**, never stored as a running
counter. If the app is killed mid-session, the last open segment is closed at
its last-known timestamp on next launch and nothing is corrupted. Rollups are a
read cache for charts, rebuildable from segments at any time.

Nothing in this schema is an image, a face embedding, or an identifier.

---

## 5. Scope

### v1 — ship this

1. Onboarding → camera disclosure → camera permission
2. Goal queue: today's tasks with time budgets, reorder, carry-over badges
3. Goal composer: task name, time budget, **step checklist**, notes, over-commitment warning
4. Pick a goal + framing helper ("move back a little" / "face the camera")
5. Session screen: **countdown against the selected goal**, present / away / off-app state, checklist strip
6. Checklist screen: tick steps, % complete, **live pace forecast**
7. All-steps-done-early prompt: finish now, or keep polishing
8. Privacy mode toggle — abstract presence indicator instead of the camera preview
9. T−5 warning: one chime, a slim banner, no takeover
10. Time's-up check-in: "did you finish it?" with the checklist result and honest stats
11. Celebration path: time banked, under/over budget, streak, next goal teed up
12. Not-finished path: add time / move to tomorrow / park it, showing which steps remain
13. Distraction alerts naming the goal and what it's costing
14. Off-app tracking: "back on track" sheet naming where you went and for how long
15. Session summary: focus time, focus %, drifts, longest streak, off-app breakdown
16. Today screen: goals done, planned-vs-focused ring, streak, week chart
17. App report: which apps cost you the most focus time, tied to which goals
18. Usage-access opt-in flow (separate disclosure + deep link to system settings)
19. Settings: goal check-ins, alert tiers, grace period, screen dimming, delete all data

### Explicitly out of v1

- Background / minimized tracking (the FGS path — v2 at the earliest)
- Cloud sync, accounts, leaderboards
- Face **recognition** of any kind — see §6
- Pomodoro / break scheduling (v1.1, cheap to add)
- iOS (v2 — the architecture keeps it cheap; the vision pipeline is the only
  platform-specific part)
- Ads or in-app purchases

---

## 6. Play Store compliance

Every row is something that must exist before submission.

| Requirement | What we do |
| --- | --- |
| **Target API level** | Target Android 16 (API 36). From 31 Aug 2026, new apps and updates must target API 36+. |
| **Privacy policy** | Required because we request CAMERA. Public, stable URL, linked in the Console *and* in-app. Must state: on-device processing, no image storage, no transmission, no biometric identifiers, how to delete data. |
| **Prominent disclosure & consent** | A dedicated in-app screen shown *before* the runtime permission dialog, reachable in normal use without digging into menus. Names the data (camera), the use (detecting whether you're present, on-device only), and requires an affirmative tap. Back / tap-away must not count as consent. One of the most common rejection causes. |
| **Runtime permission** | CAMERA requested at the point of need — when starting the first session, never at launch. History and settings stay usable without granting it. |
| **Usage access** (`PACKAGE_USAGE_STATS`) | A *special* app access, not a runtime permission — there is no dialog. We show our own disclosure screen, then deep-link to `Settings.ACTION_USAGE_ACCESS_SETTINGS` where the user toggles it themselves. **The app must work fully without it**, degrading to "you were away from the app" with no app names. Gets its own prominent-disclosure screen, separate from the camera one. |
| **Package visibility** | Resolve app labels via a `<queries>` block matching `MAIN` + `LAUNCHER`, *not* `QUERY_ALL_PACKAGES` — that one carries a declaration form and a narrow approved-use list a focus app is unlikely to fit. If review pushes back on the broad `<queries>`, fall back to unnamed aggregate off-app time. |
| **Notifications** | `POST_NOTIFICATIONS` requested at the point of need — when the user enables distraction alerts, not at launch. Ordinary runtime permission, no declaration form. |
| **Exact alarms** | **Not used.** Play permits `SCHEDULE_EXACT_ALARM` only for alarm-clock and calendar apps and rejects other justifications. Nudges use `AndroidScheduleMode.inexactAllowWhileIdle`, which needs no permission and fires promptly because the device is awake and interactive exactly when we need to nudge. |
| **Data Safety form** | Declare "No data collected / No data shared". Google defines *collected* as transmitted off the device — camera frames are ephemeral, app-usage records stay in local SQLite, there's no analytics SDK, and there's no network access. The answer is unchanged by the new features, which is precisely why the no-internet decision was worth making. |
| **No network** | Release manifest explicitly removes INTERNET (`tools:node="remove"`). The app becomes structurally incapable of exfiltrating anything — the strongest privacy claim and the simplest Data Safety answer. |
| **Foreground service** | Not used in v1, so no `FOREGROUND_SERVICE_CAMERA`, no FGS type declaration, no demo video. This is the main reason v1 avoids background tracking. |
| **Biometric data** | ML Kit face *detection* returns a bounding box, head angles, and eye-open probability. It does not compute a faceprint or embedding, so no biometric identifier is created. **Never add face recognition** without legal review — that triggers Illinois BIPA, Texas CUBI, GDPR Art. 9, and Play's own biometric rules. |
| **Permissions declaration form** | Not triggered — no restricted permissions (no location, SMS, call log, all-files access, accessibility, QUERY_ALL_PACKAGES). |
| **Target audience** | Declare 13+ or 18+. Do not opt into the Families program — camera apps for children carry much heavier obligations. |
| **Health claims** | Market as a productivity tool. No "treats ADHD", no "clinically proven", no medical claims anywhere in the listing or the app. |
| **Account deletion** | Not applicable (no accounts), but ship an in-app "Delete all data" that genuinely wipes the database — reviewers check claims against behavior. |
| **Ads / Advertising ID** | No ad SDK in v1, so no AD_ID permission and nothing to declare. |
| **Closed testing gate** | Personal account registered after Nov 2023: 12 opted-in testers × 14 continuous days before applying for production. Recruit testers *during* development, not after. |
| **Content rating** | Complete the IARC questionnaire. A camera-based timer with no UGC, no ads, no purchases rates Everyone. |
| **Store listing honesty** | Screenshots must show the real app. Don't show a face-mesh overlay you didn't build. Misrepresentation is a policy violation. |

### Design choices made specifically to reduce review risk

- **No internet permission** → strongest possible answer on Data Safety
- **No foreground service** → skips the FGS declaration and demo-video review entirely
- **No analytics / crash SDK** → "no data collected" stays true
- **Camera preview visible by default** (plus Android 12+'s own green indicator) → transparency a reviewer can see
- **One-tap kill switch** that releases the camera immediately

---

## 6b. The web build and the shell APK (done)

Before the Flutter work starts, the whole idea has been built as a browser app
in [`web/`](web/README.md) and it works. Front camera presence detection, focus
timing, goals with checklists, the pace forecast, distraction alerts with the
ten tones, and the progress history are all running. It installs to an Android
home screen and runs offline.

This is not a mock. It is the same design and the same rules, and it earns its
place three ways: the thresholds can be tuned against real sessions before a
line of Dart is written, the interaction design gets tested by actually living
with it, and there is something usable while the ~9 weeks of Android work
happens.

**What it proves carries over.** The focus state machine, the segment-based
timing, the pace arithmetic, the goal and checklist model, the copy, and the
alert design are all portable to Flutter more or less as they are.

**What it cannot do, and why the Android build still matters.**

| Limit | Cause | Fixed by |
| --- | --- | --- |
| Cannot name the app you switched to, only that you left | No web API exposes other apps | `UsageStatsManager` via the Kotlin channel (Phase 2b) |
| No reminders while you are away | The page is frozen the instant you switch apps, so the alert has to fire on the way out and nothing can fire after | Notification channels and scheduled alerts (Phase 3b) |
| Detection quality is a step below | MediaPipe BlazeFace gives a box and six keypoints, so head turn is estimated from where the nose sits between the eyes | ML Kit's real head Euler angles and eye-open probabilities |
| ~12 MB first load | The WASM detection runtime ships with the page | Native ML Kit, already on the device |
| Not on Play | It is a web page | The APK |

The camera constraint from section 2 is unchanged here: the browser drops the
camera when the app is not in front, exactly as Android does. The web build
handles it the same way the Android build will, by closing the focus segment,
alerting on the way out, and attributing the gap on return.

### The shell APK

That web app is also wrapped as an installable APK in
[`android-shell/`](android-shell/README.md), so it can be sideloaded and used
now rather than lived without for nine weeks. It is a WebView serving the
bundled pages over `https://appassets.androidplatform.net/` through
`WebViewAssetLoader`, which matters because `getUserMedia` refuses to run in a
non-secure context and a `file://` page is not one.

Two things are bridged to Kotlin because the WebView cannot do them: Android
notifications, which WebView does not implement at all, and the hardware back
button, which is offered to the app's own router before it is allowed to quit.

Worth being clear about what this is and is not. It is a legitimate way to put
the app on your own phone today. It is **not** the Play Store submission: Play
takes a dim view of apps that are only a WebView wrapper, the shell cannot do
the app usage tracking that needs `UsageStatsManager`, and the detection quality
is a step below ML Kit. The Flutter build in the phases below is still the
product. The shell buys the one thing a plan cannot, which is weeks of real use
before the real build is finished.

Notably, the shell has **no `INTERNET` permission**. The "nothing leaves your
phone" claim is enforced by Android rather than promised by the code, which is
the same posture section 6 sets out for the release manifest.

It has been run end to end on an Android 15 emulator: camera opens inside the
WebView, the WASM detector starts, a session counts real time, steps tick off
and the summary adds up. Which incidentally validates the one thing section 2
worries about most, that a browser-grade camera pipeline can hold a face at a
usable frame rate, before any of the ML Kit work starts.

---

## 7. Build phases

| # | Phase | Work | Est. |
| --- | --- | --- | --- |
| 0 | Setup | Flutter project, repo, package ID, device provisioning, release signing keystore — **back the keystore up**, losing it means you can never update the app | 1 day |
| 1 | Vision spike | Camera stream → ML Kit → face on screen. Solve YUV + rotation on 2–3 devices. Prove frame rate and battery. **Highest-risk phase — do it before anything else.** | 3 days |
| 2 | Focus engine | Pure-Dart state machine + unit tests with a fake clock, including the OFF_APP transitions. Tune thresholds against your own recorded sessions. | 2 days |
| 2b | Usage-stats channel | Kotlin `MethodChannel` over `UsageStatsManager.queryEvents`, gap attribution, package-label resolution, graceful degradation when access isn't granted | 2 days |
| 3 | Persistence | Drift schema, segment writing, crash recovery, rollups, goal queue, carry-over job, streak queries, estimate suggestions from `goal_events` | 3 days |
| 3b | Alerts and sound | Notification channels, the three nudge tiers, inexact scheduling, cancel-on-resume, ten alert tones plus the Settings preview list | 2 days |
| 4 | UI | ~21 screens: goal queue, composer with step editor, framing, session countdown, checklist + pace forecast, done-early prompt, T−5 banner, check-in, celebration, not-finished branch, charts, app report | 9 days |
| 5 | Compliance layer | Two disclosure screens (camera + usage access), permission flows, delete-all-data, privacy policy written and hosted, manifest hardening | 3 days |
| 6 | Hardening | Low light, multi-device, thermal and battery measurement, no-face-for-an-hour edge cases, orientation changes, phone-call interruptions | 3 days |
| 7 | Store prep | Icon, feature graphic, screenshots, descriptions, Data Safety, content rating, internal test track | 2 days |
| 8 | Closed testing | 12 testers × 14 days, fix what they report | 14 calendar days |
| 9 | Production | Apply for production access, staged rollout 20% → 100% | 2 days |

**≈30 working days of build + 14 calendar days of the testing gate.**
Realistically 9–10 weeks part-time. Off-app tracking, alerts, goals and
checklists added about ten days on top of the original camera-only plan: two for
the Kotlin usage-stats channel, one for the alert tiers, one for the goal queue
and carry-over logic, five for the extra screens, one for the second disclosure
flow. The pace forecast itself is nearly free — it's four lines of arithmetic
over data the checklist already holds.

---

## 8. Risks

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| YUV→InputImage conversion and rotation break on some OEMs | High | Phase 1 spike on 3 devices before committing to the rest |
| Battery drain makes the app unpleasant to use | High | 1 frame/700ms, 480p, screen dimming, measure with Battery Historian, adaptive backoff when the device is hot |
| Rejected for prominent disclosure | Medium | Build both screens exactly to the policy shape: before the permission request, affirmative tap, no dark patterns |
| Play treats the broad `<queries>` block as `QUERY_ALL_PACKAGES` | Medium | Keep per-app naming behind a config flag so it can be dropped without a rewrite; aggregate off-app time still works |
| Few users grant usage access — it's buried three levels deep in Settings | High | Make it genuinely optional, ask only after they've completed a session and seen the value, and show exactly what they'd gain |
| Nudges feel naggy and users disable notifications entirely | Medium | Ship every tier as a separate toggle, default the 3-minute sound tier to off, and never nudge outside a running session |
| The check-in interrupts real flow at exactly the wrong moment | Medium | T−5 warning so it's never a surprise; the check-in is a screen you can leave, not a modal you must answer; whole feature is one toggle away from off |
| "The goal clock didn't pause when I was distracted" reads as a bug | Medium | Say it in the UI at three points — framing screen, drift note, back-on-track sheet. If testers still hate it, make it a setting rather than a rewrite: the deadline is a single derived value |
| Users set unrealistic budgets, miss everything, and quit | Medium | Over-commitment warning in the composer using their own last-month ceiling; estimate suggestions after repeated overruns; "not yet" copy that never reads as failure |
| The forecast is confidently wrong on lumpy work — four trivial steps then one huge one | Medium | Show "no signal yet" until at least one step is ticked; word every verdict as *"at this pace"*, never as a prediction; show both bars so the user can see the reasoning and overrule it |
| Nobody bothers writing checklists | Medium | Steps are optional everywhere; the goal works without them and simply says less. Sell them once, at the point they'd have helped: the not-finished screen |
| Head pose ≠ actual attention; users call it inaccurate | Medium | Be honest in listing and onboarding about what it measures; ship the grace period as a visible, tunable setting |
| Low-light detection failure | Medium | Detect sustained low confidence and surface "can't see you clearly — more light?" rather than silently logging you as absent |
| Closed-testing gate stalls launch | Medium | Register as an Organization if you have a registered business; otherwise line up 12 testers in week 1 |
| Wakelock + camera on a hot device throttles | Low | Thermal listener, reduce sample rate, warn the user |

---

## 9. Decisions needed before Phase 0

1. **Check `focusowl` is actually available** on Play, and as a domain and social
   handle. The package id `com.<yourdomain>.focusowl` is permanent once
   published, so this is worth half an hour now rather than a rename later.
2. **Personal or Organization** Play account — decides whether you face the
   14-day gate.
3. Free forever, or free now with a paid tier later? Doesn't change v1 code, but
   changes the listing and whether we scaffold billing.
4. Camera preview visible by default, or the abstract presence dot?
   Recommendation: preview — it's more reassuring and helps users frame
   themselves.

---

## Sources for the policy claims above

- Target API level requirements — https://support.google.com/googleplay/android-developer/answer/11926878
- Closed testing for personal accounts — https://support.google.com/googleplay/android-developer/answer/14151465
- Foreground service types are required — https://developer.android.com/about/versions/14/changes/fgs-types-required
- FGS and full-screen intent requirements — https://support.google.com/googleplay/android-developer/answer/13392821
- Prominent disclosure and consent best practices — https://support.google.com/googleplay/android-developer/answer/11150561
- Permissions and APIs that access sensitive information — https://support.google.com/googleplay/android-developer/answer/16558241
