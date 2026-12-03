# [BRD] AI Notetaker for Internal Syncs

| Owner | Status | Last updated |
|---|---|---|
| Ody (TBD: confirm) | Draft | 2026-12-02 |

## 1. Summary
We want an AI notetaker that drafts notes and action items for internal syncs, so the note-taker spends less time cleaning up after each meeting. A person reviews and approves every note before it goes out. The expected impact is about half the cleanup time per sync, plus fewer decisions re-discussed because they were not written down.
Reusable by: TBD (open question): any team that writes meeting notes after syncs.

## 2. Problem
- What's happening today: the note-taker writes notes during or right after the sync, then spends time tidying them and sharing them.
- Why it hurts:
  - Cleanup takes about 15 to 30 minutes per sync (self-estimate).
  - About 1 to 3 internal syncs a week need notes (self-estimate). That is roughly 15 to 90 minutes a week for one person.
  - Decisions were re-discussed 1 to 2 times last month (self-estimate). Each re-discussion costs meeting time.
- Who feels it most: the person who writes the notes for each sync.
- Sample input attached? N (pending: a real transcript will be anonymized before use)

## 3. Goals and success metrics
| Goal | Metric | Baseline | Target |
|---|---|---|---|
| Less cleanup time after each sync | Minutes of cleanup per sync | 15 to 30 min (self-estimate) | About half: 7 to 15 min |
| Fewer repeated decisions (secondary) | Decisions re-discussed per month | 1 to 2 (self-estimate) | TBD (open question) |

How the baseline was measured: self-estimate. Plan: time cleanup for 2 weeks to replace the estimate.
Non-goals: replacing the person who runs the meeting; auto-sending notes without review; measuring how many people use the tool (usage is not impact).

## 4. Users and scope
- Primary users: the note-taker for internal syncs.
- Stakeholders: TBD (open question): the sync attendees, their manager.
- In scope: internal syncs; drafting notes and action items; a human review step before sharing.
- Out of scope: client or vendor calls (not discussed yet; treated as out of scope for phase 1); automatic sending.

## 5. Requirements
| # | Requirement | Why it matters | Priority (Must/Should/Could) |
|---|---|---|---|
| 1 | Produce a draft summary and action-item list from a sync transcript | This is the cleanup work we want to cut | Must |
| 2 | Human reviews and approves before anything is shared | Protects against wrong notes reaching the team | Must |
| 3 | Mark uncertain names, owners, and dates for review | Wrong action items are worse than missing ones | Must |
| 4 | Capture decisions in a clear, searchable list | Targets the re-discussion problem | Should |
| 5 | Share approved notes in the team's usual channel | Closes the loop after review | Should |

Edge cases to handle: unclear owner; a decision that was reversed later in the meeting; a sync with an absentee who needs the summary.

## 6. AI considerations
- Level of autonomy: act with approval. The AI prepares the notes, and a person must approve before they are sent.
- What the AI decides vs what a human decides: the AI drafts the summary and flags uncertain items. A human decides what is final and what gets shared.
- How we'll measure quality: TBD (open question). Proposed: an eval set from 3 to 5 anonymized transcripts, with a target for accuracy on owners and dates.
- What happens when the AI is wrong or unsure: the reviewer flags and fixes the item before approval. Items the AI is unsure about are marked, not guessed.
- Data used and sensitivity: meeting content may include client names, pay, or unreleased plans. Data sensitivity is NOT YET DECIDED. Until it is, no real meeting content goes to an external AI tool. Use anonymized or fake transcripts only.

## 7. Risks and dependencies
| Risk / dependency | Impact | Mitigation / owner |
|---|---|---|
| Review time eats the savings | Gain disappears if a reviewer re-reads everything | Measure review minutes too; TBD owner |
| Sensitive data goes to an external tool | Compliance breach | Decide data rules before any real transcript; owner TBD |
| Wrong owner or date in an action item | Team acts on wrong info | Flag uncertain items; reviewer checks them |
| Fit with about 3 hours a week of build time | Project stalls | Keep phase 1 to notes from one sync type |

## 8. Rollout and adoption
- Who changes how they work, and what their day looks like after: the note-taker reviews a draft instead of writing from scratch.
- Training: TBD (open question).
- Owner after launch: TBD (open question).
- Adoption metric (separate from impact): TBD (open question).
- Feedback loop: TBD (open question).

## 9. Monitor and learn
| What we watch | How often | Alarm when |
|---|---|---|
| Quality | Each sync, at review | Reviewers fix more than TBD items per note |
| Adoption | Weekly | TBD |
| Cost | Monthly | TBD |
| Human overrides | Each sync | Override rate above TBD |

Kill or pivot if: TBD (open question). Suggested: review time is not lower than before the tool, after 4 weeks.

## 10. Timeline and next steps
| Milestone | Date | Owner |
|---|---|---|
| Time cleanup for 2 weeks (replaces the estimate) | TBD | Ody |
| Anonymize one sample transcript | TBD | Ody |
| Decide data sensitivity rules | TBD | TBD |

Open questions:
1. Data sensitivity: what may go into an external AI tool?
2. Owner after launch, and who adopts it?
3. Target for re-discussed decisions.
4. Quality target for owners and dates, and the eval set.
5. Kill or pivot condition.
6. Is the reusable pattern for other teams?
