# technical-documentation-translation Specification

## Purpose

Defines how English technical Markdown documentation is translated into Italian and Interlingua while preserving technical accuracy, Markdown structure, and working links to translated and non-translated resources.

## Requirements

### Requirement: Complete Italian and Interlingua Markdown coverage
Every Markdown document under `en/` SHALL have an Italian counterpart at the same relative path under `it/` and an Interlingua counterpart at the same relative path under `ia/`. Non-Markdown files under `en/` SHALL NOT be translated or copied into the language directories.

#### Scenario: Every English Markdown file has two translations
- **WHEN** the `.md` files under `en/` are compared with the files under `it/` and `ia/`
- **THEN** each `en/<path>.md` has a matching `it/<path>.md` and `ia/<path>.md`

#### Scenario: Non-Markdown resources are not duplicated
- **WHEN** `it/` and `ia/` are inspected for source code, text files, spreadsheets, images, or binary resources
- **THEN** those resources are not copied from `en/`

#### Scenario: English source remains unchanged
- **WHEN** the change is complete and `en/` is compared with its pre-change state
- **THEN** no document or resource under `en/` has been modified

### Requirement: Complete and technical-faithful translation
Translated documents SHALL translate all prose, headings, table labels, and list items without omitting content or adding translator notes. Code blocks, inline code, CLI commands, file paths, variables, HTML/XML tags, and code snippets SHALL remain unchanged, and code comments SHALL remain untranslated unless explicitly requested.

#### Scenario: No prose is omitted or added
- **WHEN** a translated document is reviewed against its English source
- **THEN** every prose section is translated with the same meaning and no translator notes or extra sections are added

#### Scenario: Code and technical tokens are preserved
- **WHEN** translated documents are compared with their sources for code blocks, inline code, commands, paths, variables, and HTML/XML tags
- **THEN** those elements are identical to the source

#### Scenario: Markdown structure is preserved
- **WHEN** headings, lists, tables, links, and emphasis in a translated document are compared with its source
- **THEN** the Markdown structure matches apart from translated prose and permitted link-path rewrites

### Requirement: Cross-language link handling
In translated Markdown, links to translated Markdown documents SHALL remain relative within the same language tree. Links to images and non-translated resources that exist under `en/` SHALL point to the corresponding file under `en/` using a relative path. Links that are already unresolved in the English source SHALL be preserved unchanged.

#### Scenario: Link to translated document stays local
- **WHEN** a translated document links to another Markdown document that has a translation in the same language
- **THEN** the link resolves inside that language directory tree

#### Scenario: Image or non-translated resource points to English source
- **WHEN** a translated document links to an image or other non-translated resource that exists under `en/`
- **THEN** the relative link resolves to the corresponding file under `en/`

#### Scenario: Existing unresolved link is preserved
- **WHEN** a link target does not exist in the English source
- **THEN** the translated document preserves that unresolved target without inventing a new destination

### Requirement: Italian technical style
Italian translations SHALL use clear, objective technical Italian with an impersonal or imperative manual tone. They SHALL translate explanatory prose while retaining universal technical terms, acronyms, identifiers, and proper names that have no established Italian equivalent.

#### Scenario: Italian prose is translated
- **WHEN** an Italian document is inspected
- **THEN** its headings, prose, table labels, and list text are in Italian except preserved technical tokens, identifiers, and proper names

#### Scenario: Universal technical terms are retained
- **WHEN** the source uses technical terms or acronyms such as CPU, API, or standard file-format names
- **THEN** the Italian text retains the accepted technical term rather than inventing a nonstandard translation

### Requirement: Interlingua grammatical conventions
Interlingua translations SHALL follow Alexander Gode's grammar and IALA/IED vocabulary: verbs invariant by person and number, infinitives in `-ar`/`-er`/`-ir`, present in `-a`/`-e`/`-i`, past in `-ava`/`-eva`/`-iva`, future in `-ara`/`-era`/`-ira`, past participles in `-ate`/`-ite`/`-ite`, invariant articles and adjectives using `le` and `un`, and noun plurals in `-s` after a vowel and `-es` after a consonant.

#### Scenario: Verb forms follow Interlingua patterns
- **WHEN** verbs in an Interlingua document are inspected
- **THEN** they use the required tense endings and do not inflect for person or number

#### Scenario: Articles and adjectives are invariant
- **WHEN** articles and adjectives in an Interlingua document are inspected
- **THEN** they use `le` or `un` and remain invariant for gender and number

#### Scenario: Noun plurals follow Interlingua rules
- **WHEN** plural nouns in an Interlingua document are inspected
- **THEN** they end in `-s` after a vowel and `-es` after a consonant

#### Scenario: Technical lexicon follows IALA conventions
- **WHEN** technical terms are translated into Interlingua
- **THEN** standard international Interlingua vocabulary is used, while universal technical anglicisms without a settled equivalent remain unchanged
