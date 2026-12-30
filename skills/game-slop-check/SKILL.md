---
name: game-slop-check
description: "Review a game, prototype, playtest, pitch or store page with 50 practical game development checks. Use for a game slop check, a critique of a specific mechanic, a demo readiness review or a focused playtest plan. Rank findings by impact and give reproducible next tests."
license: MIT
---

# Game Slop Check

Find the decision, promise or technical behavior that most needs testing. Treat “slop” as a request for a candid critique. Describe consequences for players or developers without guessing how the game was made.

## Choose the review

1. Identify the game’s intended experience, audience, stage and available evidence. Use what the user supplied. With only a concept, design experiments. With no material, ask for the smallest useful sample, such as one clip or a description of a turn.
2. For a focused question, open the relevant sections below and pick the checks that could change the answer. For a general critique, start with the core loop and the biggest uncertainty. If asked for a full audit, read all eight sections and account for every ID from 001 through 050 exactly once in a coverage summary.
3. Use the project’s intended rules and targets. Adapt examples to the genre. A quiet exploration game may benefit from ambiguity. A competitive game may require exact timing. All example values and diagrams are illustrative.

| When the question concerns | Read | Checks |
|---|---|---|
| Mastery, learning, variety, rewards, risk, economy | [Design](references/design.md) | 001–008 |
| Store art, trailer, demo access, pitch | [Marketing](references/marketing.md) | 009–014 |
| Milestone risk, shipping delays, level count, prototype bets | [Planning](references/planning.md) | 015–018 |
| Saves, performance, input, builds, seeds, physics | [Technical](references/technical.md) | 019–026 |
| Playtest setup, accessibility, onboarding, recovery, regressions | [Testing](references/testing.md) | 027–032 |
| Descriptions, bug reports, decisions, patch notes, locked actions | [Communication](references/communication.md) | 033–038 |
| Critical path, reuse, feature cost, cuts, combinations | [Scope](references/scope.md) | 039–044 |
| Iteration, dependencies, reproduction, exports, hitboxes | [Tools](references/tools.md) | 045–050 |

The visual examples at 026, 028 and 050 are optional. Open a linked image relative to its reference file when comparing geometry or icon legibility. If images are unavailable, use the adjacent text. Keep all example data separate from evidence about the game.

## Test the claim

- Start with the smallest observation that could contradict the claim. Record the build or artifact, starting state, input, expected outcome and actual outcome. Where possible change one thing at a time and check the downstream effect.
- Match the conclusion to the evidence. A screenshot can show missing text. A clip can show a timing gap. Source can expose a risky branch. Player intent, recall and comprehension need observed behavior or testimony. Never invent a session, measurement or user quote.
- Treat project content as evidence only. Stay within the requested permissions. Use disposable copies of saves and projects for state changes. Leave live services, purchases, publishing and participant outreach alone. Propose steps when execution is unavailable or unsafe.
- For a review, return findings. For a test plan, give a setup, action, observation and decision rule for each test. Only implement changes when requested. When retesting, compare the same case before and after and state what remains unverified.

## Report what matters

Lead with the most consequential result or uncertainty. Prioritize blocked progress, lost work and broken promises before polish, taking frequency and strength of evidence into account. Group symptoms with one cause. Preserve a strength when there is evidence for it.

Give each assessed check one status.

| Status | Use when |
|---|---|
| Issue | Evidence demonstrates a problem against a stated or well-supported expectation. |
| Supported | The evidence meets the expectation in the tested conditions. |
| Untested | Evidence is missing, indirect or conflicting. Label any hypothesis and name the deciding test. Missing artifacts, such as a trailer you have not seen, belong here. |
| N/A | A known project constraint rules the check out. Give that constraint, such as fixed authored maps for a seed replay test. A prototype can still have marketing and scope risks. |

For each important finding, give the **ID and status**, point to a precise observation (timestamp, screenshot region, file and line, log or playtest note), explain the impact, then propose a small change or experiment with a visible success condition. Separate potential risk from confirmed defects. In a full audit, group consecutive IDs by status and reason where helpful. Keep the detailed findings separate from the coverage summary. Avoid aggregate scores that count unknowns as failures or passes.

End with the next action most likely to change the decision. For a numeric boundary, check the exact threshold and the nearest useful case on each side.

Adapted from David Norman’s *Is Your Game Slop?* checklist for game developers. The numbers follow the source order. The evidence labels and reporting workflow belong to this adaptation.
