# SKILL-MAP.md Format

`SKILL-MAP.md` lives at `docs/learning/<topic-slug>/SKILL-MAP.md`. It holds the user's **current** level on each subskill of the topic. `MISSION.md` says where the user is going; the skill map says where they are now; `learning-records/` say why each level is what it is.

## Template

```md
# Skill Map: {Topic}

Target: 4/5 {or 5/5 if the user asked for full mastery}

| Subskill | Level | Last checked | Evidence |
|----------|-------|--------------|----------|
| {Concrete subskill} | 3 | 2026-12-05 | [0004](learning-records/0004-slug.md) |
| {Concrete subskill} | 1 | 2026-12-01 | diagnostic |
```

- **Subskill**: a concrete, checkable ability ("write a generic constraint", not "generics"). 4-10 rows; fewer for narrow topics. For a broad topic, split it into a second topic folder instead of making a two-level tree.
- **Last checked**: the date of the most recent check, passed or failed. Spaced review reads this column.
- **Evidence**: the learning record behind the current level, or `diagnostic` for a starting placement.

Every subskill traces to a "Success looks like" line in `MISSION.md`. A subskill that serves no mission line is out of scope.

## Levels

| Level | Meaning |
|-------|---------|
| 0 | Unaware |
| 1 | Heard of it |
| 2 | Can follow along when shown |
| 3 | Can do it with help |
| 4 | Can do it independently |
| 5 | Can teach it and handle edge cases |

## Diagnostic

Build the map with a diagnostic before any lesson.

1. Draft the subskills from `MISSION.md`.
2. Tell the user you will ask a few questions, one at a time, to see what they already know.
3. Ask 3-5 open questions in plain chat, from easy to hard, spread across the subskills. Teach nothing during the diagnostic; a wrong answer is data, not a cue to explain.
4. Place each subskill from the answers. Prior knowledge the user states ("I already use X daily") counts as a placement, capped at 3 until a check confirms it.
5. Write `SKILL-MAP.md`, show it, and propose where to start (the lowest subskill on the mission's critical path). The user may override.

## Changing a level

Levels are earned. These rules are the single bar for "the user understands this" across the skill: learning records and the glossary use the same bar.

- **Raise** a level only after 2+ independent checks, at least one of them **unprompted recall**: asked without warning, not right after the user was told the answer.
- A vague or partly correct answer is not correct. Probe until you know which it is. Credit the user only with what they actually said.
- **Level 5** also needs the user to handle an edge case or a devil's-advocate challenge, and to explain the idea clearly enough that you would trust them to teach it.
- **Lower** a level when the user fails a spaced review. Revisit that subskill before moving on.

On every level change, update the row and its `Last checked` date, then show the map in chat:

```text
Topic: TypeScript generics          overall: ██████░░░░ 58%
------------------------------------------------------------
generic functions      [████████░░]  4/5  independent
generic constraints    [██████░░░░]  3/5  <- current focus
conditional types      [██░░░░░░░░]  1/5
------------------------------------------------------------
```

A raise to 4 or 5, and any lowering, also gets a learning record (see [LEARNING-RECORD-FORMAT.md](LEARNING-RECORD-FORMAT.md)); link it in the Evidence column.

## Final assessment

When every subskill reaches the target, run a final mixed assessment through the question loop: at least one question per subskill, plus one integrative problem that combines several and maps to a "Success looks like" line in `MISSION.md`. If the user passes, show the final map, name their weakest areas, and write a learning record that closes the mission. If they miss, lower the affected levels and return to practice.
