---
name: council-code-review
description: "Council code review. Use when reviewing a diff, branch, PR or work item (local and Bitbucket branches included), in place of the built-in /code-review and code-review:code-review. Council → thermos deep + quality/yagni/slop-report → delta BPR → merge; P0/P1 + slop and structure tables, rendered as an HTML checklist; may nominate; may Run /remove-slop when the gate is empty."
---

Post-change **code review**. Report only through step 8. Edits only on an accepted Run `/remove-slop` (step 9), an accepted coding-standards nomination (step 8), or step 7's report files and work-item status line.

Start every Task/Agent with a fresh context window, not a fork: each gets only what its prompt hands it.

Probe Task/Agent enums; route per [`../council/references/task-workflow.md`](../council/references/task-workflow.md), with these overrides:

| Role | Model |
|------|--------|
| Thermos deep | complex lane / `[complex]` |
| Thermos quality, `/yagni` | heavy lane / `[heavy]` |
| Fresh pass + merge | **Cursor:** heavy. **Claude Code:** `opus` |

Delta `/best-practices-research` runs as that skill is written (it owns its Task fan-out and model picks).

## User clarifications

For a discrete decision with about 2-6 clear options, use the session's structured MCQ tool.

1. Probe the tool list for `AskQuestion` (Cursor) or `AskUserQuestion` (Claude Code).
2. Call the one that exists, using that tool's schema from the session - field names are not interchangeable.
3. If neither exists, ask the same choices in ordinary chat, same options and order.

Put every fact the user needs to choose inside the question and option text. Some clients hide assistant preamble in the same turn as the tool call.

Free-form answers stay in plain chat.

1. **Scope.** Honor the user's prompt. If unspecified: changes vs `main` **including** working-tree WIP (committed on the branch + staged + unstaged). Also discover the review's **work items**: search `**/work/**/tickets/**` and `**/work/**/plan.md` for a file whose status is `implemented / awaiting review`. A work item the user named wins. Else keep the matches whose acceptance the changed files implement; if that still leaves several and which is which is unclear, one structured MCQ of those tickets. Zero matches, or none of them cover the diff → review the diff plain, no bookkeeping. **Done when**: base, WIP inclusion, any path/PR narrowing, and the work items (or their absence) are explicit.

2. **Package.** Build the review **package**: git diff for that scope + full contents of every changed file (shell + explore Tasks as needed) + each work item's spec/acceptance criteria when step 1 found any (a plan's full contents; a ticket's section, including `**Pre-existing failures:**` when present). If `CODING_STANDARDS.md` exists at the repo root, include its full contents; if it is missing, omit it and proceed. Stop in one line if the diff is empty. **Done when**: the package holds diff output, every changed file's contents, each present `**Pre-existing failures:**` block, and either the standards file or an explicit omit, or an empty-diff stop.

3. **Council.** Run `/council` scoped only to areas the change touches - context brief for specialists, not the review itself. Attach that brief to later Task prompts. **Done when**: every touched area has been explored enough to brief steps 4-6.

4. **Specialists.** In **one** message, four parallel Task/Agent calls (each gets the package + council brief):
   - **Thermos deep** - complex. Portable role `general-purpose` (readonly). Read [`references/thermos-deep.md`](references/thermos-deep.md) and apply it in full. Prompt with `### Git / diff output` and `### Changed file contents`.
   - **Thermos quality** - heavy. Portable role `general-purpose` (readonly). Read [`references/thermos-quality.md`](references/thermos-quality.md) and apply it in full. Same prompt sections.
   - **YAGNI** - heavy. Portable role `general-purpose` (readonly). Run the `/yagni` skill (read [`../yagni/SKILL.md`](../yagni/SKILL.md) if not already loaded); take the **Review** branch; every ladder rung hit or miss; return findings only.
   - **Slop report** - portable role `general-purpose` (readonly). Read [`../remove-slop/SKILL.md`](../remove-slop/SKILL.md); take the **Report** branch. Same review scope.
   Both Thermos passes and yagni return the **full** finding set. The [gate](references/REPORT.md) and [placement](references/REPORT.md) are merge jobs.
   **Done when**: all four have returned.

