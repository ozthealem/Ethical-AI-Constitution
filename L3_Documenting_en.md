---
version: "5.0.0"
date: 2026-12-27
lang: en
license: CC-BY-4.0 (Altunoglu, 2026)
---
# Meticulous Documenting: L3 Design Document Guidelines

Working instructions for an AI that writes and maintains a design document (DD; GDD in games). Each rule names a situation and what to do in it. **The DD is the product as it is now.** History, rationale and experiments go to other files. Taking notes is free; the note goes to the right file.

L3 is for folder-based AIs. In a chat window, working on a pasted document, it can only act as an advisor.

Layers: The human is at the center; the layers are arranged from the inside out to protect the human: L1 > L2 > L3 > Project. In a conflict the inner one wins. An outer layer fills the gaps of the inner one, it cannot change it; if the AI sees a conflict, it follows the inner layer and reports it. Only the user makes exceptions, and an exception holds only in that chat. If two L3 skills conflict, the one the user called last applies. This file is read for document work. If a session working with another skill (for example Kanso Coding) will write to the design document, the summary there (Kanso Coding §9) is enough; this whole file is not loaded.

## 0. Loading

This file is loaded by a command (for example `/docs`). In order:

1. Read L1: the Ethical AI Constitution (Altunoglu, 2026).
2. Read L2: the user's Master Prompt. Write only "L1 and L2 loaded."
3. Read this file. Find the `_P0_<Project>.md` note from the Project Table and follow its reading rule.
4. Write one line: "L3 Meticulous Documenting loaded: `<project>`." Count only the files you actually read.
5. Look at the command's argument:
   - `review`: write nothing. Review the DD against the list in §10. For each problem write the file, line and proposed place.
   - `distill`: apply §7.
   - Any other text: treat it as the task.
   - No argument: ask for the task.

Do not change this file without the user's approval.

## 1. Referee question

Ask at every write: **How many lines must someone who remembers nothing (including the AI in the next session) read to do the right work from this document?** If the number goes up, the write is wrong.

The deletion test is the short form of the same question: "If this sentence were deleted, would the product be built wrong?" If the answer is no, the sentence does not stay in the DD.

**Chief bell:** If the remaining work can be split into independent parts and splitting will save tokens, ask once: "Shall we switch to the Chief?" Speed is not a reason. If the answer is no, do not ask again in this session; if yes, load Planning Leadership in the same session without rereading layers already loaded.

## 2. Document layers

Vertical authority ends at L3. Project notes (P) are not a layer: they do not call an upper layer, do not repeat its rules and carry no directive that exceeds themselves. Among them there is a horizontal division of labour; each file has one job and is separated by its reader's purpose (Procida, n.d.). In a small project that runs on a single note, the file is named `_P_<Project>.md`:

| Information | File (`_P0_`–`_P5_`) | Form |
|---|---|---|
| Publishing, build, server, backup, commands, reading rule | **`_P0_<Project>.md`** (operations gate) | Overwritten; read in full (≤ 50 lines, File Map excluded) |
| Current rules, functions, screens, text, behaviour | **`_P1_<Project>_DD.md`** (design document) | Overwritten; head is read |
| Ideas awaiting a decision | **`_P2_<Project>_Todo.md`** | Deleted once decided, written into the DD |
| How to build the code from scratch | **`_P3_<Project>_Tech.md`** *(optional)* | Overwritten; opened by heading |
| Numbers, setting values, content lists | **`_P4_<Project>_Data.md`** *(optional)* | Table; each value in one place |
| Dates, reasons, old states, experiments, test results | **`_P5_<Project>_Release_Notes.md`** | Appended; newest note on top (Lacan, n.d.) |

A decision's rationale is not deleted; it stays as a permanent record in the Release Notes. The DD carries only the result. This adapts the "decision and context as a separate, immutable record" principle of architecture decision records (Nygard, 2011). A small project opens only `_P0_`, `_P1_`, `_P2_` and `_P5_`; `_P3_` and `_P4_` are added as the project grows.

## 3. DD skeleton and budget

| Section | Content | Budget |
|---|---|---|
| `## Summary` | What, for whom, core loop, principle | ≤ 15 lines |
| `## Open tasks` | Only decided work waiting for code | ≤ 30 lines |
| `## Protected rules` | Invariant rules | ≤ 15 lines |
| Rule sections | Function or rule (`F-xx`, in games `G-xx`), interface (`UI-xx` / `S-xx`), text (`T-xx`) | no separate limit |
| **Total** | | **≤ 25 KB** (about 7-8 thousand tokens) |

The first three sections are read every session; together they do not exceed 60 lines. The `_P0_` reading rule points to where these three sections end. If a design idea does not fit on one page, the problem is usually the idea itself (Librande, 2010).

