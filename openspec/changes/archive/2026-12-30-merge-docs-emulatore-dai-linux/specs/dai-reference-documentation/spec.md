# Spec Delta

## MODIFIED Requirements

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

## ADDED Requirements

### Requirement: Hardware reference page
The repository SHALL provide `en/computer_8bit/DAI/Hardware.md` containing the material from `hardware.md` in `esp32-systems/dai`'s `documents/development/`, citing the corresponding `REFERENCE.md` entry, preserving source attributions, and reconciling overlap with `DAI.md` and `DCE.md` without duplication.

#### Scenario: Hardware architecture and memory documented
- **WHEN** a reader opens `en/computer_8bit/DAI/Hardware.md`
- **THEN** the page contains the 8080A summary, block diagram, 48K memory map, RAM bank arrangements, ROM bank switching and bank contents from `hardware.md`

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
