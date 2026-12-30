# Tasks

## 1. Reference guidelines and register

- [x] 1.1 Update `AGENTS.md` to add `dai-reference-documentation` to the authoritative spec list and document the uniform `REFERENCE.md` entry metadata order (`URL`, `Citation`, `Published`, `Accessed`, `Used in`) plus the requirement for a locator and `Used in` line; verify the text matches the delta spec wording and no existing guideline is removed.
- [x] 1.2 Update `en/computer_8bit/DAI/REFERENCE.md` so the Electrickery entry conforms to the format, add a `DAInamic 18 (October 1983)` entry citing the ROM index source with `Published` and `Used in` pointing to `Firmware1.1.md`, and move the documentation list from `DAI.md` into a `DAI documentation` entry with its original items; verify the three entries follow the metadata order and their anchors/links are valid.

## 2. English DAI documentation

- [x] 2.1 Create `en/computer_8bit/DAI/Firmware1.1.md` with H1 title, source reference in the first lines linking to the DAInamic 18 entry in `REFERENCE.md`, the original ROM index credit line, and the four bank tables from `DAI.md`; verify bank headings, table rows, and hex identifiers match the original section.
- [x] 2.2 Update `en/computer_8bit/DAI/DAI.md` to remove the full ROM index and documentation list, add a brief `ROM Index` link to `Firmware1.1.md`, update the bottom `ROM Index` link to `Firmware1.1.md`, and add a brief `Documentation` pointer to `REFERENCE.md#dai-documentation`; verify no duplicated tables or list items remain and both links resolve.
- [x] 2.3 Update `en/computer_8bit/DAI/README.md` to link `Firmware1.1.md`; verify all DAI README links resolve.

## 3. Italian and Interlingua mirroring

- [x] 3.1 Create `it/computer_8bit/DAI/Firmware1.1.md` and `ia/computer_8bit/DAI/Firmware1.1.md` translating the title, reference line, and credit while preserving bank headings, tables, and identifiers, and linking to the local `REFERENCE.md` anchor; verify structure matches the English page.
- [x] 3.2 Update `it/computer_8bit/DAI/REFERENCE.md` and `ia/computer_8bit/DAI/REFERENCE.md` with the conforming Electrickery entry, translated DAInamic 18 entry, and translated DAI documentation entry preserving the list; verify metadata order and local heading anchors used by translated links.
- [x] 3.3 Mirror the `DAI.md` changes in `it/computer_8bit/DAI/DAI.md` and `ia/computer_8bit/DAI/DAI.md` (removed ROM index/documentation content, links to local `Firmware1.1.md` and `REFERENCE.md#dai-documentation`, updated bottom ROM Index link); verify no tables/list items remain duplicated and links resolve.
- [x] 3.4 Update `it/computer_8bit/DAI/README.md` and `ia/computer_8bit/DAI/README.md` with local `Firmware1.1.md` links; verify both links resolve within their language tree.

## 4. Integration verification

- [x] 4.1 Verify every Markdown file under `en/computer_8bit/DAI/` (including `Firmware1.1.md`) has matching Italian and Interlingua counterparts, no non-Markdown asset was copied, all added relative links resolve, `REFERENCE.md` entries share the same metadata order in all three languages, and the documentation list and ROM index appear only in their new locations.
- [x] 4.2 Run `openspec validate reorganize-dai-firmware-references --strict --type change` and `openspec validate --specs`, and verify both pass.

## Workflow follow-up

- Archive the change after review and verification.
