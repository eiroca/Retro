# multilingual-repository-layout Specification

## Purpose

Defines the language-based repository layout and the multilingual README entry point so readers can select English, Italian, or Interlingua without mixing language content.

## Requirements

### Requirement: Top-level language directories
The repository SHALL contain top-level directories `en/`, `it/`, and `ia/` for English, Italian, and Interlingua. Existing documentation and supporting assets SHALL reside under `en/`; language-neutral metadata may remain at the root. Inside each language tree, computer documentation SHALL use `RetroComputer/` and CPU documentation SHALL use `RetroCPU/`, with non-Markdown templates at `en/RetroCPU/CPU_templates/`.

#### Scenario: Language directories exist
- **WHEN** a reader inspects the repository root
- **THEN** directories `en/`, `it/`, and `ia/` exist at the first level

#### Scenario: Existing documentation located under English directory
- **WHEN** a reader browses the repository for existing CPU and 8-bit computer documentation and assets
- **THEN** those documents and supporting files are found under `en/RetroComputer/` and `en/RetroCPU/`, including the templates under `en/RetroCPU/CPU_templates/`, while `it/RetroCPU/` and `ia/RetroCPU/` contain no copies of the non-Markdown templates

### Requirement: Repository README starts with language selection
The root `README.md` SHALL have, as its first section after the title, a section indicating that the repository is multilingual. That section SHALL list languages in the order English (`en`), Italiano (`it`), and Interlingua (`ia`), showing each ISO 639-1 code and linking each entry to its top-level language directory.

#### Scenario: First section lists languages in required order
- **WHEN** a reader opens the root `README.md`
- **THEN** the first section after the title identifies the repository as multilingual and lists English (`en`), Italiano (`it`), and Interlingua (`ia`) in that order

#### Scenario: Language entries link to language directories
- **WHEN** a reader selects a language entry in the root README
- **THEN** the link targets the corresponding top-level `en/`, `it/`, or `ia/` directory

### Requirement: English landing page preserves navigation
The `en/README.md` SHALL present the repository introduction and links to the English documentation under `en/`, with the multilingual language section as its first section after the title. Its navigation links SHALL resolve after the directory reorganization.

#### Scenario: English landing page links resolve
- **WHEN** a reader follows the `RetroCPU/` or `RetroComputer/` link from `en/README.md`
- **THEN** the target exists under `en/` and the documentation is reachable

#### Scenario: Existing English document content remains unchanged
- **WHEN** moved English CPU and computer documents are compared before and after the reorganization
- **THEN** their technical content is preserved except for link and navigation updates required by the renamed paths

### Requirement: Language README two-level index with summaries
Each language `README.md` SHALL include an index of content directories up to two levels beneath its language directory. Entries for non-translated resources absent from that language directory SHALL link to their corresponding source under `en/`. Every indexed entry SHALL link to its target and SHALL include a summary of at most one line.

#### Scenario: English README indexes two levels
- **WHEN** a reader opens `en/README.md`
- **THEN** the index lists `RetroCPU/` with `65xx/`, `z80xx/`, and `CPU_templates/`, and `RetroComputer/` with `Apple/`, `CPM/`, and `DAI/`, each with a resolving link and a one-line summary

#### Scenario: Each indexed entry has a one-line summary
- **WHEN** the index entries in any language README are inspected
- **THEN** every entry includes a summary contained on a single line

#### Scenario: Empty local content uses an empty index
- **WHEN** `it/` or `ia/` contains no local content directories
- **THEN** its README index has no entries and presents a localized empty-index message

#### Scenario: Non-translated resource entry links to English source
- **WHEN** a translated language README indexes a non-translated resource such as `RetroCPU/CPU_templates/`
- **THEN** the entry links to the corresponding path under `en/` and includes a one-line summary in the README's language

### Requirement: Root README mirrors the Interlingua README body
The root `README.md` SHALL match `ia/README.md`: the same H1, the required language-selection section immediately after that H1, and all remaining `ia/README.md` content after that section. The root README SHALL NOT duplicate the language-selection section when `ia/README.md` contains it.

#### Scenario: Root README contains the Interlingua content
- **WHEN** the root `README.md` is compared with `ia/README.md`
- **THEN** both files have the same H1 and content, with the language-selection section appearing exactly once immediately after the H1

#### Scenario: Interlingua README changes stay mirrored
- **WHEN** the content of `ia/README.md` is updated
- **THEN** the root `README.md` matches the updated Interlingua README content
