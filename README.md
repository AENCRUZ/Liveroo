<div align="center">

# ·˚𓆉 ༘₊·  LIVEROO!  ·˚𓆉 ༘₊· 
<i> <b> An offline campus group Android app using Bluetooth. </b></i> 

</div>

**Group task management that works without internet or a server.** Liveroo is an Android app where a group shares and
tracks tasks by syncing phone to phone over Bluetooth.

Group 4 · CS312 final project · Android (Kotlin, Jetpack Compose, Room, Classic Bluetooth)

---

## Overview

### The problem

Most task and project apps assume everyone has a reliable internet connection and an account on a cloud service. That
fails in places where connectivity is poor or absent (a field trip, a campus event, a rural site) and for groups who
don't want to set up accounts or hand their data to a server.

### The idea

Liveroo keeps every group's data **on the members' own phones**. When two groupmates are near each other, they sync
over Bluetooth and both phones end up with the same tasks. There is no server, no account and no internet requirement.

### Objectives

- Let a group create, assign and track tasks fully offline.
- Share a group's data between nearby phones over Bluetooth.
- Make phones that edited independently converge on the same result, with clear rules about who can change what.
- Keep a dropped connection from leaving a half-finished change.

---

## Key features

All of the following are implemented in the code.

| Area | What the app does |
| --- | --- |
| **Groups** | Create a group, list your groups, view members and per-status progress (To Do / In Progress / Done). |
| **Tasks** | The leader creates, edits, deletes and assigns tasks. Status is To Do, In Progress or Done. A **My Tasks** tab lists everything assigned to you across all groups. |
| **Invitations** | The leader invites a nearby phone over Bluetooth. The invitee sees the invite and accepts or declines. |
| **Bluetooth sync** | Two phones exchange group data directly (one phone at a time) and merge it. A "Not yet synced" indicator shows what hasn't reached anyone yet. |
| **Leadership transfer** | The leader hands the group to another member. The new leader must be nearby and agree on their own phone. |
| **Leaving a group** | A member can leave. A leader must transfer leadership first. |
| **Offline first** | Everything is saved locally and works with no connection. |
| **Identity** | First launch asks for a display name; the app generates a unique user ID on the phone. No sign-up. |
| **Appearance** | In-app dark mode switch in Settings (light by default). |

---

## How it works

### A typical workflow

1. **Set up** – Open the app, grant the Bluetooth ("Nearby devices") permission, make sure Bluetooth is on, and enter a
   display name.
2. **Create a group** – You become its leader. Add tasks and assign them to members.
3. **Invite people** – Leader opens *Invite members*; the other person opens *Join a group* and accepts.
4. **Work offline** – Everyone edits what they are allowed to edit. Changes are marked "Not yet synced".
5. **Sync** – Two groupmates open the **Sync** tab and tap **Start Sync**. One taps the other in the list, the other
   taps **Allow**. Both phones then show the same data.

### Who may do what

The repository layer checks these rules itself, from its own data, regardless of what a screen shows

| Role | Allowed |
| --- | --- |
| **Leader** | Create, edit, delete and assign tasks (only to active members); invite members; change the status of any task; transfer leadership. |
| **Assigned member** | Change the status of their own task, and nothing else. |
| **Other members** | Read the group; leave it. |

Other rules: a leader cannot leave without transferring leadership first. A leader who is the only member can **delete
the group from this phone only**, which does not delete it on any other phone.

### Bluetooth sync, in plain words

Sync is **one-to-one**: one phone at a time. Nothing is applied until **both** phones have confirmed they received
everything, so a dropped connection before that point changes nothing.

