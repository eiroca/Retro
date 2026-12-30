# dai-reference-documentation Specification

## Purpose

Defines a shared reference register for DAI documentation and the rules for integrating and attributing external source material without duplicating existing technical content.

## Requirements

### Requirement: DAI reference register
The repository SHALL provide `en/computer_8bit/DAI/REFERENCE.md` as the canonical reference register for DAI documentation, with a stable heading anchor per entry. Each entry SHALL include a title, a source locator (URL or citation), applicable date metadata, and a `Used in` line. The register SHALL include the existing DAI sources and the `esp32-systems/dai` development documentation, and accept future entries.

#### Scenario: Register contains the Electrickery page
- **WHEN** a reader opens `en/computer_8bit/DAI/REFERENCE.md`
- **THEN** the file lists the Electrickery DAI page with its URL and a linkable entry anchor

#### Scenario: Register contains the ROM index source
- **WHEN** a reader looks for the source of `en/computer_8bit/DAI/Firmware1.1.md`
- **THEN** `REFERENCE.md` lists `DAInamic 18 (October 1983)` with its citation, publication date, and a linkable entry anchor

#### Scenario: Register contains the DAI documentation inventory
- **WHEN** a reader looks for the documentation supplied with the DAI
- **THEN** `REFERENCE.md` contains the moved documentation list under a linkable entry

#### Scenario: Register contains the development documentation sources
- **WHEN** a reader looks for the source of the hardware, SD-DOS, BASIC semi-compiler, or DAI program-files pages
- **THEN** `REFERENCE.md` lists the corresponding `esp32-systems/dai` `documents/development/` URL with an access date and `Used in` links to the pages that use it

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
The DAI language READMEs SHALL link to the local `DCE.md`, `Firmware1.1.md`, `REFERENCE.md`, `Hardware.md`, `SD-DOS.md`, `Semicompiler.md`, and `DAI-files.md` documents in the same language tree, and the main DAI page SHALL link to the local equivalents of those pages without duplicating their detailed content.

#### Scenario: DAI README indexes new pages
- **WHEN** a reader opens `en/computer_8bit/DAI/README.md`, `it/computer_8bit/DAI/README.md`, or `ia/computer_8bit/DAI/README.md`
- **THEN** each README contains links to its local `DCE.md`, `Firmware1.1.md`, `REFERENCE.md`, `Hardware.md`, `SD-DOS.md`, `Semicompiler.md`, and `DAI-files.md`

#### Scenario: Main page links to the firmware page
- **WHEN** a reader reads the ROM index section or bottom navigation of `en/computer_8bit/DAI/DAI.md`
- **THEN** `DAI.md` links to `Firmware1.1.md` instead of containing the firmware ROM index tables

#### Scenario: Main page links to the new development pages
- **WHEN** a reader follows the links in `en/computer_8bit/DAI/DAI.md`
- **THEN** `DAI.md` links to `Hardware.md` from the technical/memory/I/O material, to `SD-DOS.md` from Storage Options, and to `Semicompiler.md` and `DAI-files.md` from a Software section without repeating their detailed content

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

### Requirement: Hardware reference page
The repository SHALL provide `en/computer_8bit/DAI/Hardware.md` containing the detailed hardware material from `hardware.md` in `esp32-systems/dai`'s `documents/development/`, citing the corresponding `REFERENCE.md` entry, preserving source attributions, and keeping the summary and block diagram in `DAI.md` with cross-links instead of duplicating them.

#### Scenario: Hardware architecture and memory documented
- **WHEN** a reader opens `en/computer_8bit/DAI/Hardware.md`
- **THEN** the page contains the 48K memory map, RAM bank arrangements, ROM bank switching and bank contents, and firmware module table, while `DAI.md` holds the summary table and block diagram with a link to `Hardware.md`

#### Scenario: Devices, interrupts, and input documented
- **WHEN** a reader reads the device and interface sections of `en/computer_8bit/DAI/Hardware.md`
- **THEN** the page contains the AMD 9511, 8253, discrete I/O, 8255, and TICC address tables, the interrupt RST table and stack-overflow behaviour, and the keyboard matrix from `hardware.md`

#### Scenario: Display, sound, storage, and connectors documented
- **WHEN** a reader reads the remaining hardware sections of `en/computer_8bit/DAI/Hardware.md`
- **THEN** the page contains the display line format, colours, screen modes, sound/stereo mix, paddle procedure, cassette format, connector pinouts, power-on sequence, memory/video sharing, and source comparison notes from `hardware.md`

