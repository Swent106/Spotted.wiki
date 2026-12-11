# Spotted 🐾

**Spotted helps people find lost pets by mobilizing their neighborhood.** An owner publishes an
alert with the pet's profile and last-known location; nearby users see it and report sightings,
so the owner knows where to search. An NFC tag on the collar lets anyone who finds the pet reach
its owner.

## The problem
When a pet goes missing, owners rely on posters and social media posts that reach the wrong
people. The people who could actually help, those nearby right now, rarely find out in time.

## Who it's for
- **Pet owners** who lose a pet and need help quickly
- **Neighbors and passersby** who see a lost animal and want to help its owner
- **Finders** who hold a lost pet and want to reach its owner

## Epics
| Epic | Goal | Status |
|---|---|---|
| E1 · Find my lost pet | Alerts, sightings, map, likely area, offline use | ✅ Complete in the M3 APK |
| E2 · Trust & community | Notifications, sharing, trust between users | ✅ Mostly done in the M3 APK (block/report screens to come) |
| E3 · Pet identity (NFC) | Link and scan pet tags | ✅ Complete in the M2 APK |
| E4 · Account & pets | Sign-in, profile, pets | ✅ Complete in the M2 APK |
| E5 · Animal insights | Learn about lost animals from the data the community collects ([privacy approach](Data-Sharing-Privacy)) | 🚧 In progress: data collected in M3 |

## Main features
| Feature | Epic | Status |
|---|---|---|
| Google sign-in and onboarding (profile, home area, pets) | E4 | ✅ Done (S1) |
| Report a missing pet (one open alert per pet) | E1 | ✅ Done (S1, S5) |
| Lost pets near you on Home and on the Map, with distance | E1 | ✅ Done (S2, S3) |
| Report a sighting: GPS position, time, photo | E1 | ✅ Done (S2) |
| Sighting photo checked on the phone: animal detected, species pre-filled | E1 | ✅ Done (S4) |
| Impossible sightings refused (in the app and in the Firestore rules) | E2 | ✅ Done (S4) |
| Direction the pet went, with the phone's compass | E1 | ✅ Done (S4, S5) |
| My alert: sightings on a map and in a list, confirm or dismiss | E1 | ✅ Done (S3, S4) |
| Likely area where the pet is | E1 | ✅ Done (S3) |
| Close an alert; see my closed alerts | E1 | ✅ Done (S3) |
| Last alerts near me available offline | E1 | ✅ Done (S4) |
| Edit or delete a pet (with confirmation) | E4 | ✅ Done (S5) |
| Delete my account (with confirmation) | E4 | ✅ Done (S5) |
| Dark theme | – | ✅ Done (S4) |
| Notifications screen; Android notification when a sighting arrives | E2 | ✅ Done (S5) |
| Link an NFC tag to a pet and choose the contacts it shows | E3 | ✅ Done (S4, S5) |
| Scan a pet's NFC tag | E3 | ✅ Done (S5) |
| Notification when a pet is lost near my home | E2 | ✅ Done (S5) |
| Share a link that opens an alert | E2 | ✅ Done (S5) |
| Shared alert links open in the app, on the alert | E2 | ✅ Done (S7) |
| Richer pet profile: age, sex, size, several photos | E5 | ✅ Done (S7, S8, S9) |
| Details of the loss ("what happened" step) and optional sighting details | E5 | ✅ Done (S7, S9) |
| Place a sighting on a map; camera or gallery photo | E1 | ✅ Done (S9) |
| Likely area drawn on the map, with nearby place names (OpenStreetMap) | E1 | ✅ Done (S8, S9) |
| Tap a pin on the Map to see the pet; alert detail opens on its map | E1 | ✅ Done (S8, S9) |
| Community vote on false sightings; the owner can restore a hidden one | E2 | ✅ Done (S7, S8) |
| Trust badge on sightings (confirmed and false sightings counted) | E2 | ✅ Done (S6, S7) |
| Pet found: where and how, next steps, full-screen "pet is home" | E1 | ✅ Done (S7, S8, S9) |
| Thank the helpers who found the pet | E2 | ✅ Done (S7, S9) |
| My sightings, with what became of each | E1 | ✅ Done (S8, S9) |
| Settings: theme, notification preferences, sign out, delete account | E4 | ✅ Done (S7, S8, S9) |
| Optional phone number on the profile, shown on NFC tags | E3 | ✅ Done (S9) |
| Works offline: publish and close alerts, send sightings later, banner with pending changes | E1 | ✅ Done (S7, S8, S9) |
| New look: new colours, night map, labelled tab bar, default avatars | – | ✅ Done (S8, S9) |
| Block or report a user | E2 | 🚧 Logic done (S7, S9), screens to come |
| Pet sitting, tip wallet on the profile | – | 🔍 Still studying whether to do it |

## M3 deliverables
- 🎨 **Figma (page "M3"):** [link](https://www.figma.com/design/Bb3hpy0YXe1jnjbBdt3Puk/Spotted-%E2%80%94-App-Screens?node-id=0-1)
- 🏗️ **Architecture diagram (M3):** [Full Diagram.svg](https://github.com/Swent106/Spotted/blob/main/docs/architecture/Full%20Diagram.svg)
  · source: [`docs/architecture/architecture.excalidraw`](https://github.com/Swent106/Spotted/blob/main/docs/architecture/architecture.excalidraw)
- 📱 **M3 APK:** [release v1.0-m3](https://github.com/Swent106/Spotted/releases/tag/v1.0-m3)
  → download **spotted-v1.0-m3.apk**
- ✅ **CI and code quality:** [GitHub Actions](https://github.com/Swent106/Spotted/actions/workflows/ci.yml)
  · [SonarCloud](https://sonarcloud.io/project/overview?id=Swent106_Spotted)
- 🧪 **End-to-end tests:** `MainUserFlowTest`, `OwnerFlowTest`, `CommunityFlowTest` (new) and
  `TagScanFlowTest` (new), in `app/src/androidTest/java/com/android/spotted/e2e/`;
  the [README](https://github.com/Swent106/Spotted#testing) lists the flow each one covers
- 📶 **Offline mode:** [offline guide](https://github.com/Swent106/Spotted/blob/main/docs/offline.md),
  what works offline and what is greyed out
- 💬 **User feedback:** [issue #660](https://github.com/Swent106/Spotted/issues/660), see below
- 📋 **Scrum board (Product and Sprint Backlogs):** [GitHub Project](https://github.com/orgs/Swent106/projects/1/views/1)

### User feedback on the M3 APK
Two students outside the team used the M3 APK and told us what they thought
([#660](https://github.com/Swent106/Spotted/issues/660)).

**What they liked**
- The app is easy to use and the screens are intuitive and "light", not crowded with small buttons.
- The navigation: what is in the bottom bar and what is in the top bar.
- Impossible sightings are refused: one tester reported two sightings far apart, on purpose, and
  the app refused the second.
- The history of sightings, to judge whether a pet seen nearby could really be there.

**What to improve**
- Both found that reporting an alert or a sighting shows too many detail labels at once. In S10 we
  will move them into a dropdown where you type and see the matching options.

## M2 deliverables
- 🎨 **Figma (page "M2"):** [link](https://www.figma.com/design/Bb3hpy0YXe1jnjbBdt3Puk/Spotted---M2?node-id=0-1&t=actjAAXUMMDXUCqN-1)
  · [clickable prototype](https://www.figma.com/proto/Bb3hpy0YXe1jnjbBdt3Puk/Spotted---M1?node-id=2-2&starting-point-node-id=2-2)
  → every screen has a link to its user story above it; dark mode is in section 5
- 🏗️ **Architecture diagram (M2):** [architecture-m2.excalidraw](https://www.figma.com/design/1WKFAPX1GLXsG4djYAWcng/architecture-diagram?node-id=0-1&t=Oo6uuM6lmpeR2JDd-1)
  · source in the repo: `docs/architecture/`
- 📱 **M2 APK:** [GitHub Actions run](https://github.com/Swent106/Spotted/actions/runs/43368962798) 
  → download **spotted-apk** from the run's **Artifacts** section
- ✅ **CI and code quality:** [GitHub Actions](https://github.com/Swent106/Spotted/actions/workflows/ci.yml)
  · [SonarCloud](https://sonarcloud.io/project/overview?id=Swent106_Spotted)
- 🧪 **End-to-end tests:** `MainUserFlowTest` (passerby side) and `OwnerFlowTest` (owner side),
  in `app/src/androidTest/java/com/android/spotted/e2e/`
- 📋 **Scrum board (Product and Sprint Backlogs):** [GitHub Project](https://github.com/orgs/Swent106/projects/1/views/1)

## M1 deliverables
- 🎨 **Figma (version "M1"):** [link](https://www.figma.com/design/Bb3hpy0YXe1jnjbBdt3Puk/Spotted-%E2%80%94-App-Screens?node-id=0-1&m=dev)
- 🏗️ **Architecture diagram:** [Architecture](https://www.figma.com/design/tvUU1ohDCfMZ88Mc32HG7s/Architecture-Diagram?node-id=0-1&p=f&m=dev)
- 📱 **M1 APK:** [GitHub Actions run](https://github.com/Swent106/Spotted/actions/runs/38860210771)

## Install the M3 app
- **APK:** [release v1.0-m3](https://github.com/Swent106/Spotted/releases/tag/v1.0-m3)
  (Assets → spotted-v1.0-m3.apk)
- **Requirements:** Android 9 or newer, a Google account. NFC features need a phone with NFC.

1. Download the APK on your phone.
2. Open it and allow "Install unknown apps" when Android asks.
3. Open Spotted and sign in with Google.

**What you can try (use two accounts, one owner and one passerby):**
1. Owner: sign in → fill in your profile and home area → add a pet with several photos, its age,
   sex and size.
2. Owner: report the pet missing and say what happened; share the alert link.
3. Passerby: open the link, or see the lost pet on Home and on the Map → report a sighting:
   photo, place on the map, direction, details.
4. Owner: get the notification → open My alert → confirm or dismiss sightings → see the likely
   area and nearby places.
5. Passerby: vote a false sighting; check My sightings in the profile.
6. Owner: mark the pet as found (where and how) → thank the helpers.
7. Turn on airplane mode: report a sighting or publish an alert, then turn the network back on.
8. Settings: switch the theme, choose which notifications you get.

**Not in this APK yet:** pet sitting, tip wallet, block/report screens
(still being studied or in progress).

## Team
| Name | GitHub |
|---|---|
| aziz marzougui | @aziz-marzougui106 |
| Khaled darghouth | @darghouth |
| Louis Equis | @Otryz |
| rayen elefrit | @rayenea |
| abdelaziz mestiri | @abdelazizmestir-collab |
| skander mahbouli | @skander-mahbouli |
| moez bouchnek | @Parmesan8 |

Scrum Master and Product Owner rotate every sprint; see the board for the current roles.

## Supervisors
| Name | GitHub |
|---|---|
| George Candea | @candea |
| zhekai jiang | @zhekai-jiang |
| Morgane Eléonore Magnin | @memagnin |
| Nils Caspar | @nils-caspar |

## Running the project
1. JDK 17 or 21 (`JAVA_HOME` must point to it; JDK 24+ isn't supported by Gradle 9 yet). CI uses 21.
2. Add `app/google-services.json` (from the Firebase console; never committed)
3. Start the Firebase emulators: `firebase emulators:start`
4. Build and test: `./gradlew assembleDebug testDebugUnitTest connectedDebugAndroidTest`

Full commands (unit, instrumented, E2E and rules tests): [README](https://github.com/Swent106/Spotted#readme)
· [Git guide](https://github.com/Swent106/Spotted/blob/main/utils/git-guide.md) · [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md)
