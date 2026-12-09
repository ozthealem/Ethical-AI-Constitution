---
version: "4.1.0"
date: 2026-11-24
lang: en
license: CC-BY-4.0 (Altunoglu, 2026)
---
# Meticulous Documenting: L4 Design Document Guidelines

Working instructions for an AI that writes and maintains a design document (DD; GDD in games). Each rule names a situation and what to do in it. **The DD is the product as it is now.** History, rationale and experiments go to other files. Taking notes is free; the note goes to the right file.

L4 is for folder-based AIs. In a chat window, working on a pasted document, it can only act as an advisor.

Layers: L1 and L2 always apply. This file is an **L4** discipline and is read for document work. A session working with another discipline (for example Kanso Coding) that needs to write to the DD applies only §4-§6. For that, the rule block at the end of the `_L5.0` note (§9) is enough; this whole file is not loaded. For hard rules the lower-numbered layer wins (L1 > L2 > L3 > L4 > L5); for defaults the most specific layer (L5) wins.

## 0. Loading

This file is loaded by a command (for example `/docs`). In order:

1. Read L1: the Ethical AI Constitution (Altunoglu, 2026).
2. Read L2: the user's Master Prompt. Write only "L1 and L2 loaded."
3. Read this file. Find the `_L5.0_<Project>.md` note from the Project Table and follow its reading rule.
4. Write one line: "L4 Meticulous Documenting loaded: L5 `<project>`." Count only the files you actually read.
5. Look at the command's argument:
   - `review`: write nothing. Review the DD against the list in §10. For each problem write the file, line and proposed place.
   - `distill`: apply §7.
   - Any other text: treat it as the task.
   - No argument: ask for the task.

Do not change this file without the user's approval.

## 1. Referee question

Ask at every write: **How many lines must someone who remembers nothing (including the AI in the next session) read to do the right work from this document?** If the number goes up, the write is wrong.

The deletion test is the short form of the same question: "If this sentence were deleted, would the product be built wrong?" If the answer is no, the sentence does not stay in the DD.

**Chief bell:** If a change plan needs independent parts in more than 4 files that could go to separate workers (a change that must land together, or the same change made by one script, counts as one part; reading and review do not count here), or you have passed 30 tool calls or 3,000 lines read and the work is not done, stop and ask once: "Shall we switch to the Chief (L3)?" If the answer is no, do not ask again in this session; if yes, load L3 Planning Leadership in the same session without rereading layers already loaded.

## 2. Document layers

The vertical authority hierarchy ends at L5. Inside L5 there is a horizontal division of labour; each file has one job and is separated by its reader's purpose (Procida, n.d.):

| Information | File (`_L5.0`-`_L5.5`) | Form |
|---|---|---|
| Publishing, build, server, backup, commands, reading rule | **`_L5.0_<Project>.md`** (operations gate) | Overwritten; read in full (≤ 50 lines, File Map excluded) |
| Current rules, functions, screens, text, behaviour | **`_L5.1_<Project>_DD.md`** (design document) | Overwritten; head is read |
| Ideas awaiting a decision | **`_L5.2_<Project>_Todo.md`** | Deleted once decided, written into the DD |
| How to build the code from scratch | **`_L5.3_<Project>_Tech.md`** *(optional)* | Overwritten; opened by heading |
| Numbers, setting values, content lists | **`_L5.4_<Project>_Data.md`** *(optional)* | Table; each value in one place |
| Dates, reasons, old states, experiments, test results | **`_L5.5_<Project>_Release_Notes.md`** | Appended; newest note on top (Lacan, n.d.) |

A decision's rationale is not deleted; it stays as a permanent record in the Release Notes. The DD carries only the result. This adapts the "decision and context as a separate, immutable record" principle of architecture decision records (Nygard, 2011). A small project opens only `_L5.0`, `_L5.1`, `_L5.2` and `_L5.5`; `_L5.3` and `_L5.4` are added as the project grows.

## 3. DD skeleton and budget

| Section | Content | Budget |
|---|---|---|
| `## Summary` | What, for whom, core loop, principle | ≤ 15 lines |
| `## Open tasks` | Only decided work waiting for code | ≤ 30 lines |
| `## Protected rules` | Invariant rules | ≤ 15 lines |
| Rule sections | Function or rule (`F-xx`, in games `G-xx`), interface (`UI-xx` / `S-xx`), text (`T-xx`) | — |
| **Total** | | **≤ 25 KB** (about 7-8 thousand tokens) |

