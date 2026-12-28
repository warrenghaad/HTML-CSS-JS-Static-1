# Component translator (archived)

**Status:** archived 2026-12-28. Don't edit or run this copy.
**Live version:** [`.claude/component-translator`](https://github.com/warrenghaad/Figma-Librarian/tree/main/.claude/component-translator)
and [`.claude/agents`](https://github.com/warrenghaad/Figma-Librarian/tree/main/.claude/agents)
in Figma-Librarian, merged in
[Figma-Librarian PR 5](https://github.com/warrenghaad/Figma-Librarian/pull/5).

## Purpose

A set of Claude Code agents and prompts that turns EUCLID design source
material (local Mac files, Figma, Adobe, Drive) into a React + shadcn/ui +
Tailwind component library. Four agents run in order:

1. **scout-euclid** inventories the source material.
2. **component-analyzer** works out which components are needed.
3. **component-sourcer** decides where each component should come from.
4. **foreman-translator** builds the components once the plan is approved.

## Why it was archived

It was built in this repo, but it belongs with the Figma work in
Figma-Librarian.

## What is here

| Here | Was at |
|---|---|
| `agents/` | `.claude/agents/` |
| `kit/` | `.claude/component-translator/` |

The files are unchanged, so paths inside them still refer to the old
locations. Claude Code no longer loads the agents from here.

## How this copy differs from the live version

- **Notion:** this copy allows Notion as draft context. The live version does
  not consult Notion.
- **EUCLID path:** this copy uses `/Users/warrenghaad/...`. The live version
  uses the mounted volume, `/Volumes/Macintosh HD-1/Users/warrenghaad/...`.

The live version came from the branch `claude/figma-component-translator-7KlxS`
(commit `1826857`) in this repo.
