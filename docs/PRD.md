# PRD: SIM Sentinel, Public Edition

**Status:** Milestone 1 complete; Milestone 2 next\
**Version:** 0.3 (public edition)\
**Platform:** Android 13+ (`minSdk` 33, `targetSdk` 36)\
**Primary device for development and testing:** Nothing Phone (3a) Pro, Android 17 (API 37)\
**Implementation approach:** Flutter UI + native Android/Kotlin service\
**Distribution:** Free, ad-free, fully offline app for the Google Play Store; open source on GitHub\
**Companion document:** `PERSONAL_EDITION.md` (maintained privately, features deliberately kept out of this edition)

------------------------------------------------------------------------

## Changelog (v0.2 to v0.3)

-   **Scope split.** This PRD now describes only the **public edition** that is meant for strangers and for Google Play. Features that need powerful or sensitive permissions (SMS commands, internet commands, location reporting, camera research) moved to `PERSONAL_EDITION.md`, a separate project for the owner's own phone.
-   **Non-goals rewritten** and a new section, **"What this app relies on from Android"**, added. The app does not try to stop power-off or uninstall; it depends on the phone's own protections and on Google's theft-protection features, and it guides the owner to enable them.
-   New requirements: **FR-15** setup checklist, **FR-16** multi-SIM support, **FR-17** donation link (deferred; policy check first).
-   FR-05 now requires a **bundled sound with clear licensing** plus a picker.
-   New section: **Distribution requirements (Google Play)**.
-   Milestones restructured: hardening, compatibility and polish, then Play release.

------------------------------------------------------------------------

## 1. Product overview

SIM Sentinel is a minimal anti-theft alarm. The owner arms it before travelling. While armed, the app watches for the disappearance of the phone's active SIM subscription. If the SIM appears to have been removed, a countdown starts and then a loud, repeating alarm plays. The alarm continues independently of the Flutter screen and stops only after the owner unlocks the phone, opens the app and enters the app PIN.

The app is free, has no ads, no accounts, no analytics and no network use. It does exactly what it advertises and nothing else.

It is a **deterrent that works alongside** the phone's own security and Google's theft-protection features. It is not a guarantee that a stolen phone can be tracked, kept powered on, or protected from being disabled.

## 2. Problem statement

A thief often removes the SIM to cut cellular communication. The owner wants the phone to react locally to a suspected SIM removal, even when the app is not visible and the phone has no internet, and to make casual tampering conspicuous.

## 3. Goals

1.  Let the owner manually arm and disarm protection.
2.  Detect a likely disappearance of the SIM subscription that was present when protection was armed.
3.  Start a configurable countdown, then play a loud, repeating alarm.
4.  Keep countdown and alarm logic native so they do not depend on the Flutter UI.
5.  Require the owner to unlock the phone and enter the PIN to stop an active alarm.
6.  Show monitoring state through an ongoing notification, and be honest when protection is not active.
7.  Guide the owner to enable the phone's own protections that this app depends on.
8.  Communicate limitations, permissions and status clearly.
9.  Meet Google Play requirements for a free, privacy-respecting utility.

## 4. Non-goals

The public edition will **not**:

-   Try to stop the phone from being powered off, force-stopped, uninstalled or factory-reset. That would need device-administrator-style control, and it is the behaviour of malware. Protection against these relies on the phone itself (next section).
-   Hide itself, hide its notification, or operate covertly in any way.
-   Photograph, record audio or capture anything silently.
-   Bypass or weaken lock-screen security, or use device-admin or accessibility privileges.
-   Guarantee operation after Android or the manufacturer stops the app.
-   Treat loss of signal, airplane mode or loss of internet as SIM removal.
-   Collect data, show ads, require an account or use the network.
-   Replace Google's or the manufacturer's theft protection. It complements them.

## 5. What this app relies on from Android

The app is effective only if the owner's phone is set up sensibly. It cannot enforce or verify most of this, so it **tells the owner** and checks what it can.

