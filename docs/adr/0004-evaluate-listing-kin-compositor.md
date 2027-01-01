# 0004: Evaluate listing the Kin Wayland compositor

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision. In a post dated 2026-12-31, Alex Spinu (`alspinu`) presents Kin, a Wayland compositor written in Blood with a computer-use engine. The post claims that:

- its custom Wayland protocol, Cannula, was first written in Rust and then rewritten in Blood;
- it works through AT-SPI2, with optional small local or cloud models;
- it is built around plugins, and its core models take less than 100 MB.

The claims come from the author and have not been verified here.

The post says an open-source release is still to come. A GitHub search on 2027-01-01 found no Kin repository.

## Decision

Proposal: evaluate Kin for a list entry after its source or another working public page is available. It would touch:

- `README.md`, under "Operating systems" or "Desktop apps";
- the generated data that follows the list (`BLOOD_LOC.md`, `site/public/catalog.json`).

It cannot be listed today, because `CONTRIBUTING.md` requires a working public page with enough information to try or understand the project. Nothing is added to the list with this record.

## Consequences

- **Expected benefit:** readers find a Blood compositor with computer use built in, next to the Wayland projects already listed.
- **Risk:** the release may slip, or the license and scope may differ from the post.
- **To check or measure before accepting:**
  - a public repository exists, with a license;
  - it builds and starts a session on a current Linux system;
  - the computer-use engine completes a simple task without a cloud model;
  - the size of the core models, if the entry is to mention it.

## Sources

- Post: https://x.com/alspinu/status/2138701143895126323
