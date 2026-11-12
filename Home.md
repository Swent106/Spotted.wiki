# Spotted 🐾

**Spotted helps people find lost pets by mobilizing their neighborhood.** An owner publishes an
alert with the pet's profile and last-known location; nearby users see it and can report
sightings, so the owner knows where to search.

## The problem
When a pet goes missing, owners rely on posters and social media posts that reach the wrong
people. The people who could actually help, those nearby right now, rarely find out in time.

## Who it's for
- **Pet owners** who lose a pet and need help quickly
- **Neighbors and passersby** who see a lost animal and want to help its owner

## Main features
| Feature | Status |
|---|---|
| Google sign-in and onboarding (profile, home area, pets) | ✅ Done (S1) |
| Report a missing pet (alert with last-known location) | ✅ Done (S1) |
| See lost pets near your home | 🚧 S2 |
| Report a sighting (position, time, optional photo) | 🚧 S2 |
| Notifications for nearby alerts and matching sightings | 📋 Planned (S3) |

## M1 deliverables
- 🎨 **Figma (version "M1"):** [link](https://www.figma.com/design/Bb3hpy0YXe1jnjbBdt3Puk/Spotted-%E2%80%94-App-Screens?node-id=0-1&m=dev)
- 🏗️ **Architecture diagram:** [Architecture](https://www.figma.com/design/tvUU1ohDCfMZ88Mc32HG7s/Architecture-Diagram?node-id=0-1&p=f&m=dev) (source file in `docs/architecture/`)
- 📱 **M1 APK:** [GitHub Actions run](https://github.com/Swent106/Spotted/actions/runs/38860210771)
  → download from the run's **Artifacts** section
- 📋 **Scrum board (Product and Sprint Backlogs):** [GitHub Project](https://github.com/orgs/Swent106/projects/1/views/1)

## M2 deliverables
- 🎨 **Figma (page "M2"):** [link](https://www.figma.com/design/Bb3hpy0YXe1jnjbBdt3Puk/Spotted---M1?node-id=0-1&m=dev)
  · [clickable prototype](https://www.figma.com/proto/Bb3hpy0YXe1jnjbBdt3Puk/Spotted---M1?node-id=2-2&starting-point-node-id=2-2)
  → every screen has a link to its user story above it; dark mode is in section 5
- 🏗️ **Architecture diagram (M2):** [Full Diagram.svg](https://github.com/Swent106/Spotted/blob/main/docs/architecture/Full%20Diagram.svg)
  · editable source: [architecture.excalidraw](https://github.com/Swent106/Spotted/blob/main/docs/architecture/architecture.excalidraw) (open it in https://excalidraw.com)

## Team
| Name | GitHub |
|---|---|
| aziz marzougui| @aziz-marzougui106 |
| Khaled darghouth | @darghouth |
| Louis Equis | @Otryz |
| rayen elefrit | @rayena|
| abdelaziz mestiri | @abdelazizmestir-collab |
| skander mahbouli | @skander-mahbouli |
| moez bouchnek | @parmesan8 |

## Supervisors
| Name | GitHub |
|---|---|
| George Candea | @candea |
| zhekai jiang | @zhekai-jiang |
| Morgane Eléonore Magnin | @memagnin|
| Nils Caspar | @nils-caspar |


Scrum Master and Product Owner rotate every sprint; see the board for the current roles.

## Running the project
1. JDK 17 or 21 (`JAVA_HOME` must point to it; JDK 24+ isn't supported by Gradle 9 yet)
2. Add `app/google-services.json` (from the Firebase console; never committed)
3. Start the Firebase emulators: `firebase emulators:start`
4. Build and test: `./gradlew assembleDebug testDebugUnitTest connectedDebugAndroidTest`


## Install the M1 app

- **APK:** [GitHub Actions run](link-to-run) (Artifacts → spotted-apk) · or [direct download](link-to-release-apk)
- **Requirements:** Android 9 or newer, a Google account

1. Download the APK on your phone (unzip it first if it came from the Actions run).
2. Open it and allow "Install unknown apps" when Android asks.
3. Open Spotted and sign in with Google.

**What you can try:** sign in → fill in your profile → add a pet (photo from gallery or camera)
→ see your pets and lost pets nearby on Home → report your pet missing → sign out and sign in with another account.

Not available yet in M1: [list buttons that show "Not available yet"].


More details: [Git guide](https://github.com/Swent106/Spotted/blob/main/utils/git-guide.md) · [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md)