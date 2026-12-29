# Proposal

## Why

The repository currently stores all documentation at the first level in a single language, with no visible entry point for readers who need another language. To support future Italian and Interlingua documentation without mixing languages, the repository needs one top-level directory per language and a language section at the start of the README. This change establishes that structure without producing any translations.

## What Changes

- Create the top-level language directories `en/`, `it/`, and `ia/`, in that repository layout, where `it`, `en`, and `ia` are the ISO 639-1 codes for Italian, English, and Interlingua.
- Move the existing documentation and supporting content (`cpu/`, `computer_8bit/`, and `CPU_templates/`) under `en/`, preserving their internal structure and file contents.
- Create `en/README.md` as the English landing page with the existing navigation links and with the multilingual language section as its first section.
- Replace the root `README.md` with a repository language portal whose first section lists the available languages in this order:
  1. English (`en`)
  2. Italiano (`it`)
  3. Interlingua (`ia`)
- Leave `it/` and `ia/` as empty placeholders (tracked without translated documents) until translations are added.
- Keep repository metadata that is not language-specific at the root: `LICENSE`, `.gitignore`, and `openspec/`.
- **BREAKING**: Existing paths for English documentation change because `cpu/`, `computer_8bit/`, and `CPU_templates/` move under `en/`.

No text is translated as part of this change.

## Capabilities

### New Capabilities

- `multilingual-repository-layout`: Defines the top-level language directory structure and the language navigation that must appear at the start of the repository README.

### Modified Capabilities

None.

## Impact

Affected files and directories:

- `README.md`
- `en/README.md`
- `en/cpu/` (moved from `cpu/`)
- `en/computer_8bit/` (moved from `computer_8bit/`)
- `en/CPU_templates/` (moved from `CPU_templates/`)
- `it/` (placeholder directory)
- `ia/` (placeholder directory)

Internal links inside the moved documentation remain valid because the content moves as a unit. Links in the root README and the English landing page must point to the new locations. No documentation content is translated or otherwise rewritten, and no application code or OpenSpec metadata is affected.