#### Scenario: Overlap with existing DAI pages is reconciled
- **WHEN** the hardware material overlaps `en/computer_8bit/DAI/DAI.md` or `en/computer_8bit/DAI/DCE.md`
- **THEN** the overlapping facts are not duplicated, conflicts are aligned with the cited source or attributed, and cross-links connect the summaries to `Hardware.md` and the DCE-bus details to `DCE.md`

### Requirement: SD-DOS page
The repository SHALL provide `en/computer_8bit/DAI/SD-DOS.md` containing the material from `sddos.md` in `documents/development/`, citing the corresponding `REFERENCE.md` entry and preserving the source attributions without duplicating existing DAI documentation.

#### Scenario: SD-DOS integration documented
- **WHEN** a reader opens `en/computer_8bit/DAI/SD-DOS.md`
- **THEN** the page contains the two halves, RAM vectors and input hook, command-table search, program REM usage, entry points, and RAM addresses from `sddos.md`

#### Scenario: SD-DOS boot and protocol documented
- **WHEN** a reader reads the communication sections of `en/computer_8bit/DAI/SD-DOS.md`
- **THEN** the page contains the DCE boot sequence, 8255 mode $8A port assignments, order and answer tables, byte handshake, save/load steps, file type extensions, other commands, error mapping, and source/manual verification notes from `sddos.md`

### Requirement: BASIC semi-compiler page
The repository SHALL provide `en/computer_8bit/DAI/Semicompiler.md` containing the material from `semicompiler.md` in `documents/development/`, citing the corresponding `REFERENCE.md` entry and preserving the source structure and technical details.

#### Scenario: BASIC encoding documented
- **WHEN** a reader opens `en/computer_8bit/DAI/Semicompiler.md`
- **THEN** the page contains the encoding/run timing table, memory layout, program/direct-command format, keyword table rules, token table, and keyword-specific token adjustments from `semicompiler.md`

#### Scenario: Expressions and data structures documented
- **WHEN** a reader reads the expression and data sections of `en/computer_8bit/DAI/Semicompiler.md`
- **THEN** the page contains number formats, operator and conversion rules, prefix-order algorithm and priorities, symbol table entries, heap layout, statement operand layouts, and function table details from `semicompiler.md`

#### Scenario: Execution and tooling documented
- **WHEN** a reader reads the runtime sections of `en/computer_8bit/DAI/Semicompiler.md`
- **THEN** the page contains interpreter flow, FOR/NEXT behaviour, lister reconstruction, typing-error storage, the `requiredType` quirk, tape block format, and the source-file map from `semicompiler.md`

### Requirement: DAI program files page
The repository SHALL provide `en/computer_8bit/DAI/DAI-files.md` containing the material from `dai-files.md` in `documents/development/`, citing the corresponding `REFERENCE.md` entry and preserving the source structure and technical details.

#### Scenario: Program file layout documented
- **WHEN** a reader opens `en/computer_8bit/DAI/DAI-files.md`
- **THEN** the page contains the record layout, type/extension/second/third block table, block structure, checksum algorithm, and checksum example from `dai-files.md`

#### Scenario: Exclusions and composite tapes documented
- **WHEN** a reader reads the remaining sections of `en/computer_8bit/DAI/DAI-files.md`
- **THEN** the page contains the tape-only leader/flag/trailer exclusions, converter note, BASIC vs machine-code file notes, and the `.dtp` composite-tape reference from `dai-files.md`

### Requirement: Hardware page index
`en/computer_8bit/DAI/Hardware.md` SHALL include an index section near the top of the page, after the title and source line, linking to the page's main sections.

#### Scenario: Index appears at the start of the page
- **WHEN** a reader opens `en/computer_8bit/DAI/Hardware.md`
- **THEN** an index section appears after the title and source line and before the first content section

#### Scenario: Index links resolve to headings
- **WHEN** a reader follows any link in the `Hardware.md` index
- **THEN** the target matches an existing heading anchor in the page

### Requirement: Edited DAI pages links and references resolve
Relative links and heading anchors in `en/computer_8bit/DAI/DAI.md` and `en/computer_8bit/DAI/Hardware.md` SHALL resolve, and each `REFERENCE.md` entry cited by those pages SHALL include them in its `Used in` line.

#### Scenario: Relative links and anchors resolve
- **WHEN** a reader follows a relative link or heading anchor in `DAI.md` or `Hardware.md`
- **THEN** the target file exists and any heading anchor matches an existing heading slug, including the `Hardware.md` memory anchor

#### Scenario: Reference citations match Used in entries
- **WHEN** a reader follows a `REFERENCE.md` citation from `DAI.md` or `Hardware.md`
- **THEN** the referenced entry exists and its `Used in` line includes the citing page
