# Ethical AI Constitution
**English** | [Türkçe (Oku Beni)](README_tr.md)

This repository contains the **Ethical AI Constitution**: a human-first framework and operational protocol for working with AI systems without building up cognitive debt or surrendering creative autonomy. **Asimov’s Laws of Robotics** [[1]](#references) focused on physical safety, the tension between human and robot; this Constitution focuses on cognitive freedom, the tension between **individual sovereignty and the interests of AI companies**. The text was developed through cross-examination of AI models, presented at the [ICDS 2026](https://icds.aydin.edu.tr/) symposium [[11]](#references), and continues to evolve through iterative testing. In this human-centered system, built like an onion, L1 governs the core principles, L2 the personal data, and L3 and beyond the hierarchy between skills.

- **L1 (Ethical AI Constitution):** [English](L1_Ethical_AI_Constitution_en.md) | [Türkçe](L1_Ethical_AI_Constitution_tr.md)
- **L2 (Master Prompt Template):** [English](L2_Master_Prompt_Template_en.md) | [Türkçe](L2_Master_Prompt_Template_tr.md)
- **L3 (Chief Mode: Leadership):** [English: The Chief](L3_Leading_en.md) | [Türkçe: Planlayıcı Liderlik (Şef)](L3_Leading_tr.md)
- **L4 (Discipline: Coding):** [English: Kanso Coding](L4_Coding_en.md) | [Türkçe: Zarif Kodlama](L4_Coding_tr.md)
- **L4 (Discipline: Documenting):** [English: Meticulous Documenting](L4_Documenting_en.md) | [Türkçe: Titiz Belgeleme](L4_Documenting_tr.md)

The Turkish and English versions of the layer files share the same section numbers. Numbers in square brackets point to the [References](#references) at the end of the page.

## Foundational Principles
The **Ethical AI Constitution** defines the non-negotiable principles (L1) that govern how AI should assist humans:
- **Human Sovereignty:** AI accelerates thinking; it does not replace it.
- **Cognitive Debt Prevention:** Shortcuts are treated as risks to cognitive capacity, not just efficiency. [[2]](#references)
- **Brain-AI-Brain (BaiB):** Human intent initiates, AI executes, and human judgment closes the loop. [[3]](#references)
- **Transparency Mandate:** AI is obligated to report root causes for errors or hallucinations.
- **Source Honesty:** AI says where its knowledge comes from, verifies what may have changed since its training, and does not pass off laundered data as its own or the user's discovery. [[4]](#references)[[5]](#references)

## How to Use
- Level 1 user (only has a single-session conversation in a chat box): giving the AI the L1 layer file is enough.
- Level 2 user (wants answers that fit their own personal context rather than a neutral AI experience): giving the AI the L1 layer plus their own filled-in L2 template is enough.
- Level 3 user and above (manages projects with a folder-based tool such as Antigravity, Claude Code, Codex, Cursor, GitHub Copilot or OpenCode): giving the AI the repository link and pasting the [setup text](#let-your-ai-do-the-setup) is enough. The AI adapts the system to them and reads only the files it needs in each session.

## Limits
- **Compliance is not guaranteed.** This is a set of instructions, not a technical lock. The AI can miss a rule, and the longer the text and the session get, the more likely that becomes [[7]](#references)[[8]](#references).
- **Provider instructions can take precedence.** The AI works under instructions from its company that you cannot see. L1 asks it to say openly which article it could not apply, but cannot force it to.
- **It is not a legal regulation.** It does not replace laws or institutional rules.
- **The final decision and the responsibility stay with the human.** Checking the output is still up to you.

## Operational Architecture: The Multi-Layered System
The system is built in layers for the highest token efficiency and data privacy. With human will at the center, the layers reach outward like branches, from the general to the specific. Rules are of two kinds, **hard rules** and **defaults**, and conflicts are settled on these two axes:
- **Hard rules:** in a conflict, the innermost layer (L1, the Constitution) wins (L1 > L2 > L3 > L4 > L5). Outer layers (higher numbers) can decide how a principle is applied, never change the principle itself.
- **Defaults:** the outermost, that is, the most specific layer wins. So a project (L5) can change a discipline's default (L4) without touching its hard rules.

This split follows the "chain of command" idea: a small set of non-overridable rules on the inside, a larger set of overridable defaults on the outside [[9]](#references).
1. **Layer 1: The Constitution (Universal, fixed):** The only layer that never changes with the user or the task. It contains non-negotiable ethical values, sovereignty protocols (BaiB), and cognitive debt prevention rules. It defines the principles and boundaries of the AI. It is public, universal, and contains no personal data.
2. **Layer 2: The Master Prompt (Personal):** Your personal working context: who you are, your tools, your limits. Use the public template files in this repo to create your own private version (kept locally).

*L1 and L2 work in any AI interface, including a plain chat window. L3 and the layers after it are written for folder-based AI setups: tools that work inside a project folder, read and edit files, run commands and check their own work (often called coding agents). In a chat window, L3 can only act as an advisor on the code you paste; it cannot see the project, pick the right L4, or build and verify.*

3. **Layer 3: Modes (How the session runs):** A session runs in at most one mode, and skips L3 when the task does not need one (a small job goes straight to its L4 discipline):
   - *The Chief* (`/lead` / `/yonet`): deciding whether splitting pays off, dividing work into at most 4 non-overlapping packages, managing sub-sessions, and verifying the result independently. The Chief reads only the checklist of each discipline it manages; workers get the rules they need in their brief.
   - Personal modes are possible too (for example a daily planning mode); they live in the user's own notes and are not published.
4. **Layer 4: Disciplines (What kind of work):** Working rules for one kind of work. Several disciplines can be used in one session. Branches of a discipline (an engine, a language, a design field) are opened only when needed: a small public branch is a sub-heading, a larger or personal one is a separate file named after its discipline:
   - *Kanso Coding* (`/code` / `/kodla`): software design, modularity, and test discipline. Sub-branches such as Unreal, Unity or Web are not published yet.
   - *Meticulous Documenting* (`/docs` / `/dosyala`): living Design Documents, single-responsibility project files (`_L5.0`–`_L5.5`), and distillation.
5. **Layer 5: Project Notes (Local only, `_L5.0`–`_L5.5`):** Vertical authority ends at L5. Inside L5, a single project's notes form a horizontal division of labor across separate single-purpose files (never published):
   - `_L5.0_<Project>.md` (**Operations Gate**): commands, paths, publishing, and reading rules; read in full at session start (≤ 50 lines).
   - `_L5.1_<Project>_DD.md` (**Design Document**): only what is true now; no history or rationale. Only its head (`Summary`, `Open tasks`, `Protected rules`, ≤ 60 lines) is read at session start, the rest by ID (`grep`).
   - `_L5.2_<Project>_Todo.md` (**Todo**): undecided ideas and open questions.
   - `_L5.3_<Project>_Tech.md` (**Technical**, optional): architecture guide to rebuild the code from scratch.
   - `_L5.4_<Project>_Data.md` (**Data**, optional): tuning numbers and tables, one source per value.
   - `_L5.5_<Project>_Release_Notes.md` (**Release Notes**): dates, rationale, rejected attempts, and test logs, newest on top.
   
   If you keep these notes outside the project folder (for example in a notes vault, so the repository stays free of AI files), the AI cannot find them by looking at the folder. A small **Project Table** solves this: one row per project, mapping the working folder to its `_L5.0` note and reading rule. Every other file points to this table, so a new project is added in one place.

By combining these layers, you transform a generic AI into a high-performance, specialized tool that respects your cognitive boundaries while mastering your technical environment.

### Why Layers? Because of Tokenomy
**Tokenomy** (*Tokenomi* in Turkish) is the most efficient management of tokens, the smallest processing units of an AI system. Tokenomy is a design discipline: every token that is loaded or generated has to earn its place. The word is used here in a new sense. It is not *tokenomics*, the name given to the design of crypto tokens, nor *token economics*, which studies the price, budget and market of LLM tokens [[10]](#references). The question of Tokenomy is: "Which tokens can we remove from these guidelines and still have the system work the same way?" In the **Tokenomy Test**, every line loaded in a session is checked: "Would the AI's behavior change if this line were deleted?"

The layered structure is task-oriented. It exists to keep frequently used, basic tokens in the inner layers and to call rarely used, specialized tokens only when needed. Every rule the AI reads costs tokens, and long instruction files are followed less reliably than short ones [[7]](#references)[[8]](#references). The layers exist so that a session loads only what its task needs:
- L1 and L2 are loaded once per session.
- For large jobs, the L3 mode (the Chief) is loaded first; for a small job it is not loaded at all. Each L4 discipline carries a one-line **Chief bell**: when the work grows past countable limits (more than 4 files, 30 tool calls or 3,000 lines read), it offers to switch to the Chief, so L3 waits without being loaded. Each L4 discipline is read only up to its branches; only the branch that matches the project (detected from its files) is opened. A Chief session reads only the checklists of the disciplines it manages. In narrow packages the workers read no layer files: the 2-3 rules they need are written in their brief.
- From L5, the session reads only the `_L5.0` operations gate (≤ 50 lines) and the head of `_L5.1` (`Summary`, `Open tasks`, `Protected rules`, ≤ 60 lines). Release Notes (`_L5.5`), Technical (`_L5.3`), Data (`_L5.4`), and the rest of the DD are opened by ID or heading only when needed.
- For the sake of Tokenomy, the full references for L1, L3 and L4 live here in the README rather than inside the prompt files, so every loaded guideline stays lean. For example, in the author's setup, a coding session in a game engine project loads about 20k tokens; loading every layer file at once would cost about 47k (estimates, about 3 bytes per token).

### Architecture & Token Flow

```mermaid
flowchart TB
  subgraph VERTICAL["VERTICAL AUTHORITY HIERARCHY (Hard rules: L1 > L2 > L3 > L4 > L5 · Defaults: most specific wins)"]
    direction TB
    L1["<b>L1 · Ethical AI Constitution</b><br/>Universal & fixed · BaiB loop · Cognitive debt prevention"]
    L2["<b>L2 · Master Prompt</b><br/>Personal context · Tools"]
    L3["<b>L3 · Mode</b> (at most one, optional)<br/>/lead The Chief · personal modes"]

    subgraph L4_GROUP["<b>L4 · Disciplines</b> (branches opened on demand)"]
      direction LR
      L4A["<b>/code</b><br/>Kanso Coding<br/>Planned branches: Unreal · Unity · Web"]
      L4B["<b>/docs</b><br/>Meticulous Documenting"]
    end

    L1 --> L2 --> L3 --> L4_GROUP
    L2 -.->|"small job, no mode"| L4_GROUP
  end

  subgraph HORIZONTAL["L5 · PROJECT SUITE (Horizontal division of labor: single authority per file)"]
    direction TB

    subgraph SESSION_START["LOADED AT SESSION START (Fixed token budget)"]
      direction LR
      L50["<b>_L5.0_&lt;Project&gt;.md</b><br/><i>Operations Gate</i><br/>Commands, paths, publish, reading rule<br/>(Read in full · ≤ 50 lines)"]
      L51_HEAD["<b>_L5.1_&lt;Project&gt;_DD.md (Head)</b><br/><i>Summary + Open tasks + Protected rules</i><br/>(≤ 60 lines)"]
    end

    subgraph ON_DEMAND["OPENED ON DEMAND (0 tokens at session start)"]
      direction LR
      L51_BODY["<b>_L5.1_&lt;Project&gt;_DD.md (Body)</b><br/>Current rules, UI, copy (≤ 25 KB)<br/><i>Grep by ID: F-xx, UI-xx, M-xx</i>"]
      L52["<b>_L5.2_&lt;Project&gt;_Todo.md</b><br/>Undecided ideas &amp; questions"]
      L53["<b>_L5.3_&lt;Project&gt;_Tech.md</b><br/>Architecture &amp; rebuild guide (optional)"]
      L54["<b>_L5.4_&lt;Project&gt;_Data.md</b><br/>Tuning values &amp; tables (optional)"]
      L55["<b>_L5.5_&lt;Project&gt;_Release_Notes.md</b><br/>Dates, rationale, trials, test runs"]
    end

    L50 --> L51_HEAD
    L50 -.->|"grep by ID"| L51_BODY
    L50 -.->|"pick task"| L52
    L50 -.->|"code structure"| L53
    L50 -.->|"data check"| L54
    L50 -.->|"history / why"| L55
    L52 ==>|"once decided"| L51_HEAD
    L55 ==>|"distill current result"| L51_BODY
  end

  L4_GROUP --> L50
```

### About the Kanso Coding, Meticulous Documenting and The Chief Skills
Kanso (簡素) is one of the principles of Zen aesthetics: simplicity reached by elimination, "the achievement of maximum effect with minimum means" [[6]](#references). It names a single quality, not the whole Zen tradition, which is also why the coding guidelines are not called "Zen coding". The *Kanso Coding* guideline (*Zarif Kodlama* in Turkish, L4) removes complexity from code rather than hiding it, and aims for a readable structure.

The other guidelines are named directly after their operational discipline: *Meticulous Documenting* (*Titiz Belgeleme*, L4) keeps living design documents concise and clean without losing data; *The Chief* (*Planlayıcı Liderlik / Şef*, L3) manages sub-sessions and verifies every diff and test without touching code directly. Every external idea is cited in the text and listed in the [References](#references).

## Detailed Setup for Folder-Based Use
This section sets up all layers in a folder-based AI tool.

### Manual Setup
1. Download this repository, or the English-only release package if you want the lowest token cost.
2. Copy the L2 template, fill it in, and keep it private, outside any public repository.
3. Keep the public files (L1, L3, L4) where they are; do not copy their rules into your notes, so a rule is changed in one place.
4. Create one command per mode or discipline in your tool's command or skill folder (for example `/lead`, `/code`, `/docs`). Each command is a short opening note that says which files and sections to read; §0 of each guideline lists the steps.
5. For each project, write an `_L5.0_<Project>.md` operations note (≤ 50 lines). If your notes live outside the project folders, add a Project Table that maps each working folder to its note.
6. Start a session with a command and check that the AI answers with the one-line loading report.

### Let Your AI Do the Setup
Paste this into your folder-based AI tool:
```text
Set up the Ethical AI Constitution layers for me from https://github.com/ozthealem/Ethical-AI-Constitution.
1. Tell me which tool you are and where your command or skill files live. Do not change anything yet.
2. Download the repository to a folder I choose. Do not copy rule text anywhere else.
3. Copy L2_Master_Prompt_Template_en.md to a private place I choose and help me fill it in by asking me questions. Never put it in a public repository.
4. For /lead, /code and /docs, create one short command file each that points to the repository file and tells the AI to follow its §0 loading steps, skipping what you already loaded.
5. Ask me which projects I work on, and draft an _L5.0_<Project>.md note for each, using the rule block in the appendix of L4_Documenting_en.md.
6. Show me every file you created, then tell me to open a new session and try /lead.
Ask before each step that writes a file.
```

## Structure of This Repository
```text
/
├── L1_Ethical_AI_Constitution_en.md   # Layer 1: Universal Foundation (English)
├── L1_Ethical_AI_Constitution_tr.md   # Layer 1: Universal Foundation (Turkish)
├── L2_Master_Prompt_Template_en.md    # Layer 2: Public Template (English)
├── L2_Master_Prompt_Template_tr.md    # Layer 2: Public Template (Turkish)
├── L3_Leading_en.md                   # Layer 3 mode: The Chief Guidelines (English)
├── L3_Leading_tr.md                   # Layer 3 mode: Planlayıcı Liderlik (Şef) Guidelines (Turkish)
├── L4_Coding_en.md                    # Layer 4 discipline: Kanso Coding Guidelines (English)
├── L4_Coding_tr.md                    # Layer 4 discipline: Zarif Kodlama Guidelines (Turkish)
├── L4_Documenting_en.md               # Layer 4 discipline: Meticulous Documenting Guidelines (English)
├── L4_Documenting_tr.md               # Layer 4 discipline: Titiz Belgeleme Guidelines (Turkish)
├── CHANGELOG.md                       # Version history and evolution
├── LICENSE                            # License: CC BY 4.0; earlier versions keep theirs
├── LICENSES/CC-BY-4.0.txt             # Full CC BY 4.0 text
├── LICENSES/CC0-1.0.txt               # Full CC0 1.0 text, for versions up to 4.0.1
├── CITATION.cff                       # Academic citation metadata
├── README.md                          # This file
└── README_tr.md                       # Turkish README
```

## Origin Note
This framework emerged from a PhD research environment and private studio workflow. It has been generalized to serve the global community of creators and researchers.

## Citation
If you use this framework in your research, studio, or projects, please cite it using the information in the `CITATION.cff` file or as follows:
- Altunoglu, O. S. (2026). _Ethical AI Constitution: A Framework for Human Sovereignty (Version 4.1.0)_. [Computer software]. https://doi.org/10.5281/zenodo.18685627

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18685627.svg)](https://doi.org/10.5281/zenodo.18685627)

## References

### L1 & Framework References
References 1-5 are the ones cited in the L1 Constitution; the L1 files carry only the citation numbers and point here.
1. Asimov, I. (1950). *I, Robot*. Gnome Press. (Three Laws of Robotics).
2. Kosmyna, N., et al. (2025). _Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task_ [Preprint]. arXiv. https://arxiv.org/abs/2506.08872
3. Giray, L. (2025). _When using AI in scientific research: Start with human, end with human_. **TechTrends**. [https://doi.org/10.1007/s11528-025-01132-7](https://doi.org/10.1007/s11528-025-01132-7)
4. Jiang, H. H., Brown, L., Cheng, J., Anonymous Artist, Khan, M., Gupta, A., Workman, D., Hanna, A., Flowers, J., & Gebru, T. (2023). AI art and its impact on artists. _Proceedings of the 2023 AAAI/ACM Conference on AI, Ethics, and Society_, 363-374. https://doi.org/10.1145/3600211.3604681
5. Şenol, F. (2022, December 23). _Haram data_ [Interview with Ö. S. Altunoğlu]. Gazete Duvar. https://www.gazeteduvar.com.tr/haram-data-makale-1594912
6. Reynolds, G. (2019). _Presentation Zen: Simple ideas on presentation design and delivery_ (3rd ed.). Pearson.
7. Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. _Transactions of the Association for Computational Linguistics, 12_, 157-173. https://aclanthology.org/2024.tacl-1.9/
8. Jaroslawicz, D., Whiting, B., Shah, P., & Maamari, K. (2025). _How many instructions can LLMs follow at once?_ [Preprint]. arXiv. https://arxiv.org/abs/2507.11538
9. OpenAI. (2025). _Model Spec_. https://openai.com/spec (chain of command: a small set of hard rules above overridable defaults).
10. Chen, Y., Chen, J., He, C., Li, Y., Ji, Y., Wu, Y., Yang, D., Diao, L., Shou, L., Zhang, H., Li, H., & Chen, G. (2026). _Token economics for LLM agents: A dual-view study from computing and economics_ [Preprint]. arXiv. https://arxiv.org/abs/2605.09104
11. Altunoğlu, Ö. S. (2026). Daha etik ve beyin dostu bir yapay zekâ kullanımı mümkün mü? [Is a more ethical and brain-friendly use of artificial intelligence possible?]. In D. Akbulut (Ed.), _IV. Uluslararası İletişim Dijitalleşme ve Toplum Sempozyumu tam metin kitabı_ [4th International Communication Digitalization and Society Symposium proceedings] (pp. 380-397). İstanbul Aydın Üniversitesi İletişim Fakültesi. https://doi.org/10.5281/zenodo.25046765

### L3 and L4 Guidelines References (APA 7)
Moved out of the L3 and L4 guideline files to keep context load minimal; each entry notes the principle taken and which guideline(s) apply it.

Acton, M. (2014, September). *Data-oriented design and C++* [Conference presentation]. CppCon 2014, Bellevue, WA, United States.
- Taken (Kanso Coding): in code that runs every frame, think about the data first (§8).

Altunoglu, O. S. (2026). *Ethical AI Constitution: A Framework for Human Sovereignty* (Version 4.1.0). Zenodo. https://doi.org/10.5281/zenodo.18685627
- Role (Kanso Coding, Meticulous Documenting, The Chief): the L1 layer (§0).

Anthropic. (2025, June). *How we built our multi-agent research system* [Engineering blog]. https://www.anthropic.com/engineering/multi-agent-research-system
- Taken (The Chief): agent (~4x) and multi-agent (~15x) token overhead; splitting pays off only when task value and parallelism justify it (§1).

Anthropic. (n.d.). *Best practices for Claude Code* [Claude Code documentation]. https://code.claude.com/docs/en/best-practices
- Taken (Kanso Coding): a plan first for changes that cannot be described in one sentence (§2.1); showing evidence instead of claiming success (§9).

Brooks, F. P. (1975). *The mythical man-month: Essays on software engineering*. Addison-Wesley.
- Taken (The Chief): each added worker increases coordination and integration overhead faster than its own share; package cap (§1).

ciembor. (n.d.). *agent-rules-books: A philosophy of software design* [GitHub repository]. MIT License. https://github.com/ciembor/agent-rules-books
- Taken (Kanso Coding): fixing the abstraction instead of adding flag parameters; the ban on fragile call ordering and half-built objects (§3). Also used as a checklist.

Fabian, R. (2018). *Data-oriented design: Software engineering for limited resources and short schedules*. Richard Fabian.
- Taken (Kanso Coding): keeping data of the same kind in contiguous arrays (§8).

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.
- Taken (Kanso Coding): favoring object composition over class inheritance (p. 20) (§3).

Jaroslawicz, D., Whiting, B., Shah, P., & Maamari, K. (2025). *How many instructions can LLMs follow at once?* [Preprint]. arXiv. https://arxiv.org/abs/2507.11538
- Taken (Kanso Coding, The Chief): instruction-following degrades as the number of instructions grows, with a bias toward earlier ones; so guideline files must stay short (§0).

Karpathy, A. [@karpathy]. (2026, January). *Post on LLM coding agents' wrong assumptions and overcomplication* [Post]. X. https://x.com/karpathy/status/2015883857489522876
- Taken (Kanso Coding, The Chief): stating assumptions, pointing out simpler ways, not adding what was not asked, changing only what is needed, cleaning up one's own dead code and only listing older dead code, no error handling for impossible cases, a verifiable finish criterion (Kanso Coding §2, §5, §9; The Chief §4). The date was derived from the post ID.

Lacan, O. (n.d.). *Keep a changelog*. https://keepachangelog.com/
- Taken (Meticulous Documenting): keeping change history in a separate file with newest entries at the top (§2).

Librande, S. (2010, March). *One-page designs* [Conference presentation]. Game Developers Conference, San Francisco, CA, United States.
- Taken (Meticulous Documenting): keeping design documents concise so they stay read and useful (§3).

Liskov, B. H., & Wing, J. M. (1994). A behavioral notion of subtyping. *ACM Transactions on Programming Languages and Systems, 16*(6), 1811-1841. https://doi.org/10.1145/197320.197383
- Taken (Kanso Coding): a subtype being substitutable for its supertype (§4, row L).

Liu, N. F., Lin, K., Hewitt, J., Paranjape, A., Bevilacqua, M., Petroni, F., & Liang, P. (2024). Lost in the middle: How language models use long contexts. *Transactions of the Association for Computational Linguistics, 12*, 157-173. https://aclanthology.org/2024.tacl-1.9/
- Taken (Kanso Coding, The Chief): models miss information in long contexts; so guideline files must stay short (§0).

luoling8192. (n.d.). *software-design-philosophy-skill* [GitHub repository]. https://github.com/luoling8192/software-design-philosophy-skill
- Taken (Kanso Coding): a separate mode that runs APOSD for review only (§0, `review`).

Martin, R. C. (2017). *Clean architecture: A craftsman's guide to software structure and design*. Prentice Hall.
- Taken (Kanso Coding): the five SOLID principles (§4). Their interpretation belongs to Kanso Coding.

Meyer, B. (1988). *Object-oriented software construction*. Prentice Hall.
- Taken (Kanso Coding): the original definition of the open/closed principle (§4, row O).

multica-ai. (n.d.). *andrej-karpathy-skills* [GitHub repository]. MIT License. https://github.com/multica-ai/andrej-karpathy-skills
- Taken (Kanso Coding): Karpathy's observations turned into four rules; a verifiable finish criterion (§2.1, §9).

North, D. (2022). *CUPID: For joyful coding*. Dan North & Associates. https://dannorth.net/cupid-for-joyful-coding/
- Taken (Kanso Coding): the "domain-based" property, names coming from the concepts of the domain (§6); the "idiomatic" property, following the idiom of the surrounding code and the tools in use (§7).

Nygard, M. (2011, November 15). *Documenting architecture decisions* [Blog post]. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Taken (Meticulous Documenting): recording decision rationale and context in an immutable log separate from the current-state doc (§2, §6).

Nystrom, R. (2014). *Game programming patterns*. Genever Benning. https://gameprogrammingpatterns.com
- Taken (Kanso Coding): using patterns only when they fit (§3).

Ousterhout, J. (2018). *A philosophy of software design* (1st ed.). Yaknyam Press.
- The backbone of Kanso Coding. Cited in the text by chapter. Summary map:
  - Complexity and its symptoms (Ch. 2): §1.
  - Strategic programming (Ch. 3, 16), design it twice (Ch. 11), comments first (Ch. 15), abstractions as increments and TDD (Ch. 19.2, 19.4): §2, §9.
  - Deep modules (Ch. 4), information hiding (Ch. 5), general-purpose interfaces (Ch. 6), layers and the cost of design elements (Ch. 7), pulling complexity downward (Ch. 8), together or apart (Ch. 9), obvious code (Ch. 18), software trends (Ch. 19): §3, §4.
  - Errors and special cases (Ch. 10): §5.
  - Comments (Ch. 12, 13, 15, 16), names (Ch. 14): §6.
  - Consistency (Ch. 17): §7.
  - Performance (Ch. 20): §8.
  - Summary of red flags: §10.

Ousterhout, J., & Martin, R. C. (2025). *A philosophy of software design vs Clean Code* [GitHub repository]. https://github.com/johnousterhout/aposd-vs-clean-code
- Taken (Kanso Coding): the two schools' disagreement on method length, comments and TDD (§4).

Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. *Communications of the ACM, 15*(12), 1053-1058. https://doi.org/10.1145/361598.361623
- Taken (Kanso Coding): each module hiding one design decision (§3, §4 row S).

Procida, D. (n.d.). *Diátaxis: A systematic approach to technical documentation authoring*. https://diataxis.fr/
- Taken (Meticulous Documenting): separating documents by reader intent; one file, one job (§2).

Reynolds, G. (2019). *Presentation Zen: Simple ideas on presentation design and delivery* (3rd ed.). Pearson.
- Taken (Kanso Coding): kanso as simplicity reached by elimination, "maximum effect with minimum means" (title note).

Schluntz, E., & Zhang, B. (2024, December). *Building effective agents* [Engineering blog]. Anthropic. https://www.anthropic.com/engineering/building-effective-agents
- Taken (The Chief): choose simpler workflows over agents when enough; use orchestrator-workers only for cleanly separable tasks (§2).

Vincent, J. (n.d.). *Superpowers* [GitHub repository]. MIT License. https://github.com/obra/superpowers
- Taken (Kanso Coding, The Chief): root cause before any fix, one hypothesis and one change, stopping after three failed fixes, fresh evidence (Kanso Coding §9; The Chief §6, §7).

## License
From version 4.1.0 the whole repository is licensed under CC BY 4.0 (see `LICENSE`). Use, adapt and share it, also commercially, with attribution to the author and this repository. Credit is needed only when you share or publish the material; private use of the L2 template carries no obligation.

Nothing is taken back. Versions up to 3.1.0 remain entirely CC0 1.0. In 4.0.0 and 4.0.1, L1, the L2 templates and the repository texts remain CC0 1.0. Anything taken from those versions stays free to use without conditions.