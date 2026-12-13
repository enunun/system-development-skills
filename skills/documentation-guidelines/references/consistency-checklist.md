# Consistency checklist

Repeated edits and partial rewrites leave seams. Read the whole artifact once, top to bottom, with these questions in mind. Fix only what is inconsistent, and leave parts that already agree with each other as they are.

## Terminology

- Is each concept called by one name throughout? ("workspace" in one place and "project folder" in another, or 「ユーザー」 and 「利用者」 for the same role, are two names for one concept.)
- Are abbreviations spelled out on first use and used the same way afterwards?
- Do code identifiers, filenames, and commands in the prose match the ones actually used in the code or config?

## Voice and tone

- Is there one register (formal or casual) and one grammatical person throughout? (English: stay with either "you" or "we"; Japanese: use either です・ます or だ・である, except in quotations and code comments that follow their own convention.)
- Does the level of detail stay steady? A single step explained in three paragraphs next to steps of one line usually marks a patched-in section.

## Structure

- Do headings describe the content for the reader, and follow a parallel pattern at the same level?
- Are sections in the order a reader needs them? A late addition often sits at the end instead of where it belongs.
- Are there duplicated points, or two sections that answer the same question?
- Are numbered steps, cross-references, and links still correct after insertions and deletions?
- Does the introduction still describe what the artifact now contains?

## Code and config

- Do comments describe the current code rather than an earlier version?
- Are there leftovers: commented-out blocks, unused imports or variables, TODOs that are already resolved, debug output?
- Are naming, formatting, and error-handling style consistent within the file and with neighboring files?

## Commit messages and PR descriptions

- Does the subject describe what the change does?
- Does the body explain what and why for a reviewer who has no access to the conversation?
- Is everything mentioned actually in the diff?

## Final read

Read the artifact once more as a first-time reader. Anything that makes you wonder "why is this here?" or "what was this replacing?" is still a seam.
