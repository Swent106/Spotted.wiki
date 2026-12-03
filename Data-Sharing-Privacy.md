# Data sharing: privacy approach (US-D1)

> **Status: proposal, to be approved by the coaches** (Fri 04.12). No code is written for US-D1
> ([#392](https://github.com/Swent106/Spotted/issues/392)) before this approach is approved.
> Issue: [#521](https://github.com/Swent106/Spotted/issues/521).

## Goal and limits

E5 · Animal insights wants to learn from what the community collects: where and when lost animals
are seen, how far they travel, how long until they are found. US-D1 is the first, privacy-safe
step: **researchers get aggregated, anonymised statistics, never the users' data**.

Out of scope: selling data or sharing it with companies. That is a separate business and legal
decision, to take with the coaches before any story goes further.

Spotted stores precise personal data: users' positions when they report a sighting, the place a
pet was lost (often near home), home areas and contact details. Everything below exists to keep
that data in the app.

## Legal basis (Swiss nFADP, EU GDPR)

- **Consent (opt-in).** Sharing is used only for users who switched it on themselves. It is off by
  default, and turning it off is as easy as turning it on.
- **One purpose, as little data as possible.** Only the fields the statistics need are read, for
  this purpose only.
- **Anonymised output.** What leaves the app is aggregated so that no person can reasonably be
  identified from it. Truly anonymised data is no longer personal data; the rules below aim for
  that, and the coaches are asked whether they are enough.
- **Withdrawal.** A user can turn sharing off at any time; their data is then left out of the next
  export.

## Opt-in in the app

- A switch in the profile, **off by default**: "Share anonymised statistics about my lost pets to
  help research on animal behaviour."
- Under it, one sentence and a link to a short privacy note (also in the README): what is shared,
  that it is never sold, and how to stop.
- Turning it off removes the user from every export made after that moment. Exports already sent
  only contain groups of at least 5 animals, so no single user can be taken out of them, and none
  can be found in them.

## Whose data is used

A record is used only if **every person it is about opted in**:

| Data | Used only if |
|---|---|
| Alert (pet, place and time lost, time found) | the owner opted in |
| Sighting (place, time, what the pet was doing) | the owner **and** the reporter opted in |

A sighting holds the reporter's position at that moment, so it is their personal data too.

## What is exported

Only **aggregated tables** (CSV), never one row per pet, alert, sighting or user.

| Dimension | Granularity |
|---|---|
| Species, size, sex, lifestyle | as in the app (US-D2 to US-D5) |
| Age | groups: under 2, 2 to 7, 8 and over |
| Breed | only breeds with enough animals; the others become "Other" |
| Cause and environment of the loss | as in the app |
| Place | square of **1 km** |
| Date | week; hour of the day for "sightings per hour" |

| Measure | Rounded to |
|---|---|
| Number of alerts and of sightings | — |
| Distance travelled (place lost to last sighting) | 100 m |
| Time until found | hour |
| Sightings per hour of the day | — |
| What the pet was doing when seen (activity, condition) | — |

## What is never exported

User ids, names, e-mails, phone numbers, profile and pet photos, **home location and home area**,
exact positions, exact times, pet names, NFC tag ids, free text (e.g. allergies), trust scores,
votes and reports.

## Anonymisation rules

1. **Grid and rounding first**: positions to a 1 km square, times to the hour, dates to the week.
2. **At least k = 5 animals per row**: a row describing fewer than 5 animals is not exported.
3. **Rare combinations merged first**: before applying k, a rare value (e.g. a rare breed in a
   small village) becomes "Other"; if the row is still under 5, it is dropped.
4. **The place a pet was lost is never exported on its own**: it is often next to the owner's
   home, so it only appears inside a 1 km square shared by at least 5 animals.
5. **Only aggregated measures**: averages and counts per row, never a list of values.

## How an export would work (no code yet)

1. A script, run by a team member, reads only the opted-in data described above.
2. It applies the rules in the order above and writes CSV files.
3. The files go only to researchers named with the coaches; they are kept for the study and
   deleted after 12 months.
4. Tests (US-D1) show that data from users who did not opt in never reaches the export.

## Risks and how the rules answer them

| Risk | Answer |
|---|---|
| A pet is recognised in a small village | k = 5, and rare values merged into "Other" |
| Someone's home is guessed from where the pet was lost | 1 km square, never shown with fewer than 5 animals |
| A reporter's route is rebuilt from their sightings | only counts per square and hour, never single sightings |
| The export is crossed with a public post ("lost cat in X") | week instead of day, square instead of position |
| A user changes their mind | off at any time, left out of the next export |

## Questions for the coaches

1. Is consent in the app (the switch and its sentence) enough, or is a separate written consent
   needed?
2. In a course project, who is the data controller: the team, EPFL, someone else?
3. Are **1 km** and **k = 5** enough, or should they be larger?
4. Should a sighting need the reporter's opt-in as well as the owner's (proposed: yes)?
5. Can the data of users under 18 be used at all (proposed: no)?
6. After your answer: do we write the S9 tasks, or move US-D1 out of M3?

## Coaches' answer

_To be written after the meeting of Fri 04.12, and copied on
[#392](https://github.com/Swent106/Spotted/issues/392)._
