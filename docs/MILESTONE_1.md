# Milestone 1: Core Alarm

**Goal:** the full local sequence on the target phone:
**arm → close app → lock phone → remove SIM → countdown → loud alarm → unlock → enter PIN → stop alarm.**

**Result: passed** (stages 1A, 1B, 1C, 1C.1, 1D). App name: **SIM Sentinel**. Test device: Nothing Phone (3a) Pro, Android 17 (API 37). Build settings: `minSdk 33`, `targetSdk 36` (Flutter's default).

Read [MILESTONE_0.md](MILESTONE_0.md) first for the basics (foreground service, SimMonitor, the bridge, the glossary).

---

## 1. How the milestone was built

| Stage | Added | Exit test |
|---|---|---|
| **1A** | Persisted state machine, arm/disarm, debounced removal/restore detection, `ChannelHandler` | SIM out → COUNTDOWN, SIM back → ARMED |
| **1B** | Native countdown with an absolute deadline and wake lock, configurable 5-60 s | Alarm state exactly N s after removal, also locked/idle |
| **1C** | Looping alarm on the alarm stream, max-volume defence, PIN store, PIN-gated disarm, test alarm | Alarm plays, only the PIN stops it |
| **1C.1** | PIN dialogs show errors inline, faster volume defence, false-warning fix | Hold volume-down: stays loud; lockout visible in dialog |
| **1D** | Real UI (status card, adaptive button, Settings), permission explainer, honest "not running" status | PRD acceptance criteria 1-12 |

---

## 2. State machine

```
DISARMED --arm (PIN set, permissions, one active SIM)--> ARMED
ARMED    --baseline SIM missing, stable 1.5 s----------> COUNTDOWN
COUNTDOWN--baseline SIM back, stable 2 s---------------> ARMED      (cancel)
COUNTDOWN--deadline reached----------------------------> ALARMING
ALARMING --SIM returns---------------------------------> ALARMING   (latched)
ARMED / COUNTDOWN / ALARMING --correct PIN-------------> DISARMED
```

| Setting | Value |
|---|---|
| Debounce, removal | 1.5 s |
| Debounce, restore | 2 s (so reinsertion must happen at least ~2 s before the deadline) |
| Countdown | 5-60 s, default 10 s, changed only while disarmed |
| Countdown start | Measured from when the SIM first went missing (deadline = now + N - 1.5 s) |
| Disarm / stop alarm | One PIN-gated operation in every state |
| Baseline stored | Subscription ID only (no phone number) |

---

## 3. Kotlin files (`android/app/src/main/kotlin/com/example/anti_theft_protection/`)

### `state/ProtectionState.kt`
- `enum ProtectionState { DISARMED, ARMED, COUNTDOWN, ALARMING }`.
- `ProtectionStore` persists in SharedPreferences (`protection_state`): state, baseline subscription ID, countdown seconds, countdown deadline.
- **Deadline is an `elapsedRealtime()` value**, an absolute point in time, not a tick count. It is stored only while the state is COUNTDOWN (`setState` removes it otherwise), so stale deadlines cannot linger.
- `remainingMs()` clamps to at most one full countdown, because after a reboot `elapsedRealtime` restarts and an old deadline would be meaningless.

### `sim/SimMonitor.kt`
- Registers `OnSubscriptionsChangedListener`. A callback is **only a prompt to re-read state**: it never decides anything.
- `evaluate()` checks "is the baseline ID in `activeSubscriptionInfoList`?" If that differs from the last *confirmed* answer, it schedules a confirmation (1.5 s for removal, 2 s for restore). A pending timer is not restarted by later callbacks in a burst (reinsertion fires ~11), and it is cancelled if the state flaps back.
- `confirm()` re-reads once more and only then calls `onRemovalConfirmed` / `onRestoreConfirmed`.
- `initiallyPresent`: ARMED assumes the SIM is present, COUNTDOWN/ALARMING assume it is missing, so a service restart converges to the right state.
- A 10 s partial wake lock is held only while a confirmation is pending (a sleeping CPU could otherwise stall the debounce).
- If subscriptions cannot be read (permission revoked) it logs and does nothing, rather than guessing.

### `alarm/CountdownManager.kt`
Runs one countdown toward the absolute deadline with a `Handler`, holding a partial wake lock for `remaining + 5 s` (a safety cap so a bug cannot drain the battery). `cancel()` releases it. On expiry it calls `onExpired`.

### `alarm/AlarmPlayer.kt`
- `MediaPlayer`, looping, `USAGE_ALARM` + `CONTENT_TYPE_SONIFICATION` (plays in silent mode, ignores media volume).
- **Sound source:** `res/raw/atp_alarm.<any extension>` looked up by name at runtime; if absent, the system default alarm tone. The audio file is not distributed (licensing).
- Requests exclusive transient audio focus and **deliberately ignores focus loss** (logs it).
- **Volume defence:** sets the alarm stream to max at start, then re-asserts on every `VOLUME_CHANGED_ACTION` broadcast plus a 100 ms backup loop. The owner's volume is restored on stop. The "restricted" warning is judged only once, at start, before any key can be pressed.
- Wake lock 30 s, renewed about every 10 s. A player error restarts playback after 500 ms.
- `start(autoStopMs)` is also used by the 5 s **test alarm**.

### `state/PinStore.kt`
- PIN is 4-8 digits. Stored as **PBKDF2WithHmacSHA256**, 120,000 iterations, random 16-byte salt, 256-bit key. The PIN itself is never stored or logged.
- Constant-time comparison (`MessageDigest.isEqual`).
- **Lockout:** 5 free wrong attempts, then 30 s, doubling per further failure up to 15 min. State is persisted (`elapsedRealtime` base; after a reboot the full lock is applied again). Attempts made during a lock are not even checked.
- Returns `attemptsLeft` and `lockedMs`; after a lock expires one more mistake locks again.

### `service/MonitoringService.kt`
- Foreground service with types **`specialUse | mediaPlayback`** (`mediaPlayback` is what lets audio start from the background on Android 17). Started from the visible Arm tap.
- `onStartCommand`: posts the notification immediately; if state is DISARMED it stops; otherwise builds `SimMonitor` once. If recreated mid-COUNTDOWN it resumes the timer (clamped); if recreated mid-ALARMING it restarts the alarm.
- Transitions: `onRemoval` (ARMED → COUNTDOWN, start timer), `onRestored` (COUNTDOWN → ARMED, cancel timer; ignored in ALARMING), `onCountdownExpired` (COUNTDOWN → ALARMING, start alarm).
- Notification: channel `monitoring` (low importance), ongoing, tap opens the app, shown immediately (`FOREGROUND_SERVICE_IMMEDIATE`), a built-in countdown chronometer in COUNTDOWN (no wake-ups).
- `START_STICKY`; `onDestroy` stops the alarm (restoring volume), countdown and monitor.

### `bridge/ChannelHandler.kt` and `MainActivity.kt`
`MainActivity` only creates the handler and forwards permission results. `ChannelHandler` is the **only** entry point from Flutter (contract below). Guards in `arm`: already active, no PIN, missing permissions, SIM unreadable, no SIM, more than one SIM.

### `state/SpikeLog.kt` (temporary)
Last 100 lines in SharedPreferences and Logcat (tag `SimSpike`). Replaced by `EventLogStore` in Milestone 2. `EventLogStore.kt` is still an empty stub.

### `AndroidManifest.xml`
Permissions: `READ_PHONE_STATE`, `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`. Service `.service.MonitoringService`, not exported, type `specialUse|mediaPlayback`.

---

## 4. Dart files (`lib/`)

| File | Role |
|---|---|
| `main.dart` | `SimSentinelApp`, Material 3, light/dark themes |
| `models/protection_state.dart` | `ProtectionState` enum + `NativeStatus` |
| `services/native_bridge.dart` | The only file that knows the channel; typed wrappers, `AuthResult`, `PinStatus`, `PermStatus` |
| `screens/home_screen.dart` | Status card, one adaptive button (*Set a PIN to begin → Arm protection → Disarm → Stop alarm*), hint text. Polls every 500 ms **only while visible** (`WidgetsBindingObserver`) |
| `screens/settings_screen.dart` | Countdown slider, set/change PIN, test alarm, permission status with explanations, limits text; controls disabled while armed |
| `screens/event_log_screen.dart` | The temporary debug log (copy, clear) |
| `widgets/status_card.dart` | Colour-coded state; shows **"Starting…"** until the service confirms and the red **"Protection NOT active"** if it died |
| `widgets/pin_dialog.dart` | Dialog that stays open on mistakes and shows errors/attempts/lockout countdown inside itself |
| `widgets/pin_flows.dart` | Disarm and set/change-PIN flows; malformed PINs are rejected in Dart without using an attempt, real guesses are judged only in Kotlin |
| `widgets/permission_flow.dart` | Explains Phone and Notifications before Android asks; if refused, offers "Open settings" |

`screens/pin_screen.dart` was dropped (dialogs replaced it) and `test/widget_test.dart` (Flutter's counter test) was deleted. `models/event_log_entry.dart` is a stub for Milestone 2.

---

## 5. Bridge contract (v1, channel `anti_theft/native`)

| Method | Arguments | Returns |
|---|---|---|
| `requestPermissions` | none | `bool` all granted |
| `permissionStatus` | none | `{phone, notifications}` |
| `openAppSettings` | none | opens the system App info page |
| `arm` | none | status map, or error (`ALREADY_ACTIVE`, `NO_PIN`, `PERMISSION`, `NO_ACCESS`, `NO_SIM`, `MULTI_SIM`) |
| `disarm` / `stopAlarm` | `pin` | `{ok, lockedMs, attemptsLeft}` |
| `setPin` | `pin`, optional `oldPin` | `{ok, lockedMs, attemptsLeft}`, or error (`NOT_DISARMED`, `BAD_PIN`) |
| `pinStatus` | none | `{lockedMs, attemptsLeft}` |
| `testAlarm` | none | null, or error `NOT_DISARMED` |
| `setCountdownSeconds` | `seconds` (5-60) | status map, or error `NOT_DISARMED` |
| `getStatus` | none | `{state, serviceRunning, remainingMs, countdownSeconds, hasPin}` |
| `getLog` / `clearLog` | none | log text / null |

Rules: **Kotlin is authoritative.** Flutter queries `getStatus` on every launch and every refresh and never trusts its own state.

---

## 6. Android platform notes

- **Android 17 background-audio hardening.** Playing audio, taking focus and changing volume from the background need a visible activity or a non-short foreground service, and apps targeting API 37 also need while-in-use capability. Failures are silent. Our design: the service is started from the visible Arm tap with type `mediaPlayback`. Tested with `adb shell cmd audio set-enable-hardening throw`: the alarm still sounds and no exceptions occur.
- **Probable limitation:** a service restarted by Android after being killed, or started from `BOOT_COMPLETED`, may lose audio rights and be silent. Not yet tested (Milestone 2).
- **Wake locks:** debounce (10 s cap), countdown (remaining + 5 s), alarm (30 s, renewed). None are held while merely ARMED.
- **Battery:** while ARMED nothing polls; work happens only on SIM events. A 4-hour measurement is planned for Milestone 2.

---

## 7. Test results

| Test | Result |
|---|---|
| Countdown accuracy | Alarm state 10.007 s, 10.016 s, 15.015 s and 15.025 s after removal for 10/15 s settings (about 25 ms error) |
| Locked / app swiped away / unplugged ~16 min and ~41 min idle | Detected and alarm fired on time |
| **Overnight idle** | SIM removal in the morning still detected and the alarm rang |
| Reinsertion during COUNTDOWN | Cancelled, back to ARMED |
| Reinsertion during ALARMING | Alarm kept playing (latched) |
| Airplane mode | No state change |
| Wrong PIN ×5 | Alarm continues; lockout 30 s; dialog shows attempts left and a live countdown; reopening the dialog during a lock shows the lock |
| Volume-down during alarm | Snaps back; no false warning after the fix |
| Android 17 hardening `throw` mode | Passed |
| Release build relaunch after swipe-away | Opens normally (the debug-build splash hang was a debug artifact) |
| PRD acceptance criteria 1-12, incl. force-stop while armed | Passed; the card shows "Protection NOT active" |
| Headline run (unplugged) | Passed |

---

## 8. False positives and false negatives

**Possible false alarms** (state-based detection, so these are the cases where the subscription genuinely disappears):
- Bumping or reseating the SIM tray (tested: counts as removal; reinserting in time cancels).
- Disabling the SIM in system settings, or an eSIM/profile change (expected to look like removal; **not yet tested**).
- Callback bursts and airplane mode: **do not** trigger (tested).

**Cases the app can miss:**
- Phone powered off, force-stopped, or service killed (the UI reports "NOT active" only when the app is opened).
- `READ_PHONE_STATE` revoked while armed (monitor cannot read; it logs only).
- Reboot while armed (no recovery yet).
- A different SIM swapped in: detected because the baseline ID is missing (assumes a new SIM gets a new subscription ID; confirmed only for removal/reinsertion of the same SIM).

---

## 9. Known issues and limitations

1. **Alarm loop gap:** a ~1 s gap on each loop remains even with a clean `.wav`, so it is not the file. Cause unknown; candidate fix is gapless playback via `AudioTrack` (Milestone 2).
2. **Notification can disappear while the service keeps running** (seen overnight). Android 14+ allows users to dismiss foreground-service notifications. Planned: re-post on dismissal and on app open.
3. Holding volume-down dips the volume for an instant before it snaps back. Fully preventing it is not possible without accessibility-level key interception.
4. No in-app alarm-sound picker (Milestone 2); the sound file is not distributed.
5. Single-SIM only. Debug log is temporary. No reboot recovery. Cannot survive power-off, force-stop, uninstall or factory reset.
6. PIN hash is in app-private SharedPreferences (salted and slow, but not Keystore-wrapped).

---

## 10. Problems hit during the milestone

| Problem | Cause | Fix |
|---|---|---|
| False "volume restricted" warning | Read-back raced a held volume key | Judge it once, at alarm start |
| Alarm gave up volume to a held key | 250 ms polling | Broadcast reaction + 100 ms loop |
| Feedback hidden in snackbars | Dialog closed on every try | Inline errors in a dialog that stays open |
| Notification appeared late | Android 12+ defers foreground notifications | `FOREGROUND_SERVICE_IMMEDIATE` |
| Debug build hung on reopen | Debug-build behaviour | Release build works |
| Service death while ALARMING | IDE "stop" kills the process | UI now reports "NOT active"; resume flow planned |

---

## 11. Notes collected for a future INSTALL.md

- Flutter + Android SDK, physical Android 13+ phone, USB debugging, `flutter run --release`.
- Your own sound at `android/app/src/main/res/raw/atp_alarm.<ext>` (lowercase, no hyphens); otherwise the default alarm tone.
- Grant Phone and Notifications; set a PIN before arming; single-SIM phones only.
- Battery: set the app to unrestricted / allow background activity (OEM specific; verify in Milestone 2).
- Check Do Not Disturb allows alarms; use Test alarm.
- Android 17: arm from the visible app; restarts and reboots may be silent.
- Change the application ID if you publish a fork.

---

## 12. Next: Milestone 2 (hardening)

Notification resilience and "Resume protection", flashlight strobe, gapless alarm loop, real event log, alarm-sound picker, reboot/force-stop/battery behaviour, permission-revocation handling, 4-hour battery measurement, a few unit tests, optional biometric unlock.
