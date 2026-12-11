<div align="center">

<p align="center"><img src="assets/hero.png" alt="Korean AI-writing tell detector" width="640"></p>



# korean-ai-tell-check

**Korean AI-writing tell detector** — scores Korean text for LLM writing patterns.
No LLM, no API key, no network. Deterministic. ~0.1s per file.

[🇰🇷 한국어](README.md) · [🇬🇧 English](README.en.md)

</div>

## Why

Existing Korean humanizers (`epoko77-ai/im-not-ai`, 7,024★) focus on **rewriting**.
This tool focuses on **scoring, locating, and batch auditing**.

| | Existing humanizer | This tool |
|---|---|---|
| Purpose | Remove AI tells | **Score** how AI-like it is |
| LLM required | Yes (multiple calls) | **No** — pure rules + regex |
| Speed | tens of seconds ~ minutes | **~0.1s per file** |
| Location | none | **char offset + severity + rule ID** |
| Batch audit | unsuitable | **folder-wide + CI gate** |

## Install

```bash
openclaw skills install @<owner>/korean-ai-tell-check
```

No external dependencies — Node built-ins only.

## Usage

```bash
node scripts/check.mjs <file|dir ...>            # human-readable report
node scripts/check.mjs <path> --json            # machine-readable JSON
node scripts/check.mjs <path> --min-score 40    # exit 3 if average < 40
node scripts/check.mjs <path> --fail-over 60    # exit 4 if any doc > 60
```

```
🔴  78  docs/report.md
     흔적 문자율 12.4% · 31건 · {"A":6,"D":9,"F":8,"H":4}
     [S1] D-1 @124 AI 시그니처 구문 · "결론적으로" D-1 (총 4회)
     [S1] A-1 @88 번역투 · "문제에 대하여" A-1 (총 3회)
```

Score: 0–100 (lower = more AI-like). Severity weights S1=5, S2=2, S3=0.5.
`@124` is a character offset from file start — edit there directly.

## Rule categories (A–J)

| Code | Category |
|---|---|
| A | Translationese (`~에 대하여`, `~를 통해`) |
| B | Untranslated English terminology |
| C | Structure & layout (`먼저–반면–결국`, `1) 2) 3)`) |
| D | AI signature phrases (`결론적으로`, `시사하는 바가 크다`) |
| E | Rhythm & sentence-length uniformity |
| F | Excess modification (`-성/-적/-화`) |
| G | Hedging (`~로 보인다`, `양쪽 모두`) |
| H | Connective spam (`또한`, `나아가`, `게다가`) |
| I | Dummy nouns & endings (`~한 것이다`, `주목할 점은`) |
| J | Visual decoration (bold every sentence, em-dash overuse) |

## Genre guard

Technical docs (code fences, tables, inline code) naturally contain these patterns, so
format-driven rules are skipped automatically for them.

## Measured separation

| Sample | Score |
|---|---|
| AI-written sample | **100** 🔴 |
| Hand-written sample | **0** 🟢 |
| Real project README | **18** 🟢 |
| Real skill document | **21** 🟢 |

Human writing is not flagged; AI writing is.

## Rule source / license

Rules derive from [`epoko77-ai/im-not-ai`](https://github.com/epoko77-ai/im-not-ai)
`docs/en/taxonomy.md` (v2.0.1, **MIT**). This repo ships a curated subset with
**conservative thresholds** to reduce false positives.
See [`references/CURATION.md`](skills/korean-ai-tell-check/references/CURATION.md).

This repository is MIT licensed.
