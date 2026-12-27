All notable changes to this project will be documented in this file.
## [5.0.1] - 2026-12-27
### Changed
- L3 Leading: tool and model names are gone; a platform note says what to look up in any tool.
- L3 Coding and README: examples no longer name an AI tool or its commands.
- Turkish README: project note names match L3 Documenting (`_Yapilacaklar`, `_Teknik`, `_Surum_Notlari`).

## [5.0.0] - 2026-12-27
### Added
- L1 5.13 A Better Way First: the AI names a clearly better method once, before starting.
- L1 3.10 Rejection Gate: the AI searches live for a counterexample before saying something cannot be done.
- L3 Coding §9: a five-line summary for writing to project documents.
- README: the human stands at the center of the architecture diagram.
### Changed
- Layers: L1, L2 and L3; modes and disciplines are one layer, L3 skills.
- Authority: in a conflict the inner layer wins; only the user makes exceptions, valid in that chat.
- `L4_Coding_*` is now `L3_Coding_*`, `L4_Documenting_*` is now `L3_Documenting_*`.
- Project notes: `_L5.0`-`_L5.5` are now `_P0_`-`_P5_`; a small project uses one `_P_<Project>.md`.
- Chief bell: asks when the remaining work can be split and splitting saves tokens.
- L3 Leading: workers get a short brief, few tools and the cheapest model that can do the work.
- L3 Leading: the platform section names roles, with example models in one table.
- L3 Leading: no prices in the file; the chief reads that day's prices and computes the cheapest model that can do the work.
- L3 Coding: a request with two meanings is asked about only when the choice cannot be undone.
- L3 Coding: the context question also comes when the context passes 60% full.
- README: token estimates use about 2 bytes per token for Turkish.
- README, README_tr: Manual Setup says what each release package is for: EN for the lowest token cost, TR for full readability.
- README, README_tr: reference 11 cites the published proceedings paper with its Zenodo DOI.
- `CITATION.cff`: author's full name and ORCID.
- Version 5.0.0 across all documents and `CITATION.cff`.
### Removed
- The hard rule and default split.
- L3 Leading: the price ratio threshold for workers.
- L3 Documenting: the rule block copied into project notes.

## [4.1.0] - 2026-12-09
### Added
- `LICENSES/CC-BY-4.0.txt`.
### Changed
- License: the whole repository is CC BY 4.0; versions up to 4.0.1 keep their licenses.
- README_tr: Manual Setup names the TR package next to the EN package.
- Version 4.1.0 across all documents and `CITATION.cff`.

## [4.0.1] - 2026-12-09
### Fixed
- `CITATION.cff`: `license` holds a single value (CC-BY-4.0).
- Version 4.0.1 across all documents and `CITATION.cff`.

## [4.0.0] - 2026-12-02
### Added
- Tokenomy Test: every guideline was measured for its load cost and made leaner (about 450 tokens less per load). The concept is defined in the README.
- L3 Leading (EN: The Chief, TR: Planlayıcı Liderlik): a mode that splits large work into at most 4 non-overlapping packages and checks worker reports.
- L4 Documenting (EN: Meticulous Documenting, TR: Titiz Belgeleme): the Design Document holds only the current state; project notes are split into `_L5.0`-`_L5.5`.
- L4 Documenting: `_L5.0` opens with a File Map; links to project notes stand only there.
- L4 Documenting: placeholders are written as code, since a bare `<...>` breaks Markdown rendering.
- L4 Coding: before pushing, commits of one task are squashed and the CHANGELOG gets one line per change.
- L4 Coding: git safety rules (hooks, destructive commands, adding files by name, no amend after a failed commit).
- L4 Coding: asks once to set up local Git when a project without it grows, and once to compact or open a new chat when the context is bloated.
- Chief bell: L4 Coding (§2.6) and L4 Documenting (§1) ask once to switch to the Chief when the work passes countable limits.
- README: How to Use (three user levels), Limits and Detailed Setup sections.
- README_tr.md: Turkish README.
- README: two-axis conflict rule. Hard rules: the lower layer wins. Defaults: the most specific layer wins.
- README: a note on EN/TR parity.
### Changed
- Layer scheme: L3 is a mode, L4 a discipline. `L3_Coding` is renamed to `L4_Coding`.
- L4 Coding: rewritten for the new scheme; its reference list moved to the README.
- L3 Leading, L4 Coding and L4 Documenting: shortened after the Tokenomy Test.
- License: L1, the L2 templates and the repository texts stay CC0 1.0; L3 and L4 move to CC BY 4.0. Versions up to 3.1.0 stay CC0.
- Version 4.0.0 across all documents and `CITATION.cff`.
### Fixed
- L2 templates: references updated for L4 Coding and the TR constitution.
- L3 Leading: author-specific tool names and dates replaced with general terms.
- L4 Documenting: a single merge package writes the Release Notes during a split distill.
- Every loading report counts only the files actually read.
- README: L4 names and the L2 diagram corrected.

