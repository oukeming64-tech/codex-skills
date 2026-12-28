# Evidence-First Agent Skills

Two MIT-licensed skills for Codex and DeepSeek Harness, maintained by
[oukeming64-tech](https://github.com/oukeming64-tech). One finds stale
instructions after a change. The other checks whether a specific version
meets the claims in a handoff.

## Pick the task

| What you need | Skill | Example request |
| --- | --- | --- |
| Review only | [docs-sync-guardian](skills/docs-sync-guardian/SKILL.md) | Find stale examples after the CLI rename. Show the corrections without editing files. |
| Update docs | [docs-sync-guardian](skills/docs-sync-guardian/SKILL.md) | Sync the quick start with the new flags. Keep past release notes intact. |
| Decide whether to accept a handoff | [handoff-auditor](skills/handoff-auditor/SKILL.md) | Check the PR head, the revision tested by CI and the remote branch. Which claims are verified? |

A passing test can belong to an earlier commit. The auditor checks whether
intervening changes affect the result. A local fix can also hide a defect in
the submitted revision. The auditor keeps those versions separate and
preserves work in progress.

**中文示例**

- `用 docs-sync-guardian 对照这次改动，只列出 README 里已失效的命令和对应行号。`
- `用 docs-sync-guardian 更新快速入门里的命令和默认值，保留历史版本说明。`
- `用 handoff-auditor 验收这次交接，分别核实哪些改动已提交、已测试、已推送。`

For projects that already use [Docs as Memory](https://github.com/oukeming64-tech/docs-as-memory),
reuse its document locations and validation for the same revision. The index
is optional and lives in a separate repository.

Both skills are instruction-only. They add no MCP server, network client,
credential handling, telemetry, background service, or install hook.

## DeepSeek Harness

This repository includes a community, Skill-only bundle for the DeepSeek
Harness developer preview. It is not an official DeepSeek product and does not
imply DeepSeek endorsement.

Compatibility target: `@deepseek-ai/dsh@0.1.0-rc.6` with Node.js
`^22.19.0 || >=24.0.0`.

To install the current skills from `main` in the Web profile, run

```bash
dsh plugin --profile web add 'github:oukeming64-tech/codex-skills#main'
```

The branch tracks new commits. For a fixed revision, replace `main` with the
reviewed commit SHA. The original bundle remains available at
`github:oukeming64-tech/codex-skills#dsh-v0.1.0`.

Try either example in a Harness session.

```text
Use the handoff-auditor skill to verify this completion claim before accepting it.
Use the docs-sync-guardian skill to check this change for documentation drift.
```

To uninstall from the same profile, run

```bash
dsh plugin --profile web remove @oukeming64-tech/codex-skills
```

The integration only registers this repository's `skills/` directory through
Harness's ordinary filesystem Skill provider. It does not add native tools or
change the default permission model.

## Other Agent Runtimes

Copy a skill folder from `skills/` into the runtime's user or project Skill
directory. For Codex, use `~/.codex/skills/` or a compatible `.agents/skills/`
location. For a Harness project-local installation, use `.dsh/skills/`.

Keep the folder name unchanged so it matches the `name` in `SKILL.md`.

## Repository Validation

Run the coverage check against the original skills after committing changes.

```bash
python3 evals/fusion_ab_eval.py --old-ref 1d9949e --new-ref HEAD
```

Limit the comparison to one skill with `--skill`.

```bash
python3 evals/fusion_ab_eval.py --old-ref 1d9949e --new-ref HEAD --skill docs-sync-guardian
```

This check catches missing fusion targets and baseline regressions. It does not replace independent review or scenario-based behavior testing.

The package checks use Node.js and npm. They inspect an offline dry run of the actual package file list.

```bash
node --test dsh/test/*.test.mjs
```

## Ownership and Issues

- Author and maintainer: [`oukeming64-tech`](https://github.com/oukeming64-tech)
- Source: [`oukeming64-tech/codex-skills`](https://github.com/oukeming64-tech/codex-skills)
- Issues: [`oukeming64-tech/codex-skills/issues`](https://github.com/oukeming64-tech/codex-skills/issues)

Released under the [MIT License](LICENSE).