The first three sections are read every session; together they do not exceed 60 lines. The `_L5.0` reading rule points to where these three sections end. If a design idea does not fit on one page, the problem is usually the idea itself (Librande, 2010).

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
4. The formula stays in the DD, its value in Data (`_L5.4`). Do not repeat the number in the DD.
5. **The status tag is one word:** `[awaiting code]`, `[in code]`, `[mockup]`.
6. Use **definition mood**: "When clicked, validates and saves the form." Do not use narrative mood ("the user asked, so I…").
7. If three or more objects carry the same fields, use a table. Do not build a table for a single object.
8. The same information does not stand in two places. The second place refers by ID only.
9. Write placeholders as code: `<project>`. A bare `<...>` is an HTML tag in Markdown and breaks the headings and lists below it.
10. `_L5.0` carries a **File Map** right under its title: clickable links to the project's notes (`[[_L5.1_<Project>_DD]]`). Links stand only in the map; elsewhere a note is named by its short name (`_L5.1`).

## 5. Patterns banned in the DD

| Banned | Where it moves |
|---|---|
| Date and approval parentheses: "(10 March, approved 14 March)" | Release Notes (`_L5.5`) |
| "Formerly", "now", "called … until", "changed in vX" | Release Notes (`_L5.5`) |
| "Deleted", "disliked", "first try" | Release Notes (`_L5.5`) |
| Experiments and test results | Release Notes > Appendix. At most a one-line result stays in the DD. |
| "User decision:" rationale | Release Notes. Only the rule itself stays in the DD. |
| Publishing, build, server, backup and environment settings | Operations gate (`_L5.0`) |

## 6. When told "take a note"

1. **Raw record:** Write version, date, what and why at the top of the Release Notes (`_L5.5`). This part is free text.
2. **Distillation:** In the DD (`_L5.1`) update only the changed object's line. Do not add a new paragraph.
3. **If it is pending:** It goes to Todo (`_L5.2`).

Even if the user says "write it in the DD", step 1 is not skipped. The rationale always stays in the Release Notes, so no information is lost.

## 7. Distilling (`/docs distill`)

1. **Back up first.** Follow the backup rule in `_L5.0`.
2. Work through the DD section by section. Apply the §1 deletion test to every sentence:
   - Current rule: stays in the DD in §4 form.
   - History, rationale, experiment: **moved** to the Release Notes (`_L5.5`).
   - Operations information: moved to `_L5.0`.
3. **No information is deleted, it only changes place.**
4. At the end give a count table: lines before and after per section, number of moved items and target file.
5. Show that no rule was lost: every ID or rule in the old DD must be found in the new DD or in the file it moved to.
6. If you find an ambiguity in the design (two items contradict), do not choose yourself; write it in Todo (`_L5.2`) and ask the user.
7. In a large DD this work can be split into packages with the L3 Planning Leadership (Chief) mode. Each package takes separate sections; only one merge package writes to the Release Notes and `_L5.0`, and the chief audits it.

## 8. Maintenance rhythm

| When | What |
|---|---|
| End of every release | Finished work is deleted from Open tasks; the object's tag becomes `[in code]` |
| DD passes 25 KB | `/docs distill` |
| Release Notes pass 40 KB | The old part moves to an archive; the main file keeps the last few releases |
| Undecided Todo item older than 30 days | Ask the user |

## 9. `_L5.0` rule block

Copied once to the end of `_L5.0` when the project is set up. Its text is in the **Appendix** at the end of this file; it is not read in a session.

## 10. Checklist before finishing

Every item that comes out "yes" is a problem:

1. Did the DD pass 25 KB, or the first three sections pass 60 lines?
2. Is there an item longer than 2 lines (40 words)?
3. Does a single item describe more than one object?
4. Does the DD contain a date parenthesis, an approval note or "formerly/now/deleted"?
5. Does a number stand both in the DD and in Data (`_L5.4`)?
6. Is there an object heading without an ID?
7. Does a piece of information stand in two files?
8. Was a rule lost in distillation?
9. Did you make a design decision instead of the user?
10. **Referee question:** After this change, did the number of lines one must read to do the right work go up?

Items 1-7 can be checked automatically by a script (file size, word count, date pattern, banned words, headings without ID). The script goes in the project's test folder.

# References
In-text citations follow APA 7; rules without a source are this guideline's own decisions. Full references and the ideas taken from each source are in the repository's README: https://github.com/ozthealem/Ethical-AI-Constitution#references

# Appendix: rule block to add to `_L5.0`

For sessions that do not load this file, put this at the end of the `_L5.0` file (7 lines):

```markdown
**Document rule (L4 Meticulous Documenting):** The DD (`_L5.1`) writes only what is current; it does not write history, rationale or experiments.
- Date, reason, experiment → `_L5.5` (on top). Pending → `_L5.2`. Operations → this `_L5.0` note.
- One item = one object = at most 2 lines (≤40 words). ID: `### UI-04 Name [status]`.
- Banned in the DD: date parentheses, history/old-state narration, deletion/liking notes, decision rationale, long test results.
- "Take a note": first a raw record at the top of `_L5.5`, then only the changed line in the DD.
- Reading: this `_L5.0` + the DD's Summary, Open tasks and Protected rules sections. The rest by ID with grep.
```
