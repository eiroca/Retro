# Proposal

## Why

The DAI Personal Computer documentation under `en/computer_8bit/DAI/` lacks the DCE-bus description, storage option comparison, and documentation list published on the Electrickery DAI page (`https://electrickery.nl/comp/dai/daidiv.html`). It also has no central list of external sources, so new references cannot be tracked consistently.

## What Changes

- Convert the content of `https://electrickery.nl/comp/dai/daidiv.html` to Markdown and check whether each piece of information already exists under `en/computer_8bit/DAI/`.
- Create `en/computer_8bit/DAI/DCE.md` containing the DCE-bus specifications from the source page: overview, basic and DCE operating modes, port A/B/C usage, card pinout table, and the breadboard image reference.
- Add to `en/computer_8bit/DAI/DAI.md` a brief DCE-bus description with a link to `DCE.md`, plus the missing storage option comparison and documentation list.
- Preserve the original attribution for each converted section by citing an entry in `REFERENCE.md`.
- Create `en/computer_8bit/DAI/REFERENCE.md` as the canonical register of external references for the DAI documentation, starting with the Electrickery DAI page URL and structured so future references can be appended.
- Link `DCE.md` and `REFERENCE.md` from the DAI language READMEs (`en/`, `it/`, `ia/`).
- Add Italian and Interlingua counterparts of the new and changed Markdown documents, keeping the repository translation policy and cross-language link rules.
- **BREAKING**: None.

## Capabilities

### New Capabilities

- `dai-reference-documentation`: Defines how DAI external sources are converted into the DAI Markdown documentation, how the DCE-bus page and its main-page summary are kept aligned, how sources are attributed through a shared reference register, and how these documents are kept in sync across translations.

### Modified Capabilities

None.

## Impact

Affected documentation:

- `en/computer_8bit/DAI/DCE.md` (new)
- `en/computer_8bit/DAI/DAI.md`
- `en/computer_8bit/DAI/REFERENCE.md` (new)
- `en/computer_8bit/DAI/README.md`
- `it/computer_8bit/DAI/DCE.md` (new), `it/computer_8bit/DAI/DAI.md`, `it/computer_8bit/DAI/REFERENCE.md` (new), `it/computer_8bit/DAI/README.md`
- `ia/computer_8bit/DAI/DCE.md` (new), `ia/computer_8bit/DAI/DAI.md`, `ia/computer_8bit/DAI/REFERENCE.md` (new), `ia/computer_8bit/DAI/README.md`
- `openspec/specs/dai-reference-documentation/spec.md` (new)

No source code or non-Markdown asset is modified. The remote page image is linked by its source URL rather than copied into the repository.
