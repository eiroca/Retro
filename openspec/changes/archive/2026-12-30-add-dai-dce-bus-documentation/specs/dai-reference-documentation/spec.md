# Spec Delta

## Purpose

Defines a shared reference register for DAI documentation and the rules for integrating and attributing external source material without duplicating existing technical content.

## ADDED Requirements

### Requirement: DAI reference register
The repository SHALL provide `en/computer_8bit/DAI/REFERENCE.md` as the canonical list of external sources used by the DAI documentation. Each entry SHALL contain a title, the source URL, and a stable Markdown anchor usable by citations. The register SHALL include the Electrickery DAI page (`https://electrickery.nl/comp/dai/daidiv.html`) and SHALL accept additional entries for future sources.

#### Scenario: Register contains the Electrickery page
- **WHEN** a reader opens `en/computer_8bit/DAI/REFERENCE.md`
- **THEN** the file lists the Electrickery DAI page with its URL and a linkable entry anchor

#### Scenario: Future references can be added
- **WHEN** a new external source is needed by the DAI documentation
- **THEN** it can be added as another entry in `REFERENCE.md` without restructuring existing entries

### Requirement: External content attributed through the register
Information integrated into the DAI documentation from an external page SHALL cite the corresponding `REFERENCE.md` entry, while preserving the original source attributions stated on that page (such as manuals and magazine issues).

#### Scenario: DCE-bus page keeps its reference
- **WHEN** a reader reads `en/computer_8bit/DAI/DCE.md`
- **THEN** the document links to the Electrickery entry in `REFERENCE.md` and retains the original manual and magazine attribution

#### Scenario: Main DAI page sections keep their references
- **WHEN** a reader reads the converted storage options and documentation sections in `en/computer_8bit/DAI/DAI.md`
- **THEN** those sections link to the Electrickery entry in `REFERENCE.md` and retain their original DAInamic attribution

### Requirement: Dedicated DCE-bus page and main-page summary
The repository SHALL provide `en/computer_8bit/DAI/DCE.md` with the DCE-bus specifications (modes, port usage, and card pinout), and `en/computer_8bit/DAI/DAI.md` SHALL include only a brief DCE-bus description with a relative link to `DCE.md` instead of duplicating the full specifications.

#### Scenario: DCE-bus specifications live in DCE.md
- **WHEN** a reader opens `en/computer_8bit/DAI/DCE.md`
- **THEN** the document contains the DCE-bus overview, operating modes, port A/B/C usage, and pinout table from the Electrickery page

#### Scenario: Main page links to the DCE-bus page
- **WHEN** a reader reads the DCE-bus mention in `en/computer_8bit/DAI/DAI.md`
- **THEN** the main page gives a brief description and a relative link to `DCE.md` without repeating the full pinout and port specification

### Requirement: Only missing source information is added
Before adding material from an external DAI page, the existing DAI documentation SHALL be checked for the same information. Already documented facts SHALL NOT be duplicated, and only missing content SHALL be added in a matching Markdown structure.

#### Scenario: Existing facts are not duplicated
- **WHEN** the Electrickery DAI page is compared with the existing content under `en/computer_8bit/DAI/`
- **THEN** facts already present (such as the 8255 PIO mapping at `FE00-FEFF`) are left unchanged rather than repeated

#### Scenario: Missing page material is integrated
- **WHEN** the Electrickery DAI page contains material absent from the existing DAI documentation
- **THEN** the DCE-bus specifications are added to `DCE.md`, and the storage option comparison and documentation list are added to `DAI.md`

### Requirement: New DAI pages are reachable from navigation
The DAI language READMEs SHALL link to the `DCE.md` and `REFERENCE.md` documents in the same language tree, and the main DAI page SHALL link to the local `DCE.md`.

#### Scenario: DAI README indexes new pages
- **WHEN** a reader opens `en/computer_8bit/DAI/README.md`, `it/computer_8bit/DAI/README.md`, or `ia/computer_8bit/DAI/README.md`
- **THEN** each README contains links to its local `DCE.md` and `REFERENCE.md`