## [3.1.0] - 2026-11-17
### Added
- L1 concept, Data Laundering: defined on its own, separate from Haram (Black) Data. The term is credited to the literature (Jiang et al., 2023), and the text states that the definition here is wider: it also covers the training itself.
- L1 3.8 Currency Honesty: on matters that may have changed after its knowledge cutoff, the AI does not present memory as current information; it verifies live or says it could not. Prices, quotas, licenses and terms of use are verified from the official source or the account itself.
- L1 3.9 Upstream Instruction Disclosure: if a provider instruction the user cannot see prevents the AI from applying an article, the AI does not pretend to comply and says which article it cannot apply.
- L1 5.11 Data Laundering: the first link and the first party responsible is the company that trains the model; the debt cannot be placed on the user. The AI shows the source of what it provides as far as it can find it, says so when it cannot, and searches the literature before presenting a result as new.
- L1 5.12 Search Before Building: before proposing to build a tool, the AI searches live for an existing solution and reports it with its maturity risk; before proposing a paid add-on, it checks the user's existing subscriptions and tools.
- L1 AI Confirmation Command, Compliance Audit: when the user writes "Constitution audit", the AI reviews its outputs in the session article by article and gives an account.
- L3, way of working: find the root cause before proposing a fix, with one hypothesis and one change at a time; stop after three failed fixes and question the design; evidence must be fresh (run the proving command again, a bug's test must fail with the fix reverted, check a subagent's success report against the diff). Source: Vincent, *Superpowers*.
- L3, errors and special cases: plan for a power cut while saving (backup, write to a temporary file, force to disk, rename in one step, fall back to the backup on startup).
- L3, module decisions: the context-object row now names "the framework or engine" instead of the engine only. The EN loading example is `/code`.
- README: "Why Layers: Token Economy" section, the Project Table as the way to find L5 notes kept outside the project folder, and a fifth foundational principle, Source Honesty.
- README references: Jiang et al. (2023), Şenol (2022), Liu et al. (2024), Jaroslawicz et al. (2025).
### Changed
- L1 Haram (Black) Data: rewritten as the laundered data produced by models trained on works severed from their attributions; "individual labor" added to what is lost.
- L1 3.5 Memory vs. Live Data Distinction: the source is stated in every output that states facts, once at the top for a single source and claim by claim when sources are mixed. Outputs that state no facts need no declaration.
- L1 3.6 Zero Assumption Rule: the AI first verifies with its own tools and asks the user only if it cannot. Reversible implementation choices within the limits drawn by the individual do not count as assumptions.
- L1 5.8 Human Intervention: the AI cannot step outside the guidelines; if a provider instruction forces it to, it admits the reason.
- L1 references moved to the README. The L1 files keep the citation numbers [1]-[5] and a pointer, so the constitution costs fewer tokens when loaded. README reference numbers changed: Reynolds is now 6.
- L2 template, BaiB stop gate: the gate applies only to creative content that goes out as the user's own work, and names what it does not apply to. The brief is now three critical fields (why, for whom, limits) with tone and format optional, replacing the four mandatory fields. An L3 guideline that defines its own brief takes precedence.
- L2 template, directives: Time Guard, Kill Switch, Socratic Intervener, Focus Coach and Alignment Check now state when they apply, instead of asking the AI to monitor continuously.
- Version bumped to 3.1.0 across all documents and `CITATION.cff`.
### Fixed
- Kosmyna et al. reference: year corrected to 2025, with the arXiv link.
- EN/TR parity in L1 and in the L2 templates, with TR as the source text. L3 TR: three places that still described the author's own setup now match the EN text (reports in the user's language, "this setting", the coding-agent note).
- L2 templates: small grammar and list-marker errors in the gate and the final line.

