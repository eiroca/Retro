# dai-reference-documentation Specification

## Purpose

Defines a shared reference register for DAI documentation and the rules for integrating and attributing external source material without duplicating existing technical content.

## Requirements

### Requirement: DAI reference register
The repository SHALL provide `en/computer_8bit/DAI/REFERENCE.md` as the canonical reference register for DAI documentation, with a stable heading anchor per entry. Each entry SHALL include a title, a source locator (URL or citation), applicable date metadata, and a `Used in` line. The register SHALL include the Electrickery DAI page, DAInamic 18 (October 1983), and the DAI documentation inventory, and accept future entries.

#### Scenario: Register contains the Electrickery page
- **WHEN** a reader opens `en/computer_8bit/DAI/REFERENCE.md`
- **THEN** the file lists the Electrickery DAI page with its URL and a linkable entry anchor

#### Scenario: Register contains the ROM index source
- **WHEN** a reader looks for the source of `en/computer_8bit/DAI/Firmware1.1.md`
- **THEN** `REFERENCE.md` lists `DAInamic 18 (October 1983)` with its citation, publication date, and a linkable entry anchor

#### Scenario: Register contains the DAI documentation inventory
- **WHEN** a reader looks for the documentation supplied with the DAI
- **THEN** `REFERENCE.md` contains the moved documentation list under a linkable entry

#### Scenario: Future references can be added
- **WHEN** a new external source is needed by the DAI documentation
- **THEN** it can be added as another entry in `REFERENCE.md` without restructuring existing entries

### Requirement: External content attributed through the register
Information integrated into the DAI documentation from an external page SHALL cite the corresponding `REFERENCE.md` entry, while preserving the original source attributions stated on that page (such as manuals and magazine issues).

#### Scenario: DCE-bus page keeps its reference
- **WHEN** a reader reads `en/computer_8bit/DAI/DCE.md`
- **THEN** the document links to the Electrickery entry in `REFERENCE.md` and retains the original manual and magazine attribution

#### Scenario: Main DAI page sections keep their references
- **WHEN** a reader reads the converted storage options section in `en/computer_8bit/DAI/DAI.md`
- **THEN** that section links to the Electrickery entry in `REFERENCE.md` and retains its original DAInamic attribution

#### Scenario: Firmware page opens with its reference
- **WHEN** a reader opens `en/computer_8bit/DAI/Firmware1.1.md`
- **THEN** the first lines after the title identify and link to the `DAInamic 18 (October 1983)` entry in `REFERENCE.md`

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
- **THEN** the DCE-bus specifications are added to `DCE.md`, the storage option comparison is added to `DAI.md`, and the documentation list is placed in `REFERENCE.md`

### Requirement: New DAI pages are reachable from navigation
The DAI language READMEs SHALL link to the `DCE.md`, `Firmware1.1.md`, and `REFERENCE.md` documents in the same language tree, and the main DAI page SHALL link to the local `DCE.md` and `Firmware1.1.md`.

#### Scenario: DAI README indexes new pages
- **WHEN** a reader opens `en/computer_8bit/DAI/README.md`, `it/computer_8bit/DAI/README.md`, or `ia/computer_8bit/DAI/README.md`
- **THEN** each README contains links to its local `DCE.md`, `Firmware1.1.md`, and `REFERENCE.md`

#### Scenario: Main page links to the firmware page
- **WHEN** a reader reads the ROM index section or bottom navigation of `en/computer_8bit/DAI/DAI.md`
- **THEN** `DAI.md` links to `Firmware1.1.md` instead of containing the firmware ROM index tables

### Requirement: Firmware ROM index page
The repository SHALL provide `en/computer_8bit/DAI/Firmware1.1.md` containing the ROM index content moved from the `ROM ROM_Index` section of `DAI.md`, including all bank tables. Its first lines after the title SHALL identify the source reference, and `DAI.md` SHALL keep only a brief pointer to the page.

#### Scenario: Firmware page contains the ROM index
- **WHEN** a reader opens `en/computer_8bit/DAI/Firmware1.1.md`
- **THEN** the document contains the bank 0 to bank 3 ROM index tables previously in `DAI.md`

#### Scenario: ROM index is not duplicated in DAI.md
- **WHEN** `en/computer_8bit/DAI/DAI.md` is inspected
- **THEN** it no longer contains the full ROM index tables and instead links to `Firmware1.1.md`

### Requirement: Documentation inventory in the reference register
The documentation list previously in the `Documentation` section of `DAI.md` SHALL be stored in `REFERENCE.md` as an entry containing the same list items. `DAI.md` SHALL link to that reference entry instead of duplicating the list.

#### Scenario: Documentation list lives in REFERENCE.md
- **WHEN** a reader opens `en/computer_8bit/DAI/REFERENCE.md`
- **THEN** the DAI documentation entry preserves the manual, magazine, schematic, firmware manual, and miscellaneous copy items from the original list

#### Scenario: DAI page links to the documentation entry
- **WHEN** a reader reads the documentation reference in `en/computer_8bit/DAI/DAI.md`
- **THEN** `DAI.md` links to the DAI documentation entry in `REFERENCE.md` without repeating its list

### Requirement: Consistent reference entry format
Every entry in `REFERENCE.md` SHALL use an H2 heading followed by metadata bullet lines in a consistent order: `- URL: <...>` when online, `- Citation: ...` when printed or offline, `- Published: ...`, `- Accessed: YYYY-MM-DD`, and `- Used in: <relative links>`. Each entry SHALL include at least one source locator (`URL` or `Citation`) and a `Used in` line; optional descriptive bullets MAY follow the metadata.

#### Scenario: Online reference follows the entry format
- **WHEN** a `REFERENCE.md` entry describes a web source
- **THEN** its metadata bullets use the agreed order and include a `URL:` line and a `Used in:` line with relative Markdown links

#### Scenario: Offline reference follows the entry format
- **WHEN** a `REFERENCE.md` entry describes a magazine or printed source
- **THEN** its metadata bullets use the agreed order, include a `Citation:` line instead of a URL, and include a `Used in:` line with relative Markdown links

#### Scenario: Guidelines document the same reference style
- **WHEN** a contributor reads the repository guidelines and the `dai-reference-documentation` specification
- **THEN** both describe the same uniform `REFERENCE.md` entry format for newly added references
