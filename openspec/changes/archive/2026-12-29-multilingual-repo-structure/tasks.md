# Tasks

## 1. Create the language layout

- [x] 1.1 Create `en/`, `it/`, and `ia/` at the repository root, move `cpu/`, `computer_8bit/`, and `CPU_templates/` under `en/` with `git mv`, and verify via `ls -d en it ia` and `git status` that the three language directories exist and the old root directories no longer exist.
- [x] 1.2 Add `.gitkeep` files to `it/` and `ia/`, and verify with `find it ia -type f` that the only files there are placeholders and no translated documentation was added.

## 2. Update README navigation

- [x] 2.1 Create `en/README.md` with the multilingual language section as its first section followed by the existing repository description and `cpu` / `computer_8bit` links, and verify the two links resolve to `en/cpu/` and `en/computer_8bit/`.
- [x] 2.2 Replace root `README.md` with the language portal whose first section after the title lists `English (en)`, `Italiano (it)`, and `Interlingua (ia)` in that order, and verify each entry links to `en/`, `it/`, and `ia/` respectively.

## 3. Verify the reorganization

- [x] 3.1 Check all relative Markdown links in root `README.md` and `en/README.md` resolve to existing paths, and verify existing files under `en/` match the pre-move content aside from their new location.
- [x] 3.2 Run `openspec validate multilingual-repo-structure --strict --type change` and verify it passes with no errors.

## Workflow follow-up

- Archive the change after review and verification.
