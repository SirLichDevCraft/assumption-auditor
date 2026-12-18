# Assumption Auditor

**Catch decisions an AI slipped into a patch before you merge it.**

The ticket says “download visible rows.” The implementation exports every row and uploads the file to a third party. A passing test for the download button misses both decisions.

## Try it in Codex

> $assumption-auditor Compare the current diff with this ticket — add a CSV download for visible rows only.

### Example result

**Block merge** · `export.ts:8` passes `store.all` to the serializer. Filtered-out rows would appear in the file. Use `grid.visible` and test with one hidden row.

**Confirm data handling** · `export.ts:9` uploads the CSV to obtain a URL. The ticket says nothing about external storage. A local download would avoid that transfer.

## How it works

Provide the original request and a diff or commit range. The review separates explicit conflicts from open decisions and skips routine implementation choices.

## Install

Clone this agent skill, then start a new Codex session in the project you want to inspect.

```sh
git clone https://github.com/SirLichDevCraft/assumption-auditor.git ~/.agents/skills/assumption-auditor
```

[Read the skill](SKILL.md) · [Pair with Context Autopsy](https://github.com/SirLichDevCraft/context-autopsy) · [Intent Translator](https://github.com/SirLichDevCraft/intent-translator)