1. The phones swap a `Hello` (who they are, which groups they hold, the app's protocol version).
2. Only groups both phones hold, and where each side's own data shows the other as an active member, are exchanged. A
   group where the other person has already left only gets a departure confirmation. Other groups are skipped and the
   skipped person is told to sync with the group leader first.
3. Each phone sends its data for those groups, then an `Ack`.
4. After both acks, each phone applies the merge in one database transaction and clears "Not yet synced" for groups both
   sides merged.

Invitations and leadership transfers use the same connection, with extra consent steps. The invited person stores the
group first and the leader adds them as a member only after that confirmation, so a failed invite leaves no ghost
member. A leadership transfer is recorded only if the whole sync finishes.

### How edits merge

Each task is stored as separate "registers" (title and description, assignee, deletion, status), each with its own
version. They merge independently, so a rename on one phone and a status change on another both survive.

- Leader-only fields (title, description, assignee, deletion) count only if written by the leader of that period.
- **Deletion wins** over concurrent edits.
- A status counts if written by the leader or the current assignee.
- Leaving a group unassigns your tasks on every phone.
- Each group keeps a chain of its leaders so phones that missed a handover can learn it from any groupmate.

The full design, reasoning and accepted trade-offs are in [`docs/MERGE_SPEC.md`](docs/MERGE_SPEC.md).

---

## Architecture

Single Android module, `app`, package `com.group4.liveroo`, with a simple manual dependency container
(`AppContainer` in `LiverooApp.kt`).

```
UI (Jetpack Compose screens)
        │
LiverooRepository ── enforces permissions, merges incoming data
   │        │                │
 rules/   Room database    sync/ + bluetooth/
 (pure     (local SQLite)   (message protocol + RFCOMM sockets)
 Kotlin)
```

| Layer | Details |
| --- | --- |
| **UI** | Jetpack Compose, Material 3, Navigation Compose. 18 screens, bottom tabs for Groups / My Tasks / Sync. |
| **Data** | Room database `liveroo.db` (version 1) with tables `groups`, `members`, `tasks`, `known_devices`. Identity (display name and generated user ID) is in Preferences DataStore. The dark-mode choice is in its own SharedPreferences file and is never synced. |
| **Rules** | `rules/` holds pure Kotlin (no Android) logic for permissions, task merging, the leadership chain, invites and sync scope. This is what makes the heavy JVM testing possible. |
| **Bluetooth** | `BluetoothController`: discovery, permission checks, and RFCOMM connect/accept over **Classic Bluetooth** using one fixed app UUID. The accept step times out after 120 s. |
| **Sync protocol** | `SyncManager` and `SyncProtocol`: JSON messages (kotlinx.serialization), each with a 4-byte length prefix. Protocol version is 2; phones on different versions refuse to sync ("Update Liveroo on both phones."). |

### Technologies

Kotlin 2.0.21 · Jetpack Compose (BOM 2024.12.01) · Material 3 · Navigation Compose 2.8.5 · Room 2.6.1 (KSP) ·
Preferences DataStore 1.1.1 · kotlinx.serialization 1.7.3 · Android Gradle Plugin 8.7.3 · Gradle 8.9 · Java 17.
Tests: JUnit 4, Robolectric, kotlinx-coroutines-test.

Android: `minSdk` 26 (Android 8.0), `targetSdk`/`compileSdk` 35.

---

## Mobile computing principles

The main mobile computing ideas Liveroo is built on, and where each one lives in the code. Paths are relative to
`app/src/main/java/com/group4/liveroo/`.

| Principle | How Liveroo applies it | Where in the code |
| --- | --- | --- |
| **Offline-first / local data** | Every group, member and task is saved on the phone in a Room (SQLite) database, so the app works fully with no internet. Identity is a UUID generated on the phone, with no account or server. | [`data/local/LiverooDatabase.kt`](app/src/main/java/com/group4/liveroo/data/local/LiverooDatabase.kt), [`data/local/Entities.kt`](app/src/main/java/com/group4/liveroo/data/local/Entities.kt), [`data/prefs/IdentityStore.kt`](app/src/main/java/com/group4/liveroo/data/prefs/IdentityStore.kt) (`ensureId`) |
| **Peer-to-peer ad hoc networking** | Phones discover each other and connect directly over Classic Bluetooth RFCOMM, with no router, server or mobile data. | [`bluetooth/BluetoothController.kt`](app/src/main/java/com/group4/liveroo/bluetooth/BluetoothController.kt) (`startDiscovery`, `connect`, `acceptOne`) |
| **Opportunistic sync and eventual consistency** | Changes are made offline and marked "Not yet synced" (`dirty`). When two groupmates meet, they swap data, and each task's fields (registers) merge independently with versions, so every phone ends up with the same result. | [`sync/SyncManager.kt`](app/src/main/java/com/group4/liveroo/sync/SyncManager.kt) (`initiateSync`, `respond`), [`rules/TaskRules.kt`](app/src/main/java/com/group4/liveroo/rules/TaskRules.kt) (`mergeTask`), [`data/model/Registers.kt`](app/src/main/java/com/group4/liveroo/data/model/Registers.kt), [`data/LiverooRepository.kt`](app/src/main/java/com/group4/liveroo/data/LiverooRepository.kt) (`merge`, `markClean`) |
| **Handling intermittent connectivity** | Nothing is applied until both phones have sent an `Ack`, and the merge is written in one database transaction, so a dropped connection changes nothing. The two phones must also run the same protocol version. | [`sync/SyncManager.kt`](app/src/main/java/com/group4/liveroo/sync/SyncManager.kt) (Hello → Data → Ack → commit), [`data/LiverooRepository.kt`](app/src/main/java/com/group4/liveroo/data/LiverooRepository.kt) (`commitSync`, `withTransaction`), [`sync/SyncProtocol.kt`](app/src/main/java/com/group4/liveroo/sync/SyncProtocol.kt) (`Wire`, `PROTOCOL_VERSION`) |
| **Consent, access control and privacy** | A sync only happens when the other person accepts the "wants to sync" request. The repository checks roles itself (leader / assigned member / member) on every write and every incoming merge. Data stays on the phones (`allowBackup="false"`), and the Bluetooth link uses secure (paired) RFCOMM. | [`rules/Authorization.kt`](app/src/main/java/com/group4/liveroo/rules/Authorization.kt) (`Authz`), [`rules/SyncScope.kt`](app/src/main/java/com/group4/liveroo/rules/SyncScope.kt), [`rules/LeadershipChain.kt`](app/src/main/java/com/group4/liveroo/rules/LeadershipChain.kt), [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml) |
| **Runtime permissions and device context** | Asks for Nearby devices (Android 12+) or location (Android 11 and lower), offers to turn Bluetooth on, and requests visibility only when needed. | [`ui/screens/BluetoothScreens.kt`](app/src/main/java/com/group4/liveroo/ui/screens/BluetoothScreens.kt) (`rememberLauncherForActivityResult`, `ACTION_REQUEST_ENABLE`, `ACTION_REQUEST_DISCOVERABLE`), [`bluetooth/BluetoothController.kt`](app/src/main/java/com/group4/liveroo/bluetooth/BluetoothController.kt) (`BtPermissions`) |
| **Battery and resource awareness** | Discovery runs only after the user taps Start Sync, stops before connecting, and stops when the screen closes. Listening for a connection times out after 120 s. Bluetooth work runs off the main thread. | [`bluetooth/BluetoothController.kt`](app/src/main/java/com/group4/liveroo/bluetooth/BluetoothController.kt) (`stopDiscovery`, `cancelDiscovery` in `connect`, `acceptOne(timeoutMs = 120_000)`, `Dispatchers.IO`), [`ui/screens/BluetoothScreens.kt`](app/src/main/java/com/group4/liveroo/ui/screens/BluetoothScreens.kt) (`DisposableEffect` cleanup) |

---

## Getting started

### Requirements

- Android Studio with JDK 17 or newer.
- **Two real Android phones** (Android 8.0 / API 26 or newer). The emulator cannot do Bluetooth discovery or RFCOMM, so
  syncing can't be demonstrated on it.

### Install and run

1. In Android Studio choose **File → Open** and select the `Liveroo` folder (the one containing `settings.gradle.kts`).
2. Let Gradle sync.
3. Run the `app` configuration on each phone.

The repository contains `gradle/wrapper/gradle-wrapper.properties` (Gradle 8.9) but **no `gradlew` script or wrapper
JAR**. Android Studio handles this itself. From a terminal, install Gradle 8.9 and run `gradle wrapper` once to
generate one.

### Run the tests

```
gradle testDebugUnitTest
```

> These commands are standard Gradle tasks, but they were **not executed while writing this README** (no Gradle
> installation was available in the environment used). The first test run downloads Robolectric's Android jar.

### Permissions

On Android 12+ the app asks for **Nearby devices** (`BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`). On
Android 11 and lower it asks for location permission, which Android requires for Bluetooth discovery. The app does not
back up its data (`allowBackup="false"`).

---

## Project structure

```
app/src/main/java/com/group4/liveroo/
├── LiverooApp.kt, MainActivity.kt      App entry point and dependency container
├── ui/
│   ├── theme/                          Colours, type, dimensions, light/dark theme
│   ├── components/                     Shared widgets, floating tab bar, refusal messages
│   ├── screens/                        Onboarding, Group, Task, Bluetooth (sync/invite/join), Settings
│   └── nav/                            Routes and NavHost
├── data/
│   ├── LiverooRepository.kt            All reads and writes; permission checks; merging
│   ├── Materialize.kt                  Builds task rows from registers
│   ├── local/                          Room entities, DAOs, database
│   ├── model/                          Task registers, versions, leadership chain
│   └── prefs/                          Display name + generated user ID
├── rules/                              Pure rules: permissions, merge, leadership, invites, sync scope
├── bluetooth/                          Permissions, discovery, RFCOMM connect/accept
└── sync/                               Message protocol, sync / invite / handover handshakes
app/src/test/                           JVM unit tests (181 @Test methods)
docs/                                   Merge spec, real-device test log, redesign handoff notes
licenses/                               Font licences
```

Documents in `docs/`: [`MERGE_SPEC.md`](docs/MERGE_SPEC.md) (merge and sync design),
[`REAL_DEVICE_TESTING.md`](docs/REAL_DEVICE_TESTING.md) (hardware test status),
[`REDESIGN_HANDOFF.md`](docs/REDESIGN_HANDOFF.md) and [`REDESIGN_ADDENDUM_01.md`](docs/REDESIGN_ADDENDUM_01.md) (UI
redesign notes).

---

## Testing

**Automated tests.** The source contains **181 unit tests** (counted from `@Test` annotations; not re-run when this README
was written). They run on the JVM with Robolectric, no phone needed, and include:

- whole-conversation tests between simulated phones, each with its own database, connected over in-memory or loopback
  streams instead of Bluetooth;
- randomized scenarios where several phones edit, hand over leadership, leave, return and sync in random order and must
  end up identical;
- tests for permissions, merge rules, invitations, leadership transfer and the message format.

**Real devices.** Automated tests cannot cover real Bluetooth. According to
[`docs/REAL_DEVICE_TESTING.md`](docs/REAL_DEVICE_TESTING.md), a first round on two phones (reported by the project
owner on 2026-11-24) found that install, launch and basic group functionality worked. Phone models and which flows
were exercised were **not recorded**. The following have **not been tested** on hardware: a third phone, connection
interruptions, reconnection after failure, syncing after being offline, and different Android versions.

---

## Known issues

### Confirmed bugs

| # | Issue | Evidence |
| --- | --- | --- |
| 1 | **Rotating the device screen interrupts Bluetooth syncing.** The sync is cancelled and the user has to start again. | Reported by the team as an unresolved bug, and consistent with the code: `MainActivity` has no orientation lock or `configChanges` handling, so rotation recreates the activity. The Sync screen's cleanup (`DisposableEffect` in `BluetoothScreens.kt`) then stops discovery, closes the listening socket and cancels the running sync jobs, and the screen state is held in `remember` rather than saved. The Invite and Join screens use the same cleanup pattern, so they are likely affected too; this has **not been tested**. We did not reproduce this while writing the README. |
| 2 | **No automatic retry.** After a failure the user must tap Try again. | `TODO(T8)` in `SyncManager.kt`; "Try again" buttons in the Bluetooth screens. |
| 3 | **No read timeouts.** A phone waiting for a reply can wait indefinitely if the other phone goes silent. | `Wire.receive` blocks on the socket with no timeout. Only the listen/accept step has one (120 s). |
| 4 | **Changed display name is not sent to groupmates.** Settings says "A new name reaches groupmates on your next sync", but it does not yet. | `TODO` marked P10 in `SettingsScreen.kt`. |
| 5 | **Join screen after a declined invite** shows "Ready to join" again, but the phone is no longer listening. | Code path in `JoinScreen`: the declined outcome sets the waiting state without listening again. Read from code, not tested on a device. |
| 6 | **Android 10–11 discovery needs the system Location switch on**, and the app does not check or warn. | Documented in the previous README and `docs/REAL_DEVICE_TESTING.md`; no check found in the code. Not tested on those versions. |

### Accepted limitations (by design, so far)

- **Not secure against a malicious phone.** Identities are self-asserted and nothing is cryptographically authenticated.
- **Phone clocks matter.** Versions use each phone's clock; a wrong clock can win or lose a tie within one leader's
  period.
- **No atomic commit over Bluetooth.** If the very last message of a sync, handover or invitation is lost, one phone may
  have applied it and the other not until the next sync.
- **Competing leadership handovers** can briefly produce two leaders; every phone then settles on one by earlier
  timestamp. Work done under the losing branch is discarded on other phones.
- **A late edit from a former leader** that arrives after a phone learned of the handover can be refused.
- **Group members' own details (names, removal) are not authenticated** per author.
- **Reassigning A → B → A** while A's status update is in flight can lose that update.
- **"Not yet synced"** is cleared after the first confirmed groupmate, not per person.
- **Leaving needs a phone that knows you.** Until a groupmate confirms your departure, the group stays read-only on your
  phone.
- **Deleting a group is local only.** There is no delete-for-everyone.
- **Both phones must run the same protocol version.**
- **No cloud backup.** Everything lives on the phones, so sync often.

Details and reasoning for these are in [`docs/MERGE_SPEC.md`](docs/MERGE_SPEC.md).

### Not yet verified

- Whether the release build still builds and what lint reports. The previous README stated an unsigned release build
  works and listed lint results, but this could not be re-checked. Note that release builds currently have
  minification turned off (`isMinifyEnabled = false`).
- Behaviour on real hardware beyond the basic two-phone round described above.

---

## Future improvements

These are ideas and open items, not commitments or implemented features.

- Fix the screen-rotation bug (for example by running the Bluetooth session independent of the screen lifecycle, or
  handling the configuration change). `AppContainer` already has an app-level scope intended for this.
- Add read timeouts and automatic retry with backoff (T8).
- Choose between secure and insecure RFCOMM to control the pairing-code dialog (`TODO(T15)`).
- Send display-name changes in the next sync (P10).
- Complete real-device testing: third phone, interruptions, reconnection, offline sync, Android 10–11 versus 12+.
- Authentication of phones and members (currently out of scope).

---

## Fonts

`res/font/luckiest_guy.ttf` (Apache License 2.0), `res/font/comfortaa_variable.ttf` (SIL Open Font License 1.1) and the
Nunito fonts (SIL Open Font License) come from Google Fonts. Licences are in `licenses/`.

---

<div align="center">

### 🐢 Contributors

**Cruzat, Angelyn A.**<br>
**Dichoso, Coleen B.**<br>
**Larga, Erika Ysobelle U.**

</div>

<div align="center">
  <img src="docs/turtle.svg" alt="Walking turtle" width="600">
</div>
