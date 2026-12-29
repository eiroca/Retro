# Proposal

## Why

The language directories currently do not give readers a compact view of what each language contains. `en/README.md` only links to the two main English sections, while `it/` and `ia/` have no README at all. Readers also cannot see the Interlingua landing content from the root README, which limits the usefulness of the repository's default entry point.

## What Changes

- Give every language directory (`en/`, `it/`, `ia/`) a `README.md` written in that directory's language.
- Add to each language README an index of the first two directory levels beneath that language directory, with one summary of at most one line for every indexed entry.
- In `en/README.md`, index the existing two levels of English content (`cpu/` with `65xx/` and `z80xx/`, `computer_8bit/` with `Apple/`, `CPM/`, and `DAI/`, plus `CPU_templates/`), keeping the existing language section.
- Create `it/README.md` in Italian and `ia/README.md` in Interlingua. Until local translated documents exist, their indices contain no entries and do not link to another language's documents.
- Update the root `README.md` so that, in addition to its first language-selection section, it reproduces the content of `ia/README.md`: the same H1 title and the remaining body immediately after the language section.
- Modify the existing language-directory requirement so localized README navigation and summaries are allowed while technical documentation remains untranslated.
- **BREAKING**: None.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `multilingual-repository-layout`: Updates the placeholder-language requirement to allow localized landing READMEs, adds the two-level index and per-entry summary requirements for language READMEs, and adds the requirement that the root README mirrors the Interlingua README content.

## Impact

Affected files:

- `README.md`
- `en/README.md`
- `it/README.md` (new)
- `ia/README.md` (new)
- `it/.gitkeep` and `ia/.gitkeep` (can be removed once localized READMEs exist)

Existing technical documentation under `en/` is not translated or modified. Only README navigation, headings, and summaries are added or updated.
