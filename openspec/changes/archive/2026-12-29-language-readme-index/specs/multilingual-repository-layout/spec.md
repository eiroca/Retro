# Spec Delta

## MODIFIED Requirements

### Requirement: Language directories without fabricated translations
Each top-level language directory SHALL contain a `README.md` written in that directory's language. The `it/` and `ia/` READMEs SHALL contain only localized navigation and summaries for content inside their own directories and SHALL NOT introduce translated technical documentation or links to another language's documents.

#### Scenario: Italian and Interlingua directories are placeholders
- **WHEN** the repository is inspected before translations are authored
- **THEN** `it/` and `ia/` exist and contain no translated documentation files

#### Scenario: Each language directory has a localized README
- **WHEN** a reader opens a language directory
- **THEN** `en/README.md`, `it/README.md`, and `ia/README.md` exist and use English, Italian, and Interlingua respectively for headings and summaries

#### Scenario: Placeholder languages index only local content
- **WHEN** `it/` or `ia/` has no local technical documents
- **THEN** its README contains no links to documents in another language directory and records an empty index in its own language

## ADDED Requirements

### Requirement: Language README two-level index with summaries
Each language `README.md` SHALL include an index of content directories up to two levels beneath its language directory. Every indexed entry SHALL link to its target and SHALL include a summary of at most one line.

#### Scenario: English README indexes two levels
- **WHEN** a reader opens `en/README.md`
- **THEN** the index lists `cpu/` with `65xx/` and `z80xx/`, `computer_8bit/` with `Apple/`, `CPM/`, and `DAI/`, and `CPU_templates/`, each with a resolving link and a one-line summary

#### Scenario: Each indexed entry has a one-line summary
- **WHEN** the index entries in any language README are inspected
- **THEN** every entry includes a summary contained on a single line

#### Scenario: Empty local content uses an empty index
- **WHEN** `it/` or `ia/` contains no local content directories
- **THEN** its README index has no entries and presents a localized empty-index message

### Requirement: Root README mirrors the Interlingua README body
The root `README.md` SHALL keep its required language-selection section as the first section after the H1, SHALL use the same H1 as `ia/README.md`, and SHALL reproduce the entire body of `ia/README.md` after that section.

#### Scenario: Root README contains the Interlingua content
- **WHEN** the root `README.md` is compared with `ia/README.md`
- **THEN** the root README has the same H1, the language-selection section immediately after it, and then all of the `ia/README.md` body content without omissions

#### Scenario: Interlingua README changes stay mirrored
- **WHEN** the body of `ia/README.md` is updated
- **THEN** the root `README.md` contains the updated body content after its language-selection section
