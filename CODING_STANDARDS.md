# Coding standards

Reviewer-owned. `/council-code-review` applies every rule under **Rules**. Implementers skip this file.

A line belongs in **Rules** when it is a convention of this repository that should bind future diffs. Prefer a one-line rule; point at a doc under `docs/` when the rule needs examples.

Tooling (`eslint`, `tsc`, tests) stays in those configs. Skill-owned discipline stays in those skills (`karpathy-guidelines`, `yagni`, `codebase-design`). Task-scoped recon stays in the plan that used it.

## Rules

- Installers never remove or overwrite a destination directory the lockfile does not own. Before materializing an unlocked name, check the dest on every install target; if anything exists there, skip it with a warning that names `add --skill <name>` as the explicit takeover path.
