# apple-documentation Specification

## Purpose

Defines the Apple 8-bit computer folder layout, initial model overview pages, and external reference register under `RetroComputer/Apple`.

## Requirements

### Requirement: Apple model folder layout
The repository SHALL organize Apple documentation under `en/RetroComputer/Apple/` with subfolders `AppleI/`, `Apple2/`, and `AppleIII`, with matching Markdown trees under `it/` and `ia/`. The existing Apple I document SHALL move into the `AppleI/` folder in each language tree, and the Apple README SHALL link to the three folders and the reference register.

#### Scenario: Model folders exist in every language tree
- **WHEN** a reader inspects `en/RetroComputer/Apple/`, `it/RetroComputer/Apple/`, and `ia/RetroComputer/Apple/`
- **THEN** each tree contains `AppleI/`, `Apple2/`, and `AppleIII` folders

#### Scenario: Apple I page is moved into AppleI
- **WHEN** a reader follows the Apple I link from the Apple README
- **THEN** the target document is inside the local `AppleI/` folder and resolves

#### Scenario: Apple README indexes the model folders and references
- **WHEN** a reader opens `README.md` under any `RetroComputer/Apple/` tree
- **THEN** it links to the local `AppleI/`, `Apple2/`, and `AppleIII` folders and to its local `REFERENCE.md`

### Requirement: Initial Apple model overview pages
Each Apple model folder SHALL contain a `README.md` in English with matching Italian and Interlingua translations. The body of each overview SHALL be a 20-30 line summary derived from the cited Wikipedia sources: `AppleI` covers the Apple I, `Apple2` covers the Apple ][, ][+, //e, //c, and IIGS, and `AppleIII` covers the Apple ///.

#### Scenario: Each model folder has a short overview
- **WHEN** the `README.md` files in `AppleI/`, `Apple2/`, and `AppleIII` are inspected in any language tree
- **THEN** each contains a 20-30 line overview of its assigned model or models

#### Scenario: Apple II overview covers all five models
- **WHEN** a reader opens `en/RetroComputer/Apple/Apple2/README.md`
- **THEN** the page summarizes the Apple ][, Apple ][+, Apple //e, Apple //c, and Apple IIGS

#### Scenario: Overviews cite the reference register
- **WHEN** an overview refers to information sourced from Wikipedia
- **THEN** it links to the corresponding entry in the local `REFERENCE.md`

### Requirement: Apple external reference register
The repository SHALL provide `en/RetroComputer/Apple/REFERENCE.md` as the canonical Apple reference register, with matching `it/` and `ia/` translations. It SHALL include H2 entries for the English Wikipedia articles on Apple I, Apple II, Apple II Plus, Apple IIe, Apple IIc, Apple IIGS, and Apple III, and accept future entries without restructuring existing ones.

#### Scenario: Register contains the seven Wikipedia articles
- **WHEN** a reader opens `en/RetroComputer/Apple/REFERENCE.md`
- **THEN** the register contains a linkable H2 entry for each of the seven Apple Wikipedia articles

#### Scenario: Future Apple sources can be added
- **WHEN** a new external source is needed by Apple documentation
- **THEN** it can be added as another H2 entry without restructuring existing entries

#### Scenario: Downloaded article copies are not committed
- **WHEN** the repository is inspected after adding the overview pages
- **THEN** no downloaded copies of the Wikipedia articles are stored in the repository and the register records their URLs and access dates instead

### Requirement: Apple reference entry format
Every Apple register entry SHALL use an H2 heading followed by metadata bullets in this order when present: `URL`, `Citation`, `Published`, `Accessed`, and `Used in`. Each entry SHALL include at least one source locator and a `Used in` line with relative links to the local overview pages using it.

#### Scenario: Online Wikipedia entry follows the format
- **WHEN** a Wikipedia entry in `en/RetroComputer/Apple/REFERENCE.md` is inspected
- **THEN** it has an `URL`, an `Accessed: 2026-12-31` metadata bullet, and a `Used in` line with a relative link to the local overview page

#### Scenario: Used in links resolve in each language
- **WHEN** a reader follows a `Used in` link from any language version of `REFERENCE.md`
- **THEN** the target is the corresponding overview page in the same language tree and resolves
