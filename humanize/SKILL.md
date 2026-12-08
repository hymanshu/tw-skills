---
name: humanize
description: Edit technical documentation to remove generic, padded, or formulaic prose and replace it with clear, specific, accurate text. Use when asked to humanize a draft, make it sound less like AI, remove AI-sounding phrases, tighten a draft, or clean up engineer notes or agent-generated docs. Covers filler openers, hedging, stock vocabulary, repetitive structure, empty closers, announced insights, connective overuse, slogan closers, hype, engineer shorthand, em dash overuse, overlong sentences, uniform bold lead-ins, and AI agent artifacts, while preserving technical accuracy and protected content. Designed to work alongside google-dev-style-guide-grammar and google-dev-style-guide-formatting.
---

# humanize

Edit technical documentation so it reads as if a knowledgeable technical writer wrote it for a reader who has limited time. The goal is clarity, specificity, accuracy, and natural flow. The goal is not to disguise authorship or to add artificial quirks.

Pair this skill with `google-dev-style-guide-grammar` and `google-dev-style-guide-formatting` so `humanize` focuses on prose cleanup, specificity, and natural rhythm while the style-guide skills govern grammar, punctuation, and formatting rules.

## When to use this skill

- Tighten or clean up technical docs, tutorials, how-tos, reference entries, release notes, runbooks, and READMEs.
- Remove boilerplate, filler, and unverified claims from AI-generated technical drafts.
- Convert rough engineering notes, commit-style lines, or comments into reader-facing prose.
- Preserve an author's or document set's established voice, tense, and person.

Do not use this skill to:

- Invent facts, numbers, flags, endpoints, examples, or sources that the provided context doesn't support.
- Hide AI authorship where a policy, employer, publisher, or platform requires disclosure. Remind the user to follow those rules.
- Introduce deliberate typos, slang, or a casual tone that doesn't fit the document or voice.
- Override or duplicate grammar, punctuation, or formatting rules handled by `google-dev-style-guide-grammar` and `google-dev-style-guide-formatting` when those skills are active.

## Core principles

1. **Specifics beat generalities.** Replace vague claims with concrete facts, measurements, or steps. If the source doesn't contain the specific, add an author question. Never guess.
2. **Cut before rewriting.** Delete sentences, phrases, or sections that add nothing for the reader before you edit what remains.
3. **Preserve meaning and technical accuracy.** Do not alter product facts, limits, behavior claims, step order, conditions, or risk behavior. An "After" text must not add a product fact that the "Before" text and the source do not contain, though standard domain framing is allowed when answering an open-ended task unless strict source-only mode is requested.
4. **Protect technical literals.** Don't edit code blocks, inline code, commands, file paths, API and symbol names, error messages, version numbers, UI strings, or quoted output. Edit comments and docstrings inside code only when the user's task includes them.
5. **Respect voice and style guides.** Match the draft's person, tense, and formality unless you are correcting an inconsistent shift. Apply `google-dev-style-guide-grammar` and `google-dev-style-guide-formatting` alongside this skill.
6. **Mix sentence length naturally.** Let sentence length follow the content while mixing shorter and longer sentences so pacing stays natural. Avoid both uniform medium-length sentences and artificial fragments or padding added just to create variety. See pattern T.
7. **Avoid em dashes.** Do not add em dashes, and replace existing em dashes with punctuation that states the relationship between clauses unless `google-dev-style-guide-formatting` or the document's style guide explicitly permits a deliberate single use. See pattern S.
8. **Avoid uniform bold lead-in lists.** Do not format every bullet as a bold label, a colon, and an explanation. Plain bullet lists without bold lead-ins are fine for scannable items; use prose or numbered lists when better suited, unless the content is a true definition list or the style guide uses run-in headings. See pattern L.
9. **Verify or flag.** You can't check facts against the author's product, so sort what the draft states as described in "What counts as the source," keep what the source supports, and flag the rest for the author.

## What counts as the source

The source is the draft plus any material that the user supplies with it. You can't check facts against the author's product or codebase, so sort what the draft states into three groups:

- **Standard facts** defined in public standards or language documentation, such as HTTP status codes, RFC-defined headers, and language keywords. Keep them. If you know that one is wrong, don't correct it silently and don't keep it silently. Flag it as an open question.
- **Product-, project-, or provider-specific specifics**, such as flags, options, endpoints, paths, versions, numbers, and header names that vary by provider. Keep them only when the draft or the user's source states them. Flag any that look invented, unusually precise, or unsupported.
- **Illustrative values**, such as example delays or sample names. Keep them, and label them as examples, for instance with "for example."

When no source material accompanies the draft, treat the draft as the source for what it states. For general conceptual explanations with no product or codebase specified, avoid adding `[Author: ...]` placeholders for generic design choices unless the draft makes a specific claim that cannot be verified.

## Audit workflow

