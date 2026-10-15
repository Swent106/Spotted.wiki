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
- 📱 **M1 APK:** [GitHub Actions run](https://github.com/Swent106/Spotted/actions/runs/...)
  → download from the run's **Artifacts** section
- 📋 **Scrum board (Product and Sprint Backlogs):** [GitHub Project](https://github.com/orgs/Swent106/projects/1/views/1)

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

More details: [Git guide](https://github.com/Swent106/Spotted/blob/main/utils/git-guide.md) · [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md)