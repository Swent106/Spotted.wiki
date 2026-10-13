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

## Communication

We coordinate on our **Discord server**:

| Channel | Used for |
|---|---|
| `#general` | Day-to-day discussion, questions, quick updates |
| `#planning` | Sprint planning, task assignments, decisions, PR review requests |
| `Lounge` (voice) | Calls: online stand-ups, pair programming, unblocking someone |

Code discussions happen on GitHub (PR reviews, issue comments), so decisions stay next to the
code they concern.

## Meetings

| Meeting | When | Where |
|---|---|---|
| Stand-up | Monday, 20:00 | In person in CO hall|
| Stand-up | Wednesday, 20:00 | Discord (Lounge) |
| Sprint Review, Retrospective, Planning | Friday, coaching meeting | In person |

Each stand-up lasts at most 15 minutes. Every member answers: what I did since the last
stand-up, what I'll do next, and what's blocking me. Problems are solved after the meeting,
not during it. The Scrum Master notes blockers and follows up.

## Stand-up rules

**Format**
- **Max 15 minutes**, starting on time, even if someone is late.
- Each member answers three questions, in about 1 minute:
  1. What did I do since the last stand-up?
  2. What will I do until the next one?
  3. What is blocking me?
- **No discussion during the stand-up.** If a topic needs more than a short answer, the people
  concerned stay after the meeting (or open a call in the Lounge).

**Attendance**
- Developers and the Scrum Master attend; the Product Owner is welcome.
- **Can't attend?** Post your three answers in `#planning` **before** the meeting starts.
- Online stand-ups: join the Lounge voice channel on time, with a working microphone.

**Blockers**
- Any blocker is raised at the **next stand-up at the latest**, not just before the deadline.
- A task with no progress and no reply from its assignee for **24 hours** is discussed by the
  team and can be reassigned to a volunteer.

**Scrum Master**
- Keeps time, makes sure everyone speaks, and stops discussions that go too long.
- Notes the blockers and follows up on them after the meeting.
- Documents **one stand-up per sprint** on Steve (who attended, each member's answers, the
  blockers and what was decided).

## Running the project
1. JDK 17 or 21 (`JAVA_HOME` must point to it; JDK 24+ isn't supported by Gradle 9 yet)
2. Add `app/google-services.json` (from the Firebase console; never committed)
3. Start the Firebase emulators: `firebase emulators:start`
4. Build and test: `./gradlew assembleDebug testDebugUnitTest connectedDebugAndroidTest`

More details: [Git guide](https://github.com/Swent106/Spotted/blob/main/utils/git-guide.md) · [AGENTS.md](https://github.com/Swent106/Spotted/blob/main/AGENTS.md)
Coursework for CS-311 Software Enterprise (SwEnt), EPFL.