5. **Delta BPR.** Run `/best-practices-research` only when the diff adds a new domain/library/API surface not covered by an earlier recon artifact, **or** thermos/yagni flags uncertain conventions. Reuse prior recon; research only what's new. Otherwise skip with a one-line reason. **Done when**: skipped with reason, or delta findings are in the package.

6. **Fresh pass + merge.** One Task/Agent (portable role `general-purpose`, or a review/judge type if in the enum; readonly). Prompt must include the package, council brief, full thermos-deep / thermos-quality / yagni / BPR / slop-report outputs, and [`references/REPORT.md`](references/REPORT.md). Worker: (1) independent **fresh pass** over the package, (2) apply **every** rule in `CODING_STANDARDS.md` when that file is in the package (lens: `standards`), (3) merge - apply the **filter**, dedupe, calibrate onto the scale, attribute each finding's lens, apply the **gate** and **placement**. Model per the table above. **Done when**: a single report matching that file is ready, every specialist finding passed the filter or sits in Dismissed, and every standards rule was applied or the file was omitted.

7. **Report.** Write the merged report ([shape](references/REPORT.md)) to `work/<feature-slug>/review.md` when step 1 found work items, else `work/code-review/<branch-slug>.md`; it stays untracked. Render it: `python3 <skill-dir>/scripts/render_review.py <that file>` (on Windows: `py` or `python`) writes the `.html` beside it. Open the HTML (`open` / `xdg-open` / `start`). In chat give only the verdict with its P0 and P1 counts, one line per P0/P1 (`path:line` - what breaks), and the two file paths. Do not fix. When step 1 found work items, update each status line: `reviewed: clean` or `reviewed: N findings` with a one-liner per open P0/P1. Status line only; `**Pre-existing failures:**` stays if present. If `work/<feature-slug>/map.md` and `<skill-dir>/../wayfinder/scripts/render_map.py` both exist, rerender the map (otherwise skip): `python3 <skill-dir>/../wayfinder/scripts/render_map.py work/<feature-slug>` (on Windows: `py` or `python`). **Done when**: the report file matches that shape, its HTML is rendered and opened, `map.html` is rerendered when the map and script exist, and each work item's file alone tells the next session whether it is commit-ready or needs fixes; or empty diff was already stated.

8. **Nominate.** After the report, check every **Findings** row against the membership preamble of `CODING_STANDARDS.md` (or [`references/coding-standards.md`](references/coding-standards.md) if the file is missing). At most 3 candidates. If none, say so.

End the report turn before the nomination MCQ. Put every candidate's accept / skip into **one** structured-MCQ call (`questions[]`). Each question includes the proposed rule. After the round: if `CODING_STANDARDS.md` is missing, copy that seed (recreate its heading, preamble, and empty `## Rules` if the seed path is missing), then append each accepted rule under `## Rules`. Leave skipped candidates unwritten.

**Done when**: each candidate is accepted or skipped, and accepted rules are in `CODING_STANDARDS.md` - or there were none.

9. **Run `/remove-slop`.** After nominate. Findings has any P0/P1, or Slop was omitted: stop. Else one structured MCQ, options in this order: Skip / Run `/remove-slop` - narration / Run `/remove-slop` - all code classes / Run `/remove-slop` - code + prose. Put the empty-gate fact and hit count in the question. On a Run pick: one write-capable Task/Agent (portable role `general-purpose`), same review scope, read [`../remove-slop/SKILL.md`](../remove-slop/SKILL.md) and take **Edit**: Scope through Scan, then load `edit.md`. Named classes from the pick. Prompt with scope and classes only.

**Done when**: stopped on blockers or empty slop, Skip, or the Edit Task has returned.

**Unattended** (the caller says so, e.g. `/afk`): step 1 takes the caller's scope and work items. Step 7 writes and renders the report but leaves it unopened. Step 8 lists candidates in the report and writes nothing. Step 9 picks Run `/remove-slop` - narration whenever its gate passes.

Run council, BPR, yagni, and `/remove-slop` Edit in the parent. The merge Task is fresh-pass + merge only. Full BPR stays behind step 5.
