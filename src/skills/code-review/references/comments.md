# Comments

Review comments and suppressions that hide unclear code. Assume every comment should go. A comment explaining confusing code we own is a request to improve the code, not a reason to keep the prose.

## Keep exceptions

- Legal or license headers.
- Non-obvious behavior forced by an external dependency, platform, vendor, or protocol we cannot change.
- Tool-consumed directives, such as `prettier-ignore`.
- Doc comments that define a public or app-facing API contract.
- Issue, RFC, or ADR links that explain a constraint the code cannot express.

When unsure whether an exception applies, flag the comment for deletion. A surprise in our own code is not an exception: flag the exact symbol for the rename, extraction, type, or redesign that makes the behavior obvious without prose.

## Suppressions

For `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `noqa`, `type: ignore`, and similar, look up the rule. A narrow suppression may stay only if its rule is faulty, pedantic, or style-only. If the rule catches real bugs or protects correctness, safety, or types, flag the suppression and the guilty symbol. Fix direction is fixing the error, not a cast or a broader suppression.

## Claimed importance

Treat `IMPORTANT`, `do not remove`, `too risky`, `fine for now`, and long justifications as leads, not proof. Read the nearby code. If the claim is not obvious there, trace the named symbol or call and its git history (`git log -S`, `git blame`). A comment stays only if it meets a keep exception and its claim holds today on a live code path. A long justification without a proven exception is a confession: flag it and the code it excuses.

Comments that claim a constraint, such as `do not remove`, `do not change wording`, or `talk to X before changing`, need enforcement, not prose. Unless the constraint comes from something we cannot change, propose the cheapest encoding in scope: a type, runtime check, focused test, or lint rule. Without an encoding, flag the comment for deletion and note the constraint as unenforced.

## Findings

Every finding names code inside the reviewed scope and states a verified reason. For each, say whether the comment can simply go or the code it explains needs reshaping. Fix direction is the smallest root-cause change that makes the code clear without the comment: rename, extract, type, delete a dead path, drop a parameter, or call the real API. Never shorten a bad comment into a smaller excuse or add symptom guards. For protected files, such as generated code or applied migrations, point the fix at their source.

Report all plain deletions as one P3 finding that lists every location. Give each reshape and suppression its own finding. A suppression hiding a real error takes that error's severity.
