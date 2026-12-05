<div align="center">

# ·˚𓆉 ༘₊·  LIVEROO!  ·˚𓆉 ༘₊·

<i><b>An offline campus group Android app using Bluetooth</b></i>

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Offline first](https://img.shields.io/badge/offline-first-2E7D32)
![Unit tests](https://img.shields.io/badge/unit%20tests-181-informational)

**Group task management that works without internet or a server.**<br>
A group shares and tracks tasks by syncing phone to phone over Bluetooth.

<br>

<img src="docs/screenshots/groups-list.png" alt="Your groups list" width="200">&nbsp;
<img src="docs/screenshots/group-detail-leader.png" alt="Group detail seen by the leader" width="200">&nbsp;
<img src="docs/screenshots/task-detail-leader.png" alt="Task detail with status buttons" width="200">&nbsp;
<img src="docs/screenshots/sync-result.png" alt="Sync result after syncing with a groupmate" width="200">

<sub>Screens from the Liveroo prototype design. The built app may differ in small details.</sub>

</div>

> [!NOTE]
> **Status: feature-complete for our first presentation and pitch, not production-ready.** The core features work, but
> there are known bugs. The most important one: **rotating the screen interrupts Bluetooth syncing**
> (see [Known issues](#known-issues)).

Group 4 · CS312 final project · Android (Kotlin, Jetpack Compose, Room, Classic Bluetooth)

## Contents

- [Why Liveroo](#why-liveroo)
- [Key features](#key-features)
- [Screens](#screens)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Known issues](#known-issues)
- [Future improvements](#future-improvements)
- [Credits](#credits)

---

## Why Liveroo

**The problem.** Most task apps assume everyone has reliable internet and an account on a cloud service. That fails
where connectivity is poor or absent (a field trip, a campus event, a rural site) and for groups who don't want to sign
up or hand their data to a server.

**The idea.** Liveroo keeps every group's data **on the members' own phones**. When two groupmates are near each
other, they sync over Bluetooth and both phones end up with the same tasks. No server, no account, no internet.

**Objectives**

- Let a group create, assign and track tasks fully offline.
- Share a group's data between nearby phones over Bluetooth.
- Make phones that edited separately end up with the same result, with clear rules about who can change what.
- Keep a dropped connection from leaving a half-finished change.

---

## Key features

| Area | What the app does |
| --- | --- |
| **Groups** | Create a group, list your groups, view members and progress by status (To Do / In Progress / Done). |
| **Tasks** | The leader creates, edits, deletes and assigns tasks. A **My Tasks** tab lists everything assigned to you across all groups. |
| **Invitations** | The leader invites a nearby phone over Bluetooth; the invitee accepts or declines. |
| **Bluetooth sync** | Two phones exchange group data directly and merge it. A "Not yet synced" marker shows what hasn't reached anyone yet. |
| **Leadership transfer** | The leader hands the group to another member, who must be nearby and agree on their own phone. |
| **Leaving a group** | A member can leave. A leader must transfer leadership first. |
| **Offline first** | Everything is saved on the phone and works with no connection. |
| **Identity** | First launch asks for a display name; the phone generates a unique user ID. No sign-up. |
| **Appearance** | Dark mode switch in Settings (light by default). |

---

## Screens

> The images below come from the Liveroo **prototype design**. The coded app follows it closely, but some details
> (for example "Last synced" times) differ.

### Getting started

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/splash.png" alt="Splash screen" width="200"><br><sub><b>Splash</b></sub></td>
    <td align="center"><img src="docs/screenshots/permissions.png" alt="Nearby devices permission screen" width="200"><br><sub><b>Permissions</b><br>Why Bluetooth is needed</sub></td>
    <td align="center"><img src="docs/screenshots/name-setup.png" alt="Display name setup" width="200"><br><sub><b>Name setup</b><br>No account, just a name</sub></td>
  </tr>
</table>

### Groups and tasks

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/groups-list.png" alt="Your groups list" width="200"><br><sub><b>Your groups</b><br>Role and sync state per group</sub></td>
    <td align="center"><img src="docs/screenshots/group-detail-leader.png" alt="Group detail for the leader" width="200"><br><sub><b>Group detail</b><br>Tasks by status</sub></td>
    <td align="center"><img src="docs/screenshots/task-detail-leader.png" alt="Task detail" width="200"><br><sub><b>Task detail</b><br>Change status in one tap</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/edit-task.png" alt="Create or edit a task" width="200"><br><sub><b>Create / edit task</b><br>Leader only</sub></td>
    <td align="center"><img src="docs/screenshots/my-tasks.png" alt="My Tasks across all groups" width="200"><br><sub><b>My Tasks</b><br>Everything assigned to you</sub></td>
    <td align="center"><img src="docs/screenshots/members.png" alt="Members and their progress" width="200"><br><sub><b>Members</b><br>Progress per person</sub></td>
  </tr>
</table>

### Working together over Bluetooth

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/invite-members.png" alt="Leader inviting nearby phones" width="200"><br><sub><b>Invite members</b><br>Find nearby phones</sub></td>
    <td align="center"><img src="docs/screenshots/join-group.png" alt="Joining a group" width="200"><br><sub><b>Join a group</b><br>Invitee makes their phone visible</sub></td>
    <td align="center"><img src="docs/screenshots/transfer-leadership.png" alt="Choosing a new leader" width="200"><br><sub><b>Transfer leadership</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/sync.png" alt="Sync with a groupmate" width="200"><br><sub><b>Sync</b><br>What hasn't been shared yet</sub></td>
    <td align="center"><img src="docs/screenshots/transfer-failed.png" alt="Leadership transfer failed" width="200"><br><sub><b>Failed transfer</b><br>Nothing changes on either phone</sub></td>
    <td align="center"><img src="docs/screenshots/settings.png" alt="Settings" width="200"><br><sub><b>Settings</b><br>Name, Bluetooth, where data lives</sub></td>
  </tr>
</table>

---

## How it works

### A typical workflow

1. **Set up.** Open the app, allow "Nearby devices", turn Bluetooth on, and enter a display name.
2. **Create a group.** You become its leader. Add tasks and assign them to members.
3. **Invite people.** The leader opens *Invite members*; the other person opens *Join a group* and accepts.
4. **Work offline.** Everyone edits what they're allowed to. Changes are marked "Not yet synced".
5. **Sync.** Two groupmates open the **Sync** tab and tap **Start Sync**. One taps the other in the list, the other
   taps **Allow**. Both phones now show the same data.

### Who may do what

The repository layer checks these rules itself, from its own data, whatever a screen shows (`rules/Authorization.kt`).

| Role | Allowed |
| --- | --- |
| **Leader** | Create, edit, delete and assign tasks (only to active members); invite members; change any task's status; transfer leadership. |
| **Assigned member** | Change the status of their own task, nothing else. |
| **Other members** | Read the group; leave it. |

A leader can't leave without transferring leadership first. A leader who is the only member can **delete the group
from this phone only**; it stays on any other phone.

### Bluetooth sync, in plain words

Sync is **one-to-one**, one phone at a time. Nothing is applied until **both** phones confirm they received everything,
so a connection that drops before then changes nothing.

1. The phones swap a `Hello`: who they are, which groups they hold, and the protocol version.
2. Only groups that both phones hold, and where each side sees the other as an active member, are exchanged. A group
   the other person has left only gets a departure confirmation. Other groups are skipped, and the person is told to
   sync with the group leader first.
3. Each phone sends its data for those groups, then an `Ack`.
4. After both acks, each phone applies the merge in one database transaction and clears "Not yet synced" for groups
   both sides merged.

Invitations and leadership transfers use the same connection, with extra consent steps. The invited person stores the
group first, and the leader adds them as a member only after that confirmation, so a failed invite leaves no ghost
member. A leadership transfer is recorded only if the whole sync finishes.

### How edits merge

Each task is stored as separate "registers" (title and description, assignee, deletion, status), each with its own
version. They merge independently, so a rename on one phone and a status change on another both survive.

- Leader-only fields (title, description, assignee, deletion) count only if written by the leader of that period.
- **Deletion wins** over edits made at the same time.
- A status counts if written by the leader or the current assignee.
- Leaving a group unassigns your tasks on every phone.
- Each group keeps a chain of its leaders, so a phone that missed a handover can learn it from any groupmate.

Full design, reasoning and trade-offs: [`docs/MERGE_SPEC.md`](docs/MERGE_SPEC.md).

---

## Architecture

One Android module, `app` (package `com.group4.liveroo`), with a simple hand-written dependency container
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
| **UI** | Jetpack Compose, Material 3, Navigation Compose. 18 screens; bottom tabs for Groups / My Tasks / Sync. |
| **Data** | Room database `liveroo.db` (version 1): `groups`, `members`, `tasks`, `known_devices`. Display name and user ID in Preferences DataStore. Dark mode in its own SharedPreferences file, never synced. |
| **Rules** | `rules/` is pure Kotlin (no Android): permissions, task merging, leadership chain, invites, sync scope. This is what makes heavy JVM testing possible. |
| **Bluetooth** | `BluetoothController`: discovery, permission checks, RFCOMM connect/accept over **Classic Bluetooth** with one fixed app UUID. Accept times out after 120 s. |
| **Sync protocol** | `SyncManager` and `SyncProtocol`: JSON messages (kotlinx.serialization) with a 4-byte length prefix. Protocol version 2; phones on different versions refuse to sync ("Update Liveroo on both phones."). |

<details>
<summary><b>Tech stack and versions</b></summary>

Kotlin 2.0.21 · Jetpack Compose (BOM 2024.12.01) · Material 3 · Navigation Compose 2.8.5 · Room 2.6.1 (KSP) ·
Preferences DataStore 1.1.1 · kotlinx.serialization 1.7.3 · Android Gradle Plugin 8.7.3 · Gradle 8.9 · Java 17.
Tests: JUnit 4, Robolectric, kotlinx-coroutines-test.

Android: `minSdk` 26 (Android 8.0), `targetSdk` / `compileSdk` 35.

</details>

---

## Getting started

### Requirements

- Android Studio with JDK 17 or newer.
- **Two real Android phones** (Android 8.0 / API 26 or newer). The emulator can't do Bluetooth discovery or RFCOMM, so
  syncing can't be shown on it.

### Install and run

1. In Android Studio, choose **File → Open** and select the `Liveroo` folder (the one with `settings.gradle.kts`).
2. Let Gradle sync.
3. Run the `app` configuration on each phone.

> [!TIP]
> The repo has `gradle/wrapper/gradle-wrapper.properties` (Gradle 8.9) but **no `gradlew` script or wrapper JAR**.
> Android Studio handles this itself. To build from a terminal, install Gradle 8.9 and run `gradle wrapper` once.

### Run the tests

```
gradle testDebugUnitTest
```

The first run downloads Robolectric's Android jar.

### Permissions

On Android 12+ the app asks for **Nearby devices** (`BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`). On
Android 11 and lower it asks for location, which Android requires for Bluetooth discovery. App data is not backed up
(`allowBackup="false"`).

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
docs/                                   Merge and sync design (MERGE_SPEC.md), README screenshots
licenses/                               Font licences
```

**Docs:** [`docs/MERGE_SPEC.md`](docs/MERGE_SPEC.md) is the one design document in the repo. It explains how merging
and syncing work and why, and the code comments point to its sections. Everything else about the project is in this
README.

---

## Testing

**Automated tests.** The source has **181 unit tests**. They run on the JVM with Robolectric, no phone needed, and
include:

- whole-conversation tests between simulated phones, each with its own database, connected through in-memory or
  loopback streams instead of Bluetooth;
- randomized scenarios where several phones edit, hand over leadership, leave, return and sync in random order, and
  must end up identical;
- tests for permissions, merge rules, invitations, leadership transfer and the message format.

### Real-device testing

Automated tests can't cover real Bluetooth, so this is tracked by hand.

| Area | Status |
| --- | --- |
| Install and launch on two phones | **Passed** (2026-11-24) |
| Group features between two phones | **Passed** at a basic level (2026-11-24) |
| Third phone | Not tested |
| Connection interruptions | Not tested |
| Reconnecting after a failure | Not tested |
| Syncing after time offline | Not tested |
| Android 10–11 vs 12+ | Not tested |

The first round was reported by the team; phone models and the exact flows tried weren't recorded, so it counts as
"the basics work", not proof that every flow works on hardware.

<details>
<summary><b>Next test to run: interruptions, on two phones</b></summary>

The exchange itself is too quick to interrupt by timing, so use the moments the app waits for a person. Before each
test, make an unsynced change on **both** phones (for example a new task on the leader and a status change on the
member).

1. **Sync prompt held open.** Phone A taps Start Sync and picks Phone B. Leave B's "Allow?" prompt open, turn
   Bluetooth off on A, then answer the prompt on B.
2. **Invitation held open.** Leave the invited phone's "You're invited" prompt open, break the link from the leader's
   side, then tap Join.
3. **Handover held open.** Leave "wants to make you the leader" open, break the link, then tap Become leader.

**Passes if:** neither phone shows a half-done result (no new members, no changed leader, no unconfirmed merges, and
"Not yet synced" still shows on both); a failed invite leaves no ghost member; both phones agree on the leader; and
turning Bluetooth back on and tapping **Try again** finishes normally with the same tasks on both phones.

After that: sync after time offline (a rename on the leader and a status change on the member for the same task
should both survive), then a third phone, then a second Android version.

</details>

---

## Known issues

### Confirmed bugs

| # | Issue | Details |
| --- | --- | --- |
| 1 | **Rotating the screen interrupts Bluetooth syncing.** The sync is cancelled and has to be started again. | `MainActivity` doesn't lock orientation or handle the configuration change, so rotation recreates the screen; the Sync screen's cleanup then stops discovery, closes the socket and cancels the sync. Invite and Join use the same pattern and are likely affected (not tested). |
| 2 | **No automatic retry.** After a failure the user must tap *Try again*. | `TODO(T8)` in `SyncManager.kt`. |
| 3 | **No read timeouts.** A phone can wait forever if the other goes silent. | `Wire.receive` blocks with no timeout; only listen/accept has one (120 s). |
| 4 | **A changed display name isn't sent to groupmates**, even though Settings says it will be. | `TODO` P10 in `SettingsScreen.kt`. |
| 5 | **Join screen after a declined invite** shows "Ready to join" but is no longer listening. | Found in the code, not tested on a device. |
| 6 | **Android 10–11 discovery needs the system Location switch on**, and the app doesn't warn about it. | No check in the code; not tested on those versions. |

<details>
<summary><b>Accepted limitations (by design, for now)</b></summary>

- **Not secure against a malicious phone.** Identities are self-declared and nothing is cryptographically checked.
- **Phone clocks matter.** Versions use each phone's clock; a wrong clock can win or lose a tie within one leader's
  period.
- **No atomic commit over Bluetooth.** If the very last message of a sync, handover or invite is lost, one phone may
  have applied it and the other not, until the next sync.
- **Competing leadership handovers** can briefly create two leaders; every phone then settles on the earlier one. Work
  done under the losing branch is discarded on other phones.
- **A late edit from a former leader** that arrives after a phone learned of the handover can be refused.
- **Members' own details (names, removal) aren't checked per author.**
- **Reassigning A → B → A** while A's status update is still travelling can lose that update.
- **"Not yet synced"** clears after the first confirmed groupmate, not per person.
- **Leaving needs a phone that knows you.** Until a groupmate confirms your departure, the group is read-only on your
  phone.
- **Deleting a group is local only.** There is no delete-for-everyone.
- **Both phones must run the same protocol version.**
- **No cloud backup.** Everything lives on the phones, so sync often.

Reasoning for each: [`docs/MERGE_SPEC.md`](docs/MERGE_SPEC.md).

</details>

**Not yet checked:** whether the release build still builds and what lint reports (release builds currently have
minification off, `isMinifyEnabled = false`), and behaviour on hardware beyond the first two-phone round.

---

## Future improvements

Ideas and open items, not commitments.

- Fix the rotation bug, for example by running the Bluetooth session outside the screen's lifecycle (`AppContainer`
  already has an app-level scope meant for this) or by handling the configuration change.
- Add read timeouts and automatic retry with backoff (T8).
- Choose between secure and insecure RFCOMM to control the pairing-code dialog (`TODO(T15)`).
- Send display-name changes in the next sync (P10).
- Finish real-device testing: third phone, interruptions, reconnection, offline sync, Android 10–11 vs 12+.
- Authenticate phones and members (currently out of scope).

---

## Credits

**Fonts** from Google Fonts: `luckiest_guy.ttf` (Apache License 2.0), `comfortaa_variable.ttf` and the Nunito fonts
(SIL Open Font License 1.1). Licences are in `licenses/`.

<div align="center">

### 🐢 Contributors

**Cruzat, Angelyn A.**<br>
**Dichoso, Coleen B.**<br>
**Larga, Erika Ysobelle U.**

<br>

<img src="docs/turtle.svg" alt="Walking turtle" width="600">

</div>