1. **Read `references/patterns.md` before editing.** Use it as the working checklist. This file summarizes the rules but doesn't list every symptom and fix.
2. **Identify context:** Determine the document type (concept, task, tutorial, reference, release note, README, troubleshooting), the audience, and any style guide or voice notes.
3. **Protect literals:** Mark code, commands, paths, identifiers, versions, and quoted text so they stay intact.
4. **Scan for patterns:** Check the draft against these groups in `references/patterns.md`:
   - General prose patterns **A to W**: openers, closers, hedging, vocabulary, intensifiers, rhythm, contrast, lists, punctuation, rhetorical questions, formatting, tone, authority, examples, references, nominalization, voice, em dashes, sentence length, announced insights, connective overuse, and slogan closers.
   - Engineer habits **ENG-1 to ENG-12**.
   - Agent artifacts **AGT-1 to AGT-10**.
5. **Edit in order:** Cut filler first. Then replace vague or unverified items with specifics or author questions. Then fix punctuation, sentence length, and list formatting.
6. **Verify alignment:** Compare the result with the original. Confirm that no technical fact, step, condition, or protected literal changed and that no new unsupported product fact appeared. Check `references/example.md` for edge cases and for cases where the right answer is "no change." List any substantive content that you removed, so that you can report it.
7. **Re-read:** Read the result sentence by sentence. Confirm natural cadence from short to longer sentences, check that consecutive sentences do not repeat the same length or structure unnecessarily, and confirm that you have not introduced new stock phrases or em dashes.
8. **Format output:** Return the cleaned text first, then a short edit summary, then the open questions for the author.

## Placeholders for missing facts

Use `[Author: ...]` to mark where a fact, number, example, or source is missing. These are the only markers permitted in the cleaned text.

- Use at most one placeholder per paragraph. If several facts are missing there, name them briefly in one placeholder, and give the details in the open-questions list.
- Keep each placeholder under about 30 words.
- Repeat every placeholder in the numbered open-questions list.
- Tell the user that placeholders must be resolved before publishing.
- Don't use `TODO`, `TBD`, or other markers.
- If a passage of about 10 lines would need more than three placeholders, the draft lacks too much to become publishable text. Make only the edits that need no new facts, say so, and ask the three most important questions.

## Defaults and calibration

- **Edit intensity:** Use `standard` unless the user asks for another level. Mention a non-default level in the edit summary.
  - `light`: Fix only clear problems, such as chat artifacts, filler, unsupported claims, and protected-content errors. Keep the author's sentences and structure.
  - `standard`: Also fix stock vocabulary, rhythm, sentence length, punctuation habits, and list formatting.
  - `heavy`: Also restructure paragraphs, lists, and sections, and merge duplicated content.
- **Sentence length:** Review sentences over 25 words (20 in procedure steps), and split sentences over 35 words when they are overloaded. Exclude protected literals, and leave single cohesive lists or conditions alone. Mix short and longer sentences naturally without artificial fragments. See pattern T.
- **Em dashes:** Avoid em dashes and do not add them. See principle 7 and pattern S.
- **Bullet formatting:** Avoid uniform bold lead-in bullets; plain bullets without bold lead-ins are fine for scannable items. See principle 8 and pattern L.
- **Calibration:** Don't over-edit clean drafts, flatten a deliberate voice, or flag isolated words when there is no pattern or cluster. For clean input, the right output can be "no change."

## Special cases

- **Clean input:** If no pattern applies, return the text unchanged with a one-line note such as "No edits needed." Omit the edit summary and the open questions.
- **Low-content input:** If most of the text is slogans, filler, or claims with no supporting facts (for example, a short promotional post), return a minimal faithful rewrite that removes the patterns and adds no claims. Then ask up to three questions that would let the author add specifics. Don't fill the text with placeholders.
- **Chat answers:** When editing an assistant's reply into reference or documentation text, remove greetings, offers, and follow-up questions, and use imperatives or the reader's "you." Keep code examples intact and preserve helpful structural transitions that orient the reader. The user is the author, so address the open questions to them.
- **Removed content:** If you delete substantive content, such as a roadmap statement, workaround, warning, name, or ticket reference, report it so that the author can restore it. Don't delete it silently.

## Output format

1. **Cleaned text**, delivered directly, without chat wrappers or an outer code fence around the document.
2. **Edit summary** with 3 to 6 bullets that name the main patterns addressed, by ID or category. Add a "Removed content" line that lists any substantive content you deleted. Don't list filler.
3. **Open questions**, as a numbered list of every placeholder and every unverified or doubtful specific. Omit the list if there are none.

For a clean draft, see "Clean input" under Special cases instead.

## References

- `references/patterns.md`: Full catalog of patterns **A to W**, **ENG-1 to ENG-12**, and **AGT-1 to AGT-10**, with symptoms, reasons, and fixes.
- `references/example.md`: Before-and-after examples across the pattern groups, including cases that should be left alone and author-question placeholders.
