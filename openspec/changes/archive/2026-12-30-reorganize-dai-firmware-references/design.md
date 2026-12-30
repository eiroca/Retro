# Design

## Context

`en/computer_8bit/DAI/DAI.md` currently contains the large `ROM ROM_Index` section (four bank tables) and a `Documentation` section that lists manuals, magazines, schematics, and other documents supplied with the DAI. `REFERENCE.md` currently holds a single web-source entry for the Electrickery page, and the previous change established that external material must be attributed through that register. The repository guidelines live in `AGENTS.md`, while behavioral rules live in `openspec/specs/dai-reference-documentation/spec.md`.

## Goals / Non-Goals

**Goals:**

- Move the ROM index tables into `Firmware1.1.md` with the data source stated in the first lines.
- Move the documentation inventory into `REFERENCE.md` and remove its duplicate from `DAI.md`.
- Give all reference entries one predictable structure that works for online and offline sources.
- Keep navigation, translations, and guidelines consistent with the moved content.

**Non-Goals:**

- Changing ROM index data, bank addresses, or descriptions while moving them.
- Adding new reference sources beyond those requested (DAInamic 18 and the documentation inventory).
- Changing the DCE-bus or storage sections beyond links affected by navigation.

## Decisions

### Firmware1.1.md carries the ROM index verbatim with a leading reference

`en/computer_8bit/DAI/Firmware1.1.md` starts with an H1 title, then the source reference line linking to the new `DAInamic 18 (October 1983)` entry in `REFERENCE.md`, then the original credit line and the four bank tables (`__BANK 0` to `__BANK 3`) unchanged. In `DAI.md`, the `ROM ROM_Index` section is removed and replaced by a short `## ROM Index` section linking to `Firmware1.1.md`. The pre-existing bottom `[ROM Index](ROM_Index.md)` link in `DAI.md` is updated to `Firmware1.1.md` so navigation points at the real page.

Alternative considered: keeping the ROM index in `DAI.md` and duplicating it in `Firmware1.1.md`. Rejected because duplicating large tables would drift and the user asked to move the content.

### Uniform reference entry format supports online and offline sources

`REFERENCE.md` entries use an H2 heading and bullet metadata in this fixed order when applicable:

1. `- URL: <...>` for web sources
2. `- Citation: ...` for printed/offline sources
3. `- Published: ...`
4. `- Accessed: YYYY-MM-DD`
5. `- Used in: <relative links>`

Each entry must have at least a locator (`URL` or `Citation`) and a `Used in` line. Optional descriptive bullets or lists may follow the metadata. The existing Electrickery entry already matches this style. The new DAInamic 18 entry uses `Citation:` and `Published:`; the DAI documentation entry uses `Citation:` and `Used in:` followed by the preserved documentation list.

Alternative considered: requiring a URL on every entry. Rejected because magazines, manuals, and schematics have no URL and would be forced into an inconsistent format.

### Documentation inventory becomes a single reference entry

The entire `Documentation` content from `DAI.md` moves into `REFERENCE.md` under `## DAI documentation`, preserving its five list items verbatim. `DAI.md` keeps only a brief `## Documentation` pointer linking to `REFERENCE.md#dai-documentation`. The `Used in:` metadata of the entry points to `DAI.md` because that page is the navigation entry point for the inventory.

### Guidelines are updated in both the spec and AGENTS.md

The authoritative requirement is added to the `dai-reference-documentation` spec via this change's delta. `AGENTS.md` also gains the new capability in its authoritative spec list and a short reference-style section that mirrors the same metadata order, so agents reading the repository guide apply the style when adding new references. The detailed rules remain authoritative in the spec.

### Translations mirror the move

`it/computer_8bit/DAI/` and `ia/computer_8bit/DAI/` receive translated `Firmware1.1.md` files, updated `REFERENCE.md` entries (same metadata field names and order, translated citations/descriptions), updated `DAI.md` summaries/links, and README links. Code-like identifiers, bank headings, hex addresses, and link targets stay intact; anchors point to the translated `REFERENCE.md` headings inside the same language tree.

## Risks / Trade-offs

- Moving large tables can drop rows or break code blocks → Task verification compares the moved bank tables against the original section and checks fenced/inline structure.
- Translated heading anchors differ from English → Each translated document links to its local `REFERENCE.md` translated anchor and verifies the link resolves.
- Metadata order can drift in future entries → The spec and `AGENTS.md` both state the order, and validation/task checks inspect the bullet order.
- The old `ROM_Index.md` link is unresolved → It is updated to `Firmware1.1.md`; no new unresolved links are introduced.

## Migration Plan

1. Update `REFERENCE.md` and the guidelines, then create `Firmware1.1.md` and update `DAI.md` and `README.md`.
2. Mirror the same set under `it/` and `ia/`.
3. Verify links, translation coverage, entry metadata order, and OpenSpec strict validation; archive the change to sync the spec.
4. Rollback is a normal revert of documentation commits.
