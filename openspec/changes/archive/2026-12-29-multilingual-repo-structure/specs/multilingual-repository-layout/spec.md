# Spec Delta

## Purpose

Defines the language-based repository layout and the multilingual README entry point so readers can select English, Italian, or Interlingua without mixing language content.

## ADDED Requirements

### Requirement: Top-level language directories
The repository SHALL contain top-level directories `en/`, `it/`, and `ia/` corresponding to English, Italian, and Interlingua. Existing documentation and its supporting assets SHALL reside under `en/`; language-neutral repository metadata may remain at the repository root.

#### Scenario: Language directories exist
- **WHEN** a reader inspects the repository root
- **THEN** directories `en/`, `it/`, and `ia/` exist at the first level

#### Scenario: Existing documentation located under English directory
- **WHEN** a reader browses the repository for the existing CPU and 8-bit computer documentation
- **THEN** those documents and their supporting files are found under `en/` with their previous internal directory structure preserved

### Requirement: Language directories without fabricated translations
The `it/` and `ia/` directories SHALL exist in version control even when they contain no translated content, and this change SHALL NOT add translated documentation to either directory.

#### Scenario: Italian and Interlingua directories are placeholders
- **WHEN** the repository is inspected before translations are authored
- **THEN** `it/` and `ia/` exist and contain no translated documentation files

### Requirement: Repository README starts with language selection
The root `README.md` SHALL have, as its first section after the title, a section indicating that the repository is multilingual. That section SHALL list languages in the order English (`en`), Italiano (`it`), and Interlingua (`ia`), showing each ISO 639-1 code and linking each entry to its top-level language directory.

#### Scenario: First section lists languages in required order
- **WHEN** a reader opens the root `README.md`
- **THEN** the first section after the title identifies the repository as multilingual and lists English (`en`), Italiano (`it`), and Interlingua (`ia`) in that order

#### Scenario: Language entries link to language directories
- **WHEN** a reader selects a language entry in the root README
- **THEN** the link targets the corresponding top-level `en/`, `it/`, or `ia/` directory

### Requirement: English landing page preserves navigation
The `en/README.md` SHALL present the existing repository introduction and links to the English documentation under `en/`, with the multilingual language section as its first section after the title.

#### Scenario: English landing page links resolve
- **WHEN** a reader follows the CPU or 8-bit computer link from `en/README.md`
- **THEN** the target exists under `en/` and the existing documentation is reachable

#### Scenario: Existing English document content remains unchanged
- **WHEN** the existing English documentation is compared before and after the reorganization
- **THEN** its text is unchanged and its internal relative links continue to resolve
