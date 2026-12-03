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
| E1 · Find my lost pet | Alerts, sightings, map, likely area | ✅ Complete in the M2 APK |
| E2 · Trust & community | Notifications, sharing, trust between users | 🚧 In progress |
| E3 · Pet identity (NFC) | Link and scan pet tags | ✅ Complete in the M2 APK |
| E4 · Account & pets | Sign-in, profile, pets | ✅ Complete in the M2 APK |
| E5 · Animal insights | Learn about lost animals from the data the community collects ([privacy approach](Data-Sharing-Privacy)) | 📋 Planned (S6–S8) |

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
| Share a link that opens an alert | E2 |✅ Done (S5) |
| Trust score, block/report a user, community vote on false sightings | E2 | 📋 Planned (S6, S7) |
| Richer pet profile, details of the loss and of sightings | E5 | 📋 Planned (S6, S7) |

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

## Install the M2 app
- **APK:** [GitHub Actions run](https://github.com/Swent106/Spotted/actions/runs/43243314966)
  (Artifacts → spotted-apk)
- **Requirements:** Android 9 or newer, a Google account. NFC features need a phone with NFC.

1. Download the APK on your phone (unzip it first: it comes from the Actions run as a .zip).
2. Open it and allow "Install unknown apps" when Android asks.
3. Open Spotted and sign in with Google.

**What you can try (use two accounts, one owner and one passerby):**
1. Owner: sign in → fill in your profile and home area → add a pet (photo from gallery or camera).
2. Owner: report the pet missing.
3. Passerby: see the lost pet on Home and on the Map → open it → report a sighting with a photo
   and the direction it went.
4. Owner: get the notification → open My alert → confirm the sighting → see the likely area.
5. Owner: edit or delete a pet, link an NFC tag to it, close the alert.

**Not in this APK yet:** scanning a tag, sharing an alert link, notifications for new lost pets
near your home (all in review, coming in S6).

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

More details: [Git guide](https://github.com/Swent106/Spotted/blob/main/utils/git-guide.md) · [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md)
