# Spec Delta

## REMOVED Requirements

### Requirement: Language directories without fabricated translations
**Reason**: Italian and Interlingua directories now contain translated Markdown documentation and localized READMEs; the placeholder-only restriction is superseded by the `technical-documentation-translation` capability.

**Migration**: Replace the placeholder READMEs with translations of the corresponding English Markdown documents and allow language README entries to link to `en/` for non-translated resources.

## MODIFIED Requirements

### Requirement: Language README two-level index with summaries
Each language `README.md` SHALL include an index of content directories up to two levels beneath its language directory. Entries for non-translated resources absent from that language directory SHALL link to their corresponding source under `en/`. Every indexed entry SHALL link to its target and SHALL include a summary of at most one line.

#### Scenario: English README indexes two levels
- **WHEN** a reader opens `en/README.md`
- **THEN** the index lists `cpu/` with `65xx/` and `z80xx/`, `computer_8bit/` with `Apple/`, `CPM/`, and `DAI/`, and `CPU_templates/`, each with a resolving link and a one-line summary

#### Scenario: Each indexed entry has a one-line summary
- **WHEN** the index entries in any language README are inspected
- **THEN** every entry includes a summary contained on a single line

#### Scenario: Empty local content uses an empty index
- **WHEN** `it/` or `ia/` contains no local content directories
- **THEN** its README index has no entries and presents a localized empty-index message

#### Scenario: Non-translated resource entry links to English source
- **WHEN** a translated language README indexes a non-translated resource such as `CPU_templates/`
- **THEN** the entry links to the corresponding path under `en/` and includes a one-line summary in the README's language

### Requirement: Root README mirrors the Interlingua README body
The root `README.md` SHALL match `ia/README.md`: the same H1, the required language-selection section immediately after that H1, and all remaining `ia/README.md` content after that section. The root README SHALL NOT duplicate the language-selection section when `ia/README.md` contains it.

#### Scenario: Root README contains the Interlingua content
- **WHEN** the root `README.md` is compared with `ia/README.md`
- **THEN** both files have the same H1 and content, with the language-selection section appearing exactly once immediately after the H1

#### Scenario: Interlingua README changes stay mirrored
- **WHEN** the content of `ia/README.md` is updated
- **THEN** the root `README.md` matches the updated Interlingua README content
