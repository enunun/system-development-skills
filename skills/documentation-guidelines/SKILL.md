---
name: documentation-guidelines
description: Writing guidelines for any deliverable read by people who never saw the working conversation. Covers leaving out conversation residue, wording that stands on its own (translations included), affirmative phrasing, and one consistent voice. Use while writing or substantially rewriting documents, READMEs, code comments, config files, scripts, commit messages, or PR descriptions, and again to check the result before handing it over.
---

# documentation-guidelines

Follow these guidelines from the first sentence of a deliverable, and run the final check before reporting the work as done.

## Guidelines

1. **Write for the reader.** Describe the subject of the artifact. Requests, rejected options, revision history, process traces, and hedging aimed at the requester stay in the conversation. Keep what the reader depends on, such as requirements, changelogs, compatibility warnings, and documented limitations.
2. **Let constraints shape the work silently.** A rule given during the work shows in the content, wording, and defaults. Leave excluded things out instead of announcing their exclusion.
3. **Make every phrase understandable on its own.** A sentence lifted out of the artifact still makes sense to its reader. Name things by what they are, and link to any other part the sentence relies on. When translating, choose words from what the source means instead of rendering each source word.
4. **State things affirmatively.** Say what something is or does. Use a negation only when the sentence would mean something substantially different without it.
5. **Keep one voice.** Use one name per concept, one register, and one level of detail. Order sections as the reader needs them. Code comments describe the current code, and commit messages and PR descriptions describe the diff.
6. **Treat user examples as guidance.** Examples given to explain intent set audience, tone, and level of detail. They become content only when the artifact needs them.

## Final check

1. Read in full every artifact created or substantially changed in the task, including drafted commit messages and PR descriptions.
2. Rewrite every sentence that breaks a guideline. Fix by rewriting, since an added explanation is more residue.
3. Confirm that facts, code behavior, commands, and requirements are unchanged. Leave a fix that would alter meaning, and mention it in the final reply.
4. Edit the files in place and keep their language and format. Report the changes in the final reply in a sentence or two.
