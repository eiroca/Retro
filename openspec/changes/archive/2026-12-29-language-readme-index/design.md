# Design

## Context

The repository has top-level language directories `en/`, `it/`, and `ia/`. `en/README.md` currently has a language section and two navigation links; `it/` and `ia/` contain only `.gitkeep`. The root `README.md` has the language section and a short description, but does not expose the Interlingua landing content. The existing layout spec is `multilingual-repository-layout`; this change modifies it. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**

- Give each language directory a usable landing page with a two-level content index and a one-line summary per indexed entry.
- Keep Italian and Interlingua landing pages limited to local content and localized navigation until technical documents are translated.
- Make the root README present the Interlingua README content after its required language section.
- Keep all existing technical documentation unchanged.

**Non-Goals:**

- Translating technical documentation under `en/`.
- Generating READMEs automatically from the filesystem.
- Adding a build step or documentation tooling.
- Adding a language selector to `it/README.md` or `ia/README.md` unless one is later required.

## Decisions

### Index directory entries up to depth two

For each language directory, the index covers content directories at depth one and depth two relative to that language root. Files (including nested README files), `.gitkeep`, and hidden files are not indexed. Each directory at both levels is a nested list entry with a resolving link and a one-line summary.

For `en/`, the indexed tree is:

- `cpu/` → `65xx/`, `z80xx/`
- `computer_8bit/` → `Apple/`, `CPM/`, `DAI/`
- `CPU_templates/`

`en/README.md` keeps its required language section first and retains the existing introductory sentence. Its index replaces the previous flat two-link list with the nested two-level index.

Alternative considered: recursively indexing every file. Rejected because the requirement is limited to the first two levels and directory landing pages already provide deeper navigation.

### One-line summary per indexed entry

Each index entry uses a single Markdown list line containing the link and a summary of at most one line, for example `- [cpu/](cpu/) — CPU families and architecture notes.` Second-level entries are nested and follow the same format. A summary must not wrap onto a second source line. This applies to both top-level and second-level directories.

### Language-specific READMEs with local-only placeholder indices

Create `it/README.md` with Italian headings and empty-state text, and `ia/README.md` with Interlingua headings and empty-state text. Because neither directory currently has content subdirectories, both indices contain zero entries and no links to `en/` documents. Remove `it/.gitkeep` and `ia/.gitkeep` once the READMEs make those directories non-empty.

The `en/README.md` content remains in English. The localized READMEs translate only headings, navigation terms, and the empty-index message; technical documentation is not translated.

Alternative considered: have `it/` and `ia/` index the existing English documents. Rejected because the user chose local-only indices; cross-language links would make an empty translation look populated.

### Root README mirrors the ia README body

The root `README.md` uses the same H1 as `ia/README.md`. Immediately after that H1 it places the required language-selection section, and after that section it reproduces the entire body of `ia/README.md` verbatim (everything after the Interlingua H1). The `ia/README.md` file does not contain its own language section, so the root does not duplicate it. `ia/README.md` is the canonical source for the Interlingua content; any future edit must be mirrored in the root.

Alternative considered: link from the root to `ia/README.md` instead of reproducing its content. Rejected because the requirement is to show the Interlingua content directly on the root landing page, and GitHub Markdown has no include mechanism.

## Risks / Trade-offs

- [Root README drifts from `ia/README.md`] → The spec requires exact body mirroring, and the verification task compares the two files after every content change.
- [Index becomes stale when directories are added or removed] → Keep the index manual for now and verify the indexed directory set against the actual depth-two tree before finishing the change.
- [Interlingua or Italian navigation wording may need refinement] → Keep placeholders minimal and review localized headings/summaries during implementation.
- [Empty `it/` and `ia/` indices provide little content] → Accepted because those languages have no translated documents yet; the empty index makes that state explicit.

## Migration Plan

1. Update `en/README.md` with the nested two-level index and one-line summaries while preserving its language section and introduction.
2. Create `it/README.md` and `ia/README.md` with localized empty indices; remove the corresponding `.gitkeep` files.
3. Rewrite the root `README.md` to use the same H1 as `ia/README.md`, immediately followed by the required language section, then the exact `ia/README.md` body.
4. Verify all index links, two-level coverage, one-line summaries, empty placeholder indices, root-to-`ia` body equality, and OpenSpec validation.
5. Rollback is a normal Git revert of the README changes; no generated files or runtime state are involved.
