# Upstream

Copied unchanged from [pskoett/pskoett-ai-skills](https://github.com/pskoett/pskoett-ai-skills) at commit
`d8fab5ed2e820d1ebc2d98132279a7fc768e55b6` (2026-11-29), directory `skills/learning-aggregator/`. MIT licence:
`LICENSE`. Added to the AI-native control plane (2026-12-06; first used in NovaDrive iOS): the outer loop's inspect step, a full gap report over
`.learnings/`.

| File | SHA-256 |
|------|---------|
| SKILL.md | f5fa36ad71ae6e45181b1be05a87d03658033c14c154ba6ec9f18c4134cd4af9 |

Not copied: `evals/`.

How it runs here:
- On demand (`/learning-aggregator`, or Claude may start it itself), read-only: it never writes `.learnings/`,
  AGENTS.md or a skill.
- The automatic part is `.claude/hooks/learning_candidates.py` at SessionStart, which applies the same grouping by
  `Pattern-Key` and the recurrence/30-day threshold and lists candidates. The distinct-task check, the approaching and
  stale lists and the gap classification stay with this skill.
- The `--deep` trace mode needs Entire, which is not installed, so it falls back to `.learnings/` only.
- A secret scanner may flag the YAML example in `SKILL.md` (pattern_key set to a dotted name such as
  harden.input_validation): a false positive. If a project skips the file, the SHA-256 above, checked by
  `tests/test_self_improvement.py`, keeps it from changing unseen.
