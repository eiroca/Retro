# Spec Delta

## MODIFIED Requirements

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

## ADDED Requirements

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
