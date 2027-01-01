# 0001: Evaluate listing the .marrow model format

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision. In a post dated 2027-01-01, An (`anxuanng`) presents `.marrow`, a model format written in Blood. The post claims that:

- a 22 GB Qwen3.5 35B A3B model runs in 4.43 GB of VRAM on an RTX 3060;
- a warm load takes 0.99 s instead of 114.6 s (116x), using zero-copy `mmap`, with exact token parity;
- one 1.39 MB Blood binary trains, serves and packs models, with no `unsafe` code in its core.

These performance claims come from the author and have not been verified here.

The post links no repository, but the README of `codepawl/marrow` (MIT, v0.3.8 when read) documents the `.marrow` format and reports the same 116x figure. It explains that this is warm loading alone, from one run per case, and that the same test took 170.00 s instead of 189.87 s from a cold start.

`codepawl/marrow` is not in this list. Six unrelated projects named Marrow already are: `baenv`, `DomGrieco`, `pathei-kosmos`, `defrag-au`, `MarrowMC` and `brianmichel`.

The item is tagged for the machines delphi, bosgame and evo-x3. Nothing in this repo is specific to a machine, so the tags only say where a trial run could happen.

## Decision

Proposal: evaluate `codepawl/marrow` for a list entry. It would touch:

- `README.md`, probably under "AI and coding agents";
- the generated data that follows the list (`BLOOD_LOC.md`, `site/public/catalog.json`).

Nothing is added to the list with this record. Whether an entry belongs in this fork or upstream in `ExtraBinoss/awesome-blood` is also open.

## Consequences

- **Expected benefit:** readers find a Blood inference runtime with its own pack format.
- **Risk:** a seventh Marrow entry is easy to confuse with the others, and a description that repeats the post's speed figures would present unverified numbers as fact.
- **To check or measure before accepting:**
  - the published build runs and can pack and load a model on at least one of the tagged machines;
  - load time and VRAM use on that machine, if the entry is to mention either;
  - the entry meets `CONTRIBUTING.md`: one short sentence, no performance claim, a name that stands apart from the other six.

## Sources

- Post: https://x.com/anxuanng/status/2139011827766100193
- Repository and README: https://github.com/codepawl/marrow
