# Spec Delta

## MODIFIED Requirements

### Requirement: Top-level language directories
The repository SHALL contain top-level directories `en/`, `it/`, and `ia/` for English, Italian, and Interlingua. Existing documentation and supporting assets SHALL reside under `en/`; language-neutral metadata may remain at the root. Inside each language tree, computer documentation SHALL use `RetroComputer/` and CPU documentation SHALL use `RetroCPU/`, with non-Markdown templates at `en/RetroCPU/CPU_templates/`.

#### Scenario: Language directories exist
- **WHEN** a reader inspects the repository root
- **THEN** directories `en/`, `it/`, and `ia/` exist at the first level

#### Scenario: Existing documentation located under English directory
- **WHEN** a reader browses the repository for existing CPU and 8-bit computer documentation and assets
- **THEN** those documents and supporting files are found under `en/RetroComputer/` and `en/RetroCPU/`, including the templates under `en/RetroCPU/CPU_templates/`, while `it/RetroCPU/` and `ia/RetroCPU/` contain no copies of the non-Markdown templates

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
