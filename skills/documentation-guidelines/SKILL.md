---
name: documentation-guidelines
description: Writing guidelines for any deliverable read by people who never saw the working conversation. Covers wording that stands on its own (translations included), affirmative phrasing, leaving out conversation residue (requests, constraints, rejected options, revision history), and keeping one consistent voice. Use while writing or substantially rewriting documents, READMEs, code comments, config files, scripts, commit messages, or PR descriptions, and again to check the result before handing it over.
---

# documentation-guidelines

A deliverable is read by people who never saw the conversation that produced it. These guidelines keep a deliverable readable for them from the first draft, and give a final check before it is handed over.

## When to use

Keep the guidelines in mind from the first sentence you write, and run the final check before you report the work as done. They apply to anything a reader will open later:

- Documents, READMEs, guides, notes
- Source code, code comments, docstrings
- Config files and scripts
- Commit messages and PR descriptions

Replies that produce no artifact, such as answers, code explanations, and read-only commands, need neither.

## Guidelines

1. **Write for the reader.** Describe the subject of the artifact. Information about how or why it was made stays in the conversation unless the reader needs it. See [references/residue-patterns.md](references/residue-patterns.md).
2. **Let constraints shape the work silently.** A rule given during the work shows in what the artifact contains, its wording, and its defaults. Leave the excluded thing out instead of announcing that it is excluded. Keep a requirement the reader must satisfy, such as a minimum version. See pattern 2 in [references/residue-patterns.md](references/residue-patterns.md).
3. **Make every phrase understandable on its own.** A sentence lifted out of the artifact should still make sense to its reader. Name things by what they are instead of by labels coined in the conversation, and pick words for the meaning you intend. When translating, start from what the source means and choose the target-language words that convey it, instead of rendering each source word. See [references/wording.md](references/wording.md).
4. **State things affirmatively.** Say what something is or does. Use a negation, such as "is not" or "is distinct from", only when the sentence would mean something substantially different without it. See [references/wording.md](references/wording.md).
5. **Keep one voice.** Use one name per concept, one register, and one level of detail, and keep the structure in the order the reader needs it. See [references/consistency-checklist.md](references/consistency-checklist.md).
6. **Treat user examples as guidance.** Examples the user gave to explain their intent tell you the audience, tone, and level of detail. They become content only when the artifact truly needs them.

## Final check

1. **Collect the artifacts.** List every file you created or substantially changed in this task, plus any commit message or PR description you drafted. Read each one in full.
2. **Remove conversation residue.** For every sentence about how or why the artifact was made, decide what it is:
   - *Needed by the reader*: keep it, and phrase it for the reader.
   - *Only shaped the work*: delete it, and let the effect show in structure, wording, and defaults.
   - *Only records the conversation*: delete it.
3. **Check the wording.** Read each sentence on its own, and look for phrases that depend on missing context, literal translations, and negations the sentence can do without. Rewrite them following [references/wording.md](references/wording.md).
4. **Check consistency.** Repeated rounds of edits leave seams: mixed terminology, shifting tone, orphaned sections, duplicated points. Work through [references/consistency-checklist.md](references/consistency-checklist.md).
5. **Verify the meaning is intact.** Facts, code behavior, commands, and requirements the reader depends on must stay as they were. If a fix would alter meaning, leave the text as it is and mention it in the final reply.

## Rules for the check

- Edit the files in place, keeping a single copy of each.
- Rewrite a sentence to fix it. Fixing residue by adding an explanation only adds more residue.
- Keep a constraint, caveat, or history note when the reader needs it. Changelog entries, compatibility warnings, and documented limitations usually stay.
- Keep the artifact's language, format, and voice.
- Report the cleanup in the final reply, in a sentence or two at most unless the user asks for a full report. The artifact itself carries no record of it.

## Done when

The artifact reads as if it had been written in one pass, in one consistent voice, by someone who already knew its readers, and each sentence makes sense on its own.
