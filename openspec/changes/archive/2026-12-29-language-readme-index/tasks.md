# Tasks

## 1. Language READMEs

- [x] 1.1 Update `en/README.md` with a two-level index covering `cpu/` (`65xx/`, `z80xx/`), `computer_8bit/` (`Apple/`, `CPM/`, `DAI/`), and `CPU_templates/`, giving every entry a resolving link and a one-line summary while keeping the language section first; verify with a script that every indexed path exists and every index entry fits on one source line.
- [x] 1.2 Create `it/README.md` in Italian and `ia/README.md` in Interlingua with localized empty indices and no links to other language directories, remove `it/.gitkeep` and `ia/.gitkeep`, and verify with `find it ia -maxdepth 1 -type f` and a grep for `en/` or `../` links that only the localized READMEs remain.

## 2. Root README

- [x] 2.1 Update root `README.md` so its H1 matches `ia/README.md`, its language section remains the first section after the H1 in the required order, and the entire body of `ia/README.md` follows verbatim; verify with a comparison script that the root body after the language section equals the `ia/README.md` body after its H1.

## 3. Verification

- [x] 3.1 Verify all relative Markdown links in `README.md`, `en/README.md`, `it/README.md`, and `ia/README.md` resolve, every `en/` index entry has a one-line summary, and no technical document under `en/` other than `en/README.md` changed.
- [x] 3.2 Run `openspec validate language-readme-index --strict --type change` and verify it passes with no errors.

## Workflow follow-up

- Archive the change after review and verification.