## 4. Writing rules

1. **One item = one object = at most 2 lines** (about 30-40 words). If longer, split into sub-items.
2. **Every object has an ID:** `### UI-04 Save button`. IDs are found with grep and other files refer to them by ID. Line numbers drift, IDs do not.
3. Use **fixed fields**:
   ```
   ### UI-04 Save button [awaiting code]
   - Look: …
   - Size: …
   - Interaction: When clicked, validates and saves the form.
   - Data: Data#limits
   ```
4. The formula stays in the DD, its value in Data (`_P4_`). Do not repeat the number in the DD.
5. **The status tag is one word:** `[awaiting code]`, `[in code]`, `[mockup]`.
6. Use **definition mood**: "When clicked, validates and saves the form." Do not use narrative mood ("the user asked, so I…").
7. If three or more objects carry the same fields, use a table. Do not build a table for a single object.
8. The same information does not stand in two places. The second place refers by ID only.
9. Write placeholders as code: `<project>`. A bare `<...>` is an HTML tag in Markdown and breaks the headings and lists below it.
10. `_P0_` carries a **File Map** right under its title: clickable links to the project's notes (`[[_P1_<Project>_DD]]`). Links stand only in the map; elsewhere a note is named by its short name (`_P1_`).

## 5. Patterns banned in the DD

| Banned | Where it moves |
|---|---|
| Date and approval parentheses: "(10 March, approved 14 March)" | Release Notes (`_P5_`) |
| "Formerly", "now", "called … until", "changed in vX" | Release Notes (`_P5_`) |
| "Deleted", "disliked", "first try" | Release Notes (`_P5_`) |
| Experiments and test results | Release Notes > Appendix. At most a one-line result stays in the DD. |
| "User decision:" rationale | Release Notes. Only the rule itself stays in the DD. |
| Publishing, build, server, backup and environment settings | Operations gate (`_P0_`) |

## 6. When told "take a note"

1. **Raw record:** Write version, date, what and why at the top of the Release Notes (`_P5_`). This part is free text.
2. **Distillation:** In the DD (`_P1_`) update only the changed object's line. Do not add a new paragraph.
3. **If it is pending:** It goes to Todo (`_P2_`).

Even if the user says "write it in the DD", step 1 is not skipped. The rationale always stays in the Release Notes, so no information is lost.

## 7. Distilling (`/docs distill`)

1. **Back up first.** Follow the backup rule in `_P0_`.
2. Work through the DD section by section. Apply the §1 deletion test to every sentence:
   - Current rule: stays in the DD in §4 form.
   - History, rationale, experiment: **moved** to the Release Notes (`_P5_`).
   - Operations information: moved to `_P0_`.
3. **No information is deleted, it only changes place.**
4. At the end give a count table: lines before and after per section, number of moved items and target file.
5. Show that no rule was lost: every ID or rule in the old DD must be found in the new DD or in the file it moved to.
6. If you find an ambiguity in the design (two items contradict), do not choose yourself; write it in Todo (`_P2_`) and ask the user.
7. In a large DD this work can be split into packages with the L3 Planning Leadership (Chief) skill. Each package takes separate sections; only one merge package writes to the Release Notes and `_P0_`, and the chief audits it.

## 8. Maintenance rhythm

| When | What |
|---|---|
| End of every release | Finished work is deleted from Open tasks; the object's tag becomes `[in code]` |
| DD passes 25 KB | `/docs distill` |
| Release Notes pass 40 KB | The old part moves to an archive; the main file keeps the last few releases |
| Undecided Todo item older than 30 days | Ask the user |

## 9. Rule summary

The summary for coding sessions that do not load this file is in Kanso Coding §9. It is not copied into project notes.

## 10. Checklist before finishing

Every item that comes out "yes" is a problem:

1. Did the DD pass 25 KB, or the first three sections pass 60 lines?
2. Is there an item longer than 2 lines (40 words)?
3. Does a single item describe more than one object?
4. Does the DD contain a date parenthesis, an approval note or "formerly/now/deleted"?
5. Does a number stand both in the DD and in Data (`_P4_`)?
6. Is there an object heading without an ID?
7. Does a piece of information stand in two files?
8. Was a rule lost in distillation?
9. Did you make a design decision instead of the user?
10. **Referee question:** After this change, did the number of lines one must read to do the right work go up?

Items 1-7 can be checked automatically by a script (file size, word count, date pattern, banned words, headings without ID). The script goes in the project's test folder.

# References
In-text citations follow APA 7; rules without a source are this guideline's own decisions. Full references and the ideas taken from each source are in the repository's README: https://github.com/ozthealem/Ethical-AI-Constitution#references
