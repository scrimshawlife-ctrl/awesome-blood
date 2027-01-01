# 0002: Evaluate listing Bloodlathe

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision. In a post dated 2026-12-31, Sean Stobo presents Bloodlathe and claims that it turns one picture into a painted, rigged 3D character with procedural animation, and that it is written in Blood.

The repository, `Sstobo/bloodlathe` (MIT), describes an early trial that changes fast. According to its README it writes `.glb` files, needs neither a 3D AI model nor a GPU to build a character, relies on a separate image maker, and supports Windows only experimentally through WSL 2. The viewer page ships without its full source. GitHub reports JavaScript as the repository's main language.

The claims come from the author and have not been verified here. Bloodlathe is not in this list today.

## Decision

Proposal: evaluate Bloodlathe for a list entry. It would touch:

- `README.md`, under "Creative tools" or "Game engines and tools";
- the generated data that follows the list (`BLOOD_LOC.md`, `site/public/catalog.json`).

Nothing is added to the list with this record. Whether an entry belongs in this fork or upstream in `ExtraBinoss/awesome-blood` is also open.

## Consequences

- **Expected benefit:** readers find a character tool that does not need a 3D generation model.
- **Risk:** the project is young, so an entry may go stale quickly. `CONTRIBUTING.md` asks for a meaningful component written in Blood, and the repository is mostly JavaScript by GitHub's count.
- **To check or measure before accepting:**
  - which part is written in Blood, and how many lines it has;
  - that a new user can build one character from one picture by following the README;
  - that the resulting `.glb` opens in an independent viewer with its rig intact.

## Sources

- Post: https://x.com/sean_stobo27890/status/2138445221067431964
- Repository: https://github.com/Sstobo/bloodlathe
