# Team Workflow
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

## Claiming a PR review                                                                                                                               
                                                                                                                                                        
  So that two people don't review the same PR and no PR waits without a reviewer, a review is                                                           
  **claimed** before it starts.                                                                                                                         
                                                                                                                                                        
  **Claim it**                                                                                                                                          
  - Before you start reviewing, comment **`TAKEN`** on the PR and add yourself as a reviewer.                                                           
  - The first `TAKEN` wins. Don't review a PR someone else has already taken; pick another one.                                                         
  - Post your first review **within 24 hours** of your `TAKEN`, and always early enough for the PR                                                      
    to be merged before the sprint deadline.                                                                                                            
  - Can't do it after all? Comment **`RELEASED`** on the PR so someone else can take it.                                                                
                                                                                                                                                        
  **Claim left undone**                                                                                                                                 
  1. If the reviewer has posted no review **4 hours** after `TAKEN`, the PR author reminds them                                                        
     in a PR comment.                                                                                                                                   
  2. Still nothing **2 hours** later (or the sprint deadline is getting close), the author asks                                                        
     the **Scrum Master** in `#planning`, with the PR link.                                                                                             
  3. The Scrum Master comments **`REASSIGNED @new-reviewer`** on the PR. This overrides the                                                             
     `TAKEN` claim: the new reviewer does the review, and the previous one is removed from the                                                          
     reviewers. Only the Scrum Master uses `REASSIGNED`.