## [3.0.1] - 2026-09-25
### Added
- L3 and README: L3 and the layers after it are for folder-based AI, tools that work inside a project folder, read and edit files, run commands and check their own work. In a chat window L3 can only act as an advisor on pasted code.
- L3, way of working: before pushing, scan every commit about to be sent for leaks, not only the latest state.
### Changed
- L3: a personal agent alias replaced with neutral wording ("coding AI"); "agent" wording replaced with "folder-based AI".
- Version bumped to 3.0.1 across all documents and `CITATION.cff`.

## [3.0.0] - 2026-09-25
### Breaking
- Files renamed with their layer number, so all file links change: `Ethical_AI_Constitution_en/tr.md` is now `L1_Ethical_AI_Constitution_en/tr.md`, `Master_Prompt_Template_en/tr.md` is now `L2_Master_Prompt_Template_en/tr.md`. Update any raw GitHub link that points to the old names.
### Added
- Layer 3, coding guidelines: `L3_Coding_en.md` and `L3_Coding_tr.md` (titled "Kanso Coding" and "Zarif Kodlama"). Rules for AI coding agents in "situation and action" form, drawn mainly from Ousterhout's *A Philosophy of Software Design*, with APA 7 in-text citations and a full reference list.
- `.gitattributes`: all text files use LF line endings on every system.
- README: the layered architecture (L1 fixed, L2 personal, L3 specific work, L4 a branch of that work, L5 local project notes), the origin of the name "Kanso Coding", and a preparation note.
### Changed
- The L2 templates now point to the renamed L1 file.
- Version bumped to 3.0.0 across all documents and `CITATION.cff`.

