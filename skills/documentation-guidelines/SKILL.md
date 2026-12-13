---
name: documentation-guidelines
description: Writing guidelines for any deliverable read by people who never saw the working conversation. Covers leaving out conversation residue, wording that stands on its own (translations included), affirmative phrasing, strict adherence to a specified format, and one consistent voice. Use while writing or substantially rewriting documents, READMEs, code comments, config files, scripts, commit messages, or PR descriptions.
---

# documentation-guidelines

Follow these guidelines from the first sentence of a deliverable. A deliverable is finished when every sentence meets them.

1. **Write for the reader.** Describe the subject of the artifact. How the artifact was made stays in the conversation: requests and constraints, rejected options and revision history, process traces and hedging aimed at the requester.
2. **Let constraints shape the work silently.** A rule given during the work shows in the content, wording, and defaults. Leave excluded things out instead of announcing their exclusion.
3. **Make every phrase understandable on its own.** A sentence lifted out of the artifact still makes sense to its reader. Name things by what they are. Define a term before its first use when one is truly needed. When translating, choose words from what the source means instead of rendering each source word.
4. **State things affirmatively.** Say what something is or does. Use a negation only when the sentence would mean something substantially different without it.
5. **Follow a specified format strictly.** When a format or style is given, match it exactly. Add headings or content beyond it only when explicitly instructed.
6. **Keep one voice.** Use one name per concept, one register, and one level of detail. Order sections as the reader needs them. Code comments describe the current code, and commit messages and PR descriptions describe the diff.
7. **Treat user examples as guidance.** Examples given to explain intent set audience, tone, and level of detail. They become content only when the artifact needs them.
