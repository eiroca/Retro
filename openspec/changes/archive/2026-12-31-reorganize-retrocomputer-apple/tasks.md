# Tasks

## 1. Reorganize Directories and Existing Links

- [x] 1.1 Move `en/computer_8bit/`, `it/computer_8bit/`, and `ia/computer_8bit/` to the corresponding `RetroComputer/` directories; move `en/CPU_templates/` into `en/cpu/CPU_templates/`; rename each `cpu/` directory to `RetroCPU/`. Verify the old paths are absent, all moved files remain present, and no templates were copied into `it/` or `ia/`.
- [x] 1.2 Update `en/README.md`, `it/README.md`, `ia/README.md`, and root `README.md` indexes to `RetroCPU/`, the nested `en/RetroCPU/CPU_templates/` links, and `RetroComputer/` with resolving links and one-line summaries. Verify the root README still mirrors `ia/README.md` except for the language-selection links and that every index link resolves.
- [x] 1.3 Rewrite relative links to moved English assets in translated documents, including the DAI palette image and 6502EX concept images, to `en/RetroComputer/` and `en/RetroCPU/`. Verify `grep -RInE 'computer_8bit|en/cpu/|/cpu/' --include='*.md' en it ia` finds no stale old-directory references and every rewritten target exists.

## 2. Add Apple Folders, Overviews, and References

- [x] 2.1 Create `AppleI/`, `Apple2/`, and `AppleIII` under `en/RetroComputer/Apple/`, `it/RetroComputer/Apple/`, and `ia/RetroComputer/Apple/`; move `appleI.md` to `AppleI/AppleI.md` in each tree and update the Apple README links to the three folders and local `REFERENCE.md`. Verify all three folders and moved files exist in every tree and the updated Apple README links resolve once the overview and reference pages exist.
- [x] 2.2 Fetch the seven English Wikipedia articles for Apple I, Apple II, Apple II Plus, Apple IIe, Apple IIc, Apple IIGS, and Apple III as read-only research, then write `en/RetroComputer/Apple/AppleI/README.md`, `en/RetroComputer/Apple/Apple2/README.md`, and `en/RetroComputer/Apple/AppleIII/README.md` with 20-30 line factual overviews; the Apple II page must cover all five listed models, and the Apple I page must link to `AppleI.md`. Verify each overview is 20-30 content lines and the Apple II page mentions all five models.
- [x] 2.3 Create `en/RetroComputer/Apple/REFERENCE.md` with seven H2 entries using `URL`, `Accessed: 2026-12-31`, and `Used in` metadata in the DAI format, and add matching reference citations to the English overview pages. Verify all seven URLs, entry anchors, and relative `Used in` links are present and resolve, and no downloaded article copies exist in the repository.
- [x] 2.4 Translate the three overview pages and `REFERENCE.md` into `it/` and `ia/` with matching Markdown structure, 20-30 line overview bodies, localized prose, and local relative links; keep metadata field names and source URLs unchanged. Verify every English page has both translated counterparts and all links resolve within each language tree (including `Used in` links).

## 3. Update Contributor Guidance

- [x] 3.1 Update `AGENTS.md` directory examples, README rules, path references, and reference-register guidance for `RetroComputer/`, `RetroCPU/`, relocated `CPU_templates/`, and the Apple register. Verify no old `computer_8bit/` or top-level `CPU_templates/` references remain in `AGENTS.md` and the rules match the new capability specs.

## 4. Integration Verification

- [x] 4.1 Verify every Markdown file under `en/` has matching `it/` and `ia/` files at the same relative path, non-Markdown files exist only in `en/`, moved files preserve their content except planned link/path edits, and all relative Markdown links and heading anchors resolve.
- [x] 4.2 Run `openspec validate reorganize-retrocomputer-apple --strict --type change` and `openspec validate --specs`; verify both pass with no errors.

## Workflow follow-up

- Archive the change after review and acceptance using the OpenSpec archive workflow.
