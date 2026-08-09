# Focus Owl

Set a goal, put your phone where it can see you, and the owl counts the time you
are actually there. Everything stays on the device: no account, no upload, no
recording.

The camera looks for **a** face, not **your** face. There is no enrolment and no
template, so it cannot tell you from anyone else. That is a deliberate line, and
it is what keeps the app clear of the biometric identifier rules that face
recognition would drag in.

## What is in here

| | |
| --- | --- |
| **[FocusOwl.apk](FocusOwl.apk)** | Installable Android app. Copy it to your phone and open it. |
| **[PLAN.md](PLAN.md)** | The full build plan for the native Flutter app, including the Play Store compliance work. |
| **[plan-page.html](plan-page.html)** | The same plan, laid out to read. |
| **[ui-prototype.html](ui-prototype.html)** | The clickable design prototype, 21 screens, plus the user flow map. |
| **[web/](web/README.md)** | The working web app. Real camera detection, real timing, runs in a phone browser. |
| **[android-shell/](android-shell/README.md)** | The Android wrapper that turns the web app into the APK. |
| **[tools/](tools/)** | One-shot setup for the Android toolchain on a fresh machine. |

## Three versions, on purpose

**The prototype** answers "is this the right design". Clickable, no logic behind it.

**The web app** answers "does this actually help". It is fully working software:
camera presence detection via MediaPipe, focus time derived from segments,
goals with time budgets and checklists, a pace forecast, ten alert tones,
distraction tracking and a week of history. It exists so the idea can be used
and tuned before nine weeks of Android work is committed to.

**The APK** is that web app wrapped in a WebView shell so it installs and runs
like any other app, with a launcher icon, Android notifications, and no
`INTERNET` permission at all.

**The Flutter app in [PLAN.md](PLAN.md) is still the product.** Three things
need native code and cannot be done any other way: naming the app you switched
to, which needs `UsageStatsManager`; reminders that fire while you are away,
which need real scheduling; and ML Kit's head angles and eye-open probabilities,
which are a real step up from what a browser can measure.

## Installing the APK

Copy `FocusOwl.apk` to your phone and tap it. Android will ask you to allow
installs from that source, which is normal for anything outside the Play Store.
Over USB instead:

```
adb install -r FocusOwl.apk
```

It is signed with the standard debug key, which is fine for your own phone and
not fine for Play. A real release needs its own keystore, backed up, because
losing it means never being able to update the app again.

## Building it yourself

```powershell
.\tools\setup-android-toolchain.ps1     # once: JDK 17, Android SDK, Flutter
.\android-shell\build-apk.ps1           # rebuilds the web bundle and the APK
```