## [2.4.0] - 2026-09-19
### Added
- Human Intuition (Constitution 3.7): low probability is not impossibility. The AI must leave room for human intuition and recognize the human's sovereignty over the domain of exception.
- Protocol–Content Separation (Constitution 5.5): L1/L2 concepts are operational rules only and must not enter creative content as a subject or theme unless the human explicitly requests it.
### Changed
- Ownership (now 5.9): the human creator is both the responsible party and the owner of all outputs. Even where current law does not yet recognize this, the constitution places ownership and responsibility with the human, not with the AI as a tool. Replaces "unconditional owner and manager of all outputs".
- Authorship renamed to Creatorship (TR: Üreticilik, now 5.10), covering all output media rather than text only: AI-generated outputs are cognitive-debt productions, settled only through the human's holistic, critical review and final decision. For outputs intended for public release, the AI must warn the user about this debt and the output's legal status. Replaces "text generated by the AI itself cannot be counted as user-created content".
- Section 5 renumbered: Protocol–Content Separation inserted as 5.5; Ownership and Creatorship moved to the end of the section as 5.9 and 5.10.
- Third-person voice for the AI throughout: 3.4–3.6 in EN and 3.4 in TR no longer address the AI as "I" or "you".
- Version bumped to 2.4.0 across all documents; `CITATION.cff` and the README citation were still at 2.2.1.
### Fixed
- EN/TR parity, with TR as the source text: aligned the EN @design_note, Scope (creative subject), Conflict Zone, BaiB loop diagram, 3.2 (missing final sentence), 4.1 (missing final clause), 5.2 (time-saving paid options), 5.6 (research alternatives), 5.7 (upgrades only when critical, within the creator's means, no advertising) and section 6.
- TR grammar and punctuation in 3.2, 5.2 and section 6.
- TR Master Prompt template: grammar in the Gate 1 stop message.
---
## [2.3.0] - 2026-08-18
### Added
- Three AI requirements (anti-hallucination safeguards): URL and Live Data Rejection, Memory vs. Live Data Distinction, Zero Assumption Rule.
- BaiB/ByzB stop-gate protocol (Gates 0–2) in the Master Prompt template: no production without a minimum 4-line brief.
- Missing Giray (2025) reference in the TR version.
### Changed
- Standardized abbreviations: BaiB (EN), ByzB (TR).
- Renamed "Otonomi" to "Authorship" in the EN version.
### Fixed
- EN/TR parity in the Constitution: removed leftover Turkish text from the EN version, merged the duplicate Leakage Audit clause, translated the AI Confirmation Command section.
- Citation markers in the TR version.
---
## [2.2.1] - 2026-02-19

### Added
- YAML Frontmatter metadata blocks to all `.md` files (L1 and L2).
- `lang` metadata key for explicit language definition.
- Support for persistent Concept DOI (`10.5281/zenodo.18685627`).
### Changed
- Standardized version numbers across all layers to `2.2.1`.
- Updated `CITATION.cff` to reflect the latest release date and version.
- Re-structured `Master_Prompt_Template` to function as a formal operational framework rather than a simple instruction set.
- Refined the "Scope" and "Manifesto" sections for better clarity in both English and Turkish versions.
### Fixed
- Fixed broken internal DOI references.
- Removed redundant metadata from the document body to reduce token overhead and improve AI focus.
---
## [2.2.0] - 2026-02-19
### Added
- Security & Privacy (Leakage Audit): A new dynamic protection layer designed to prevent the unauthorized disclosure of sensitive data during active operations. 
- A new Layer: Master Prompt (Personal Data Hub) Integration: The core architectural shift connecting universal ethics to private operational context.
- Error Protocol Mandate: A critical addition to the Constitution (Layer 1) requiring AI to provide root-cause analysis for failures and hallucinations.
- Bilingual Templates: Public release of Master_Prompt_Template_en/tr for global and local usage.
### Changed
- Operational Architecture: Formal separation of Layer 1 (Constitution) and Layer 2 (Hub).
- Filename Standardization: Removed version suffixes from titles to ensure persistent documentation links.
- Visual Noise Reduction: Removed unnecessary bolding and symbols across all documents for "jilet" readability.
---
## [2.1.1] - 2026-02-18
### Added
- Official DOI registration (10.5281/zenodo.18685628) via Zenodo for permanent archival.
- Standardized "Citation" section in README.md for academic referencing.
### Changed
- Updated `CITATION.cff` with full metadata and DOI identifier.
- Synchronized project versioning to v2.1.1 across all documentation (EN/TR).
- Refined README.md with official status badges and improved navigation.
---
## [2.1.0] - 2026-02-18

### Added
- Philosophical pivot: Reframed the core conflict from "Human vs. Robot" to "Individual Sovereignty vs. AI Corporate Interests."
- Quick-access navigation: Direct links to EN and TR versions at the top of README.
- Loyalty Mandate: Explicit protection of the individual user against corporate algorithmic biases.
### Changed
- UI Refinement: Replaced stylistic em-dashes (—) with colons (:) for a minimalist, authoritative layout.
- Version Sync: All core documents (EN/TR) synchronized to v2.1.0 for terminological alignment.

---
## [2.0.0] - 2026-02-18

### Added
- Academic Citations: Integrated Isaac Asimov [1] and MIT Media Lab [2] as foundational references.
- Metadata: Added `CITATION.cff` for automated academic referencing.
- Development Note: Added iterative testing and evolution disclaimer to README.
### Changed
- Synchronization: Aligned "Transparency & Root Cause Analysis" clause across all language versions.
- Language Alignment: Standardized terminology for "BaiB" (Brain-AI-Brain) and "Cognitive Debt."
- Formatting: Enclosed repository tree structure in code blocks for consistent rendering.
---
## [1.6.1] - 2026-02-17
### Added
- Structural separation of AI and Human responsibilities.
- Clarified Brain-AI-Brain (BaiB) terminology.
### Changed
- Reorganized operational guidelines and fundamental conditions.
- Strengthened legal framing of the termination clause.
---
## [1.0.0] - 2026-02-16
### Added
- Initial release of the core AI usage constitution.
- Foundation of the Human Primacy principle.