# Tasks

## 1. Assessment and reference register

- [x] 1.1 Compare the Electrickery page topics against `en/computer_8bit/DAI/` and record which facts already exist (for example the `FE00-FEFF` 8255 PIO entry) and which are missing; verify the gap list by searching the DAI tree for each topic before editing anything.
- [x] 1.2 Create `en/computer_8bit/DAI/REFERENCE.md` with an `Electrickery DAI page` entry containing its title, `https://electrickery.nl/comp/dai/daidiv.html` URL, access date, and usage note listing `DCE.md` and `DAI.md`; verify the heading anchor and URL match the planned citations.

## 2. English DAI documentation updates

- [x] 2.1 Create `en/computer_8bit/DAI/DCE.md` with the DCE-bus overview, basic vs DCE mode, port A/B/C usage, fenced pinout table, and breadboard image linked by source URL, citing the `REFERENCE.md` entry and retaining the original manual/magazine attribution; verify no existing memory-map facts are duplicated and the citation link resolves.
- [x] 2.2 Update `en/computer_8bit/DAI/DAI.md` with a brief DCE-bus description linking to `DCE.md`, plus the storage options comparison table and documentation list with their `REFERENCE.md` citation and preserved DAInamic attributions; verify the full bus specifications are not duplicated and the storage table rows match the source content.
- [x] 2.3 Update `en/computer_8bit/DAI/README.md` with links to `DCE.md` and `REFERENCE.md`; verify all relative links resolve.

## 3. Italian and Interlingua mirroring

- [x] 3.1 Create `it/computer_8bit/DAI/REFERENCE.md` and `ia/computer_8bit/DAI/REFERENCE.md` translating the source description while preserving the URL and anchor slug; verify the translated headings and entry anchors match the links used by the translated DAI documents.
- [x] 3.2 Create `it/computer_8bit/DAI/DCE.md` and `ia/computer_8bit/DAI/DCE.md` translating the DCE-bus page, keeping the pinout code fence and external image URL unchanged and linking to the local `REFERENCE.md`; verify Markdown structure matches the English source.
- [x] 3.3 Mirror the DCE-bus summary, storage, and documentation updates in `it/computer_8bit/DAI/DAI.md` and `ia/computer_8bit/DAI/DAI.md`, translating prose and linking to the local `DCE.md` and `REFERENCE.md`; verify table dimensions and link targets match the English source.
- [x] 3.4 Update `it/computer_8bit/DAI/README.md` and `ia/computer_8bit/DAI/README.md` with local links to `DCE.md` and `REFERENCE.md`; verify both links resolve within their language tree.

## 4. Integration verification

- [x] 4.1 Verify every Markdown file under `en/computer_8bit/DAI/` (including `DCE.md` and `REFERENCE.md`) has matching Italian and Interlingua counterparts, no non-Markdown asset was copied, and all relative links in the three DAI documentation trees resolve.
- [x] 4.2 Run `openspec validate add-dai-dce-bus-documentation --strict --type change` and `openspec validate --specs`, and verify both pass.

## Workflow follow-up

- Archive the change after review and verification.