| Dependency | Why it matters | Can the app check it? |
|---|---|---|
| A **secure lock screen** (PIN, pattern or biometric) | Without it anyone can open the phone and the app | Yes (`KeyguardManager.isDeviceSecure`) |
| **Power-off needs unlocking**, where the phone offers that option (the developer's phone does; it is not universal) | Otherwise a thief can switch the phone off before it reacts | No; guidance only |
| **Google's theft protection and Find Hub**, and where available Theft Detection Lock, Offline Device Lock and Identity Check (names and availability vary; verify wording at release) | Locks and locates the phone; this app does not replace it | No; guidance only |
| Quick settings (airplane mode, etc.) not reachable from the lock screen, where possible | Makes silencing the phone harder | No; guidance only |
| App **not battery-restricted** | Prevents the OS from stopping monitoring | Yes (`isIgnoringBatteryOptimizations` query) |
| Notification and Phone permissions granted | Needed to monitor and to show status | Yes |
| Optional SIM PIN lock | A removed SIM is useless to a thief | No; guidance only |

## 6. Primary user journey

1.  The owner opens the app, sets a PIN and works through the setup checklist.
2.  The owner taps **Arm protection**; the app explains and requests permissions.
3.  The service starts while the app is visible; the app shows **Armed** only once the service confirms.
4.  The owner leaves the app and locks the phone.
5.  If the baseline subscription disappears and stays missing for the debounce period, the countdown starts.
6.  If the same subscription returns (stable for 2 s) before expiry, the countdown is cancelled.
7.  At expiry the alarm starts (sound, and flashlight if enabled). Reinserting the SIM does not stop it.
8.  The owner unlocks the phone, opens the app, enters the PIN and stops the alarm; protection returns to **Disarmed**.

## 7. Functional requirements

### P0: Required for the public release

#### FR-01: Arm and disarm protection

-   One unambiguous state: **Disarmed**, **Armed**, **Countdown active**, **Alarm active**, with a neutral **Starting…** until the service confirms.
-   Arming happens from a visible screen and is refused if protection is already active, no PIN is set, permissions are missing, the SIM cannot be read, or no active SIM exists.
-   The app never claims protection is active unless the service is running; otherwise it shows **Protection NOT active**.
-   **Disarming and stopping the alarm require the PIN in every state.**

#### FR-02: Record the SIM baseline

-   On arming, store only the **subscription ID(s)** of the active SIM(s). Never store or show the phone number.
-   Multi-SIM handling is FR-16.

#### FR-03: Detect likely SIM removal

-   Observe changes with `SubscriptionManager`. **Callbacks are prompts, not events:** each one re-reads the active list. Removal means a baseline ID is absent for **1.5 s**; restoration needs **2 s** of stability.
-   Mobile-data loss, signal loss, airplane mode and callback bursts must not trigger it.
-   Log events with timestamps. Document known false-positive and false-negative cases (`docs/MILESTONE_1.md`).

#### FR-04: Countdown

-   Configurable **5-60 s, default 10 s**, changeable while disarmed.
-   Native, with an absolute deadline measured from when the SIM first went missing, persisted, with a partial wake lock for its duration.
-   Status in the app and as a chronometer in the notification.
-   If the original subscription returns before expiry, cancel and return to **Armed**.

#### FR-05: Alarm playback

-   Native looping `MediaPlayer` on the **alarm stream**, so it sounds in silent mode and ignores media volume.
-   **Sound:** the app ships at least one alarm sound that is **owned by the project or has a licence permitting redistribution**, and lets the owner **pick another or import a file**. The phone's default alarm tone is the fallback. (Today the sound is a user-supplied `res/raw/atp_alarm.<ext>`.)
-   Plays until the PIN is entered or the OS interrupts it. Audio focus loss is ignored and logged.
-   **Volume defence:** maximum at alarm start, re-asserted on each volume-change broadcast plus a 100 ms loop; the owner's volume is restored afterwards. The app does not claim to override Do Not Disturb, hardware buttons or every audio policy.
-   Foreground service types `specialUse|mediaPlayback`, started from the visible Arm action (Android 17 background-audio rules).
-   Test alarm (5 s, disarmed only).
-   Known issue: a ~1 s gap on each loop; gapless playback to be investigated.

#### FR-06: PIN-protected cancellation

-   PIN of **4-8 digits**, set before arming; changing it needs the current PIN.
-   Salted **PBKDF2WithHmacSHA256** hash (120,000 iterations), verified in Kotlin only; never stored or logged in plaintext.
-   **Throttling:** 5 free attempts, then 30 s doubling to 15 min, persisted. The dialog shows attempts remaining and a live lockout countdown inside itself, and never reveals how close a wrong PIN was.
-   Clearing app data or uninstalling loses the PIN and state; documented.

#### FR-07: Persistent status notification

-   Ongoing, accurate, with no secrets; tapping opens the app; shows the countdown in the Countdown state.
-   **Known issue:** Android 14+ lets users dismiss foreground-service notifications. Re-post on dismissal and whenever the app opens (Milestone 2).
-   If the service stops, the app reports it when opened; detection while closed is planned.

#### FR-08: Local event log

-   Today: a temporary debug log. Milestone 2: a structured, local, clearable log (arm, disarm, SIM changes, countdown start/cancel, alarm start/stop, timestamps, minimal data).

#### FR-15: Setup checklist (new)

-   A first-run prompt and a permanent **Setup** screen listing the dependencies in section 5.
-   Items the app can check show a green tick or a warning; guidance-only items are clearly labelled "cannot be verified", with a button that opens the relevant system settings.
-   Wording must not promise protection the app cannot deliver.

#### FR-16: Multi-SIM support (new)

-   Most phones in the wider market are dual-SIM or eSIM, so single-SIM-only is not enough for a public release.
-   Baseline all subscriptions active at arming; trigger when **any** of them disappears. Define behaviour for eSIM profile changes and for a SIM being disabled in settings. Test on real dual-SIM hardware.
-   Until then arming is refused with a clear message on multi-SIM phones.

### P1: Enhancements (public edition)

#### FR-13: Optional biometric unlock

-   Opt-in alternative to the PIN for disarming or stopping the alarm, using `BiometricPrompt` with strong (Class 3) biometrics only. PIN remains mandatory (setup, fallback, settings).
-   Verification stays native; Dart never sends a "success" flag.
-   Document the trade-off: any fingerprint enrolled on the phone can stop the alarm.

#### FR-14: Flashlight strobe

-   While the alarm is active, blink the rear flash as a visual indicator (the camera torch API does not need camera capture or the CAMERA permission; verify on target devices).
-   **At most about 3 flashes per second** (photosensitivity safety). Optional setting; the test alarm also flashes; off when the alarm stops; handle no flash, camera in use and overheating.

#### FR-17: Donation link (new, deferred)

-   A small link at the bottom of Settings for people who want to support the app. The app must stay free, ad-free and fully functional without it.
-   **Check Google Play's current Payments and donation rules before adding**, since in-app donation links may not be allowed or may need special handling. Fallback: put the donation link only in the GitHub README and on the store listing website, not inside the app.

### Moved out of this PRD

FR-09 (SMS commands), FR-10 (internet commands), FR-11 (location reporting) and FR-12 (camera research) are described in `PERSONAL_EDITION.md`. Their requirement numbers are kept there so references still make sense. **FR-12's rule applies everywhere:** no covert camera or audio capture.

## 8. Non-functional requirements

### Reliability

-   The state machine is native and independent of the Flutter lifecycle; state is persisted; mid-countdown and mid-alarm recovery works after service recreation.
-   Foreground-service declarations and permissions match the actual work; the service starts from a visible activity.
-   Test under screen lock, navigation away, activity destruction, process recreation, battery optimisation, reboot and force-stop (reboot and battery remain).
-   Never describe a foreground service as impossible for Android or the manufacturer to stop.

### Security and privacy

-   Collect the minimum data (subscription IDs). No network, no analytics, no ads, no accounts.
-   Never log PINs or secrets. Keep signing keys and any secrets out of source control.
-   Consider wrapping the PIN hash with the Android Keystore.

### Usability

-   The main screen makes the state obvious. Permission explanations appear before Android's prompts. Missing permissions or a dead service are shown as "protection not active".
-   Plain language, sensible defaults, accessible (screen-reader labels, large touch targets, readable contrast).

### Battery and performance

-   No polling while armed; work happens only on SIM events; wake locks are short and capped; Home stops refreshing when not visible.
-   A 4-hour armed measurement is planned for Milestone 2.

### Maintainability

-   Android-specific logic lives in a small Kotlin module. Flutter handles UI and configuration.
-   One documented `MethodChannel` (`anti_theft/native`, contract v1 in `docs/MILESTONE_1.md`); changes to it are additive and versioned.

## 9. Technical architecture

**Flutter (`lib/`):** `main.dart`; `models/`; `services/native_bridge.dart`; `screens/` (home, settings, log, later setup); `widgets/` (status card, PIN dialog and flows, permission flow).

**Kotlin:** `MainActivity`; `bridge/ChannelHandler`; `service/MonitoringService` (owns the state machine); `sim/SimMonitor`; `alarm/CountdownManager`, `alarm/AlarmPlayer`; `state/ProtectionState`, `PinStore`, `EventLogStore` (Milestone 2), `SpikeLog` (temporary).

**Bridge (v1):** `requestPermissions`, `permissionStatus`, `openAppSettings`, `arm`, `disarm`/`stopAlarm`, `setPin`, `pinStatus`, `testAlarm`, `setCountdownSeconds`, `getStatus`, `getLog`, `clearLog`. Native state is authoritative; Flutter queries it on every launch and refresh.

``` text
DISARMED --arm--> ARMED --baseline SIM missing (stable 1.5 s)--> COUNTDOWN
   ^                ^                                              |
   |                +------- same SIM back (stable 2 s) -----------+
   |                                                               |
   |                                          deadline reached     v
   +------- correct PIN (from ARMED, COUNTDOWN or ALARMING) ---- ALARMING
                                                    (latched: SIM return does not stop it)
```

## 10. Permissions and Android platform constraints

Declared today: `READ_PHONE_STATE`, `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`. The public edition adds no SMS, location, camera, accessibility or device-admin permissions.

-   Foreground services must start from a visible activity (the Arm tap).
-   **Android 17 background-audio hardening:** playing audio, taking focus and changing volume from the background need a visible activity or a non-short foreground service; apps targeting API 37 also need while-in-use capability. Failures are silent. Verified on the target phone, including `adb shell cmd audio set-enable-hardening throw`. A service restarted by Android, or started from `BOOT_COMPLETED`, may lose audio rights; to be tested.
-   Users can dismiss foreground-service notifications on Android 14+.
-   A normal app cannot prevent force-stop, shutdown, uninstall or factory reset.
-   Reboot recovery is best-effort. OEM battery management differs; test other manufacturers.
-   Detection relies on a likely subscription disappearance, since there is no public tray-ejection event; validated on one device so far.

## 11. Distribution requirements (Google Play)

Verify each item against Google's current policy before release.

-   **Developer account:** a personal account created after 13 November 2023 must run a **closed test with at least 12 testers opted in continuously for 14 days** before applying for production access. Organization accounts are exempt. Plan about three weeks from first upload.
-   **Foreground service declaration:** declare each foreground service type on Play Console's App content page, with a description of the functionality, the user impact if it is not allowed to run, and a demo video. All types are subject to review, and `specialUse` is meant for limited scenarios. **Risk:** the SIM-monitoring service uses `specialUse`; write the declaration carefully and have a contingency if it is rejected.
-   **Privacy policy and Data safety form:** required even though the app collects nothing; the Phone permission must be justified in plain language.
-   **Target API level:** keep `targetSdk` at the level Play currently requires.
-   **Store listing:** no claims of guaranteed theft prevention; state the limitations and the dependence on the phone's own protections; no ads or tracking.
-   **Alarm sound:** bundled audio must be owned or redistributable.
-   **Signing and format:** Play App Signing and an Android App Bundle.
-   **Donations:** see FR-17.
-   **Developer verification:** Google is rolling out identity verification for developers of sideloaded apps; check how it affects installing the app outside Play.

## 12. Acceptance criteria

### Milestone 1 (passed on the target phone)

1.  Installs and opens. 2. PIN can be set and a sound used. 3. Arms while visible. 4. Service start confirmed. 5. Works after leaving the app and locking. 6. SIM removal detected. 7. Countdown runs without the Flutter screen. 8. Alarm starts at expiry. 9. Alarm continues with the activity closed. 10. Correct PIN stops it. 11. Wrong PIN does not. 12. Failures reported honestly (missing permissions; service not running after force-stop).

### Public release (to be met)

Everything in Milestone 1, plus: setup checklist (FR-15); multi-SIM (FR-16) verified on dual-SIM hardware; bundled sound with a picker; notification resilience; event log; reboot, battery and permission-revocation behaviour recorded and reported honestly; tested on at least two other phones from different manufacturers; Play declarations accepted; store listing and privacy policy complete.

## 13. Test plan

  Test                                   Status
  -------------------------------------- ---------------------------------------------------
  Arm, close, lock, remove SIM, alarm    Passed (including ~16 min, ~41 min and overnight idle)
  Wrong/correct PIN, lockout             Passed
  SIM back during countdown / alarm      Passed (cancel / latched)
  Airplane mode                          Passed (no false trigger)
  Permission revoked, force-stop         Passed (reported honestly)
  Android 17 hardening (`throw`)         Passed
  Reboot while armed                     Milestone 2
  Battery optimisation, OEM limits       Milestone 2 and 3 (other manufacturers)
  4-hour battery measurement             Milestone 2
  Dual-SIM, eSIM, SIM disabled in settings   Milestone 3
  Other phones and Android versions      Milestone 3
  Closed test (12 testers, 14 days)      Milestone 4

## 14. Delivery milestones

-   **Milestone 0 (done):** technical spike (`docs/MILESTONE_0.md`).
-   **Milestone 1 (done):** core alarm, stages 1A-1D (`docs/MILESTONE_1.md`).
-   **Milestone 2: Hardening.** Notification resilience and "Resume protection"; flashlight strobe (FR-14); gapless loop; event log; sound picker and bundled sound; setup checklist (FR-15); reboot, force-stop, battery and permission-revocation behaviour; 4-hour battery measurement; unit tests; optional biometric unlock (FR-13) last.
-   **Milestone 3: Compatibility and polish.** Multi-SIM and eSIM (FR-16); testing on other manufacturers and Android versions; accessibility; copy review; privacy policy text; decide on the donation link (FR-17).
-   **Milestone 4: Play release.** Developer account, store assets, foreground-service and permission declarations, closed test with 12 testers for 14 days, production access, launch.

## 15. Key risks

  Risk                                         Impact                              Mitigation
  -------------------------------------------- ----------------------------------- -----------------------------------------
  No reliable physical SIM-ejection event      Trigger is state-based              Validated on-device; document false cases
  Other phones behave differently              Detection or background limits      Test other manufacturers (Milestone 3)
  Play rejects the `specialUse` declaration    Cannot publish                      Careful declaration; contingency design
  Closed-test requirement                      About 3 weeks delay                 Recruit 12 testers early
  Dual-SIM phones unsupported                  Most users cannot arm               FR-16
  Owner does not set up the phone's own protections   App is easy to defeat        Setup checklist; honest store listing
  OEM battery management stops the service     Monitoring stops                    Report health honestly; guide settings
  Alarm silenced or interrupted                Weaker deterrent                    Volume defence; document limits
  Foreground notification dismissed            Misreading of status                Re-post on dismissal and app open
  Alarm loop gap                               Slightly weaker alarm               Investigate gapless playback
  Service restarted by Android loses audio     Silent alarm after restart/reboot   Test; document; consider alternatives
  Misleading claims in the store listing       Policy action                       Conservative wording
  Donation link violates Play rules            Policy action                       Check first; GitHub-only fallback
  PIN hash in plain app-private storage        Weaker if the device is compromised Consider Keystore wrapping

## 16. Decisions

**Resolved**

1.  SIM restored during countdown cancels and returns to Armed (same subscription, stable 2 s); in ALARMING the alarm is latched.
2.  Default countdown 10 s, range 5-60 s.
3.  After a PIN stop: Disarmed.
4.  PIN 4-8 digits, required for every disarm; lockout as in FR-06.
5.  Two editions: this public edition, and a personal edition for the owner's phone (separate project).
6.  The app relies on the phone's own power-off protection and on Google's theft protection, and guides the owner to enable them.

**Open**

1.  Personal or organization Play developer account?
2.  Donation link inside the app or outside it (FR-17)?
3.  Keystore wrapping of the PIN hash?
4.  Which alarm sounds to ship, and under what licence?

## 17. Definition of success

The public edition is successful if the core local sequence works reliably on a range of ordinary phones:

**Arm → close app → lock phone → remove SIM → countdown → loud alarm → unlock → enter PIN → stop alarm**

and if the app says honestly, in the app and in the store listing, what it can and cannot do. It is a best-effort deterrent that works alongside the phone's own protections, not an undefeatable anti-theft system.
