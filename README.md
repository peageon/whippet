# Whippet

A collection of skills for coding agents. Each skill lives in its own folder under [`skills/`](skills/).

## [Never Again](skills/never-again/SKILL.md)

Turn a recurring bug or repeated code review comment into an automated check. You can use Never Again even if the bug is already fixed.

The agent checks what the project already catches, adds the smallest missing safeguard, and verifies that it fails on the bug and passes on the fix. It asks before changing related cases.

### Install

Run this in your project with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add peageon/whippet --skill never-again
```

### Try it in Codex

> $never-again We fixed a bug where exporting a CSV dropped rows with a quantity of zero. Add a regression test that keeps those rows in the export while still skipping rows with a missing quantity.
