# Prose pattern catalog

Use this catalog with `humanize` when editing technical documentation and AI-generated technical drafts. Each pattern identifies a symptom, explains why it slows down or misleads technical readers, and gives a concrete fix.

Isolated instances of a flagged word or phrase are not automatic errors. Flag clusters, repetition across a document, and phrasing that adds no factual or structural value.

## How to use the catalog

1. Scan the draft for symptoms across **A to W**, **ENG-1 to ENG-12**, and **AGT-1 to AGT-10**.
2. Apply fixes in order: **cut** filler, **replace** vague or unverified claims with specifics, and **restructure** overloaded prose or lists.
3. If a required fact, number, flag, or example is missing from the source, add an author question (`[Author: ...]`). Never guess or invent specifics.
4. Pair with `google-dev-style-guide-grammar` and `google-dev-style-guide-formatting` (when available) so prose cleanup does not conflict with grammar, punctuation, or formatting rules.

## General prose patterns (A to W)

### A. Throat-clearing openers

**Symptom:** The first sentence announces the topic, states why the topic matters in general, or describes the document's structure before giving a useful fact.

**Why it hurts:** Readers spend attention getting past preamble before they reach the task, behavior, or requirement they came for.

**Fix:** Start with the task, behavior, prerequisite, or condition.

Common openers to cut or replace:
- "In today's fast-paced world..."
- "In the ever-evolving landscape of..."
- "In this guide, we will explore..."
- "Let's dive into..."
- "Whether you're a beginner or an expert..."
- "It's no secret that..."
- "X comes down to three things..." (a preview of the structure that the text then repeats)

### B. Meta-commentary

**Symptom:** The text comments on its own writing or tells the reader how to react ("It's important to note that," "It's worth mentioning that," "Keep in mind that," "Needless to say," "As mentioned earlier" when the earlier mention is nearby).

**Why it hurts:** It adds words without adding technical information.

**Fix:** Delete the meta-commentary and state the fact or rule directly. Keep a warning only when there is a real risk, failure mode, or exception, and state that risk or exception explicitly.

### C. Empty closers and summaries

**Symptom:** The final paragraph repeats what the section already said, or ends with a pleasantry or sign-off ("In summary," "In conclusion," "Overall," "In practice, you'll want to combine these," "Ultimately," "By following these steps, you can successfully...," "I hope this helps," "Don't hesitate to reach out," "Happy coding!").

**Why it hurts:** It pads the end of a section or procedure without helping the reader complete a task or understand a system.

**Fix:** Delete the closer. End on the last substantive fact, a verification step, or a link to related documentation.

### D. Stacked hedging

**Symptom:** Multiple qualifiers stacked in one clause ("may potentially," "can sometimes help to possibly," "generally tends to," "in some cases, it might be the case that").

**Why it hurts:** Stacked qualifiers obscure whether behavior is conditional, intermittent, or simply unverified.

**Fix:** Keep at most one hedge if the uncertainty is genuine, and state the condition that governs the behavior. If the behavior is deterministic or confirmed, state it directly.

### E. Inflated or generic vocabulary

**Symptom:** High-sounding or figurative words that carry little technical precision.

**Why it hurts:** Abstract verbs and vague praise make technical specifications sound like marketing and make them less precise.

**Fix:** Replace with plain language or the specific technical property.

| Instead of | Prefer |
| --- | --- |
| delve into, dive into | examine, review, describe |
| leverage, utilize | use |
| robust | state the property (error handling, scale limit, failover behavior) |
| seamless, seamlessly | state what the user or system does automatically or avoids doing |
| comprehensive | list what is covered |
| streamline | simplify, or state which steps or configurations are removed |
| facilitate | let, allow, help |
| cutting-edge, state-of-the-art | delete, or name the specific capability |
| powerful | state what capability or limit it provides |
| myriad, plethora, a multitude of | state the count or list the items |
| landscape, realm, tapestry, journey, ecosystem (figurative) | name the actual domain or system, or delete |
| crucial, vital, pivotal | state the consequence or impact, or use "important" |
| harness, unlock, empower | use, enable, let you |
| ensure (as filler) | verify, require, or delete |
| navigate (figurative) | work through, handle, configure |
| underscore, highlight (figurative) | show, point out, note |

Confirm that each replacement preserves the original meaning. A term such as "robust" is valid only when concrete properties or limits back it up.

### F. Intensifiers and filler adverbs

**Symptom:** Adverbs used for emphasis or padding ("very," "really," "truly," "incredibly," "extremely," "highly," "simply," "just," "easily," "effortlessly").

**Why it hurts:** They add words without adding evidence, and "just," "simply," and "easily" can make hard or conditional steps feel dismissive.

**Fix:** Delete the word. If it stands in for a measurable claim or constraint, replace it with the actual figure or condition.

### G. Repeated sentence templates

**Symptom:** Consecutive sentences or paragraphs repeat the exact same grammatical frame, length, or open-and-close formula, such as every paragraph starting with a topic sentence and ending with a restatement.

**Why it hurts:** Predictable rhythm makes scanning harder and hides which sentences carry the important facts.

**Fix:** Combine, reorder, or trim sentences so the structure follows the information, mixing shorter and longer sentences naturally. Don't inject fragments or stylistic quirks to vary the rhythm.

### H. Contrast formulas

**Symptom:** Formulaic contrasts ("Not only X, but also Y," "It's not just X. It's Y," "X isn't about A. It's about B").

**Why it hurts:** The formula implies a misconception that the reader may not hold, and it delays the fact.

**Fix:** State the fact directly. Keep a contrast only when correcting a likely misconception helps the reader avoid an error.

### I. Padded lists of three

**Symptom:** Three adjectives, nouns, or benefits where one or two are redundant or were added to reach three.

**Why it hurts:** Padding dilutes the items that carry information.

**Fix:** Keep only items that add distinct information. Lists of two or four items are fine when each item is distinct.

### J. Punctuation habits

**Symptom:** Em dashes, frequent parenthetical asides, colons used for dramatic reveals, or semicolons used for stylistic effect.

**Why it hurts:** Overloaded punctuation interrupts reading and makes the relationship between clauses harder to follow.

**Fix:** Prefer plain periods, commas, and colons that introduce lists or definitions. Avoid em dashes unless a style guide explicitly mandates them for a specific case. See pattern S for em dashes and pattern T for sentence length.

### K. Rhetorical questions

**Symptom:** A question that the writer poses and answers in the next sentence ("What happens if a node fails? The control plane...").

**Why it hurts:** It turns direct documentation into conversation and delays the answer.

**Fix:** State the answer as a statement or condition. Use a question only when it mirrors a specific user question in a tutorial or FAQ.

### L. Formatting habits

**Symptom:** Uniform bold lead-in bullets (`**Label:** text` on every item), headings over one- or two-sentence sections, "Key takeaways" boxes under every section, decorative symbols or emoji in reference docs, or single-column tables used where a list or prose fits better.

**Why it hurts:** Uniform lead-ins and decorative formatting make lists and sections look formulaic and slow scanning.

**Fix:** Avoid uniform bold lead-in bullets unless the list is a true definition list or reference key, or the style guide uses run-in headings. Plain bullet lists without bold lead-ins work well for parallel, scannable items; use prose for connected explanations, numbered lists for sequences, and headings only where navigation needs them.

### M. Promotional tone

**Symptom:** Marketing adjectives and hype ("game-changing," "best-in-class," "revolutionary," "world-class," "effortless").

**Why it hurts:** Promotional claims erode trust in technical documentation and usually lack evidence.

**Fix:** Delete the hype or replace it with verifiable facts, limits, or capabilities. Require concrete data for claims about performance, cost, or security (see `google-dev-style-guide-grammar`, Section 7, if available).

### N. Unattributed authority

**Symptom:** Vague appeals to authority or consensus ("Studies show," "Experts agree," "Best practices dictate," "It is widely accepted").

**Why it hurts:** Readers can't tell whether a recommendation comes from a standard, a policy, data, or opinion.

**Fix:** Cite the specific standard, policy, or source, or delete the claim. Add an author question if the source is unknown.

### O. Generic examples

**Symptom:** Placeholder examples that could belong to any product ("Company A," "foo/bar," "example app," "Item 1").

**Why it hurts:** Generic examples rarely show realistic inputs, constraints, or failure modes.

**Fix:** Use a realistic example grounded in the source, or insert an `[Author: ...]` placeholder. Follow `google-dev-style-guide-formatting`, Section 10 (if available), for reserved example names and domains.

### P. Vague reference

**Symptom:** Unanchored pronouns or nouns ("this," "it," "that," "these," "the system," "the process," "the solution") that refer across sentences or to an unclear antecedent.

**Why it hurts:** Readers have to backtrack to work out what changed, failed, or was passed.

**Fix:** Name the specific component, parameter, command, or action.

### Q. Nominalization

**Symptom:** An action verb turned into a noun phrase with a weak verb ("perform a configuration of," "make a determination," "provide support for").

**Why it hurts:** It makes sentences wordier and harder to scan.

**Fix:** Use the direct verb ("configure," "determine," "support").

### R. Mixed voice and person

**Symptom:** Shifts without reason between "we," "you," "the user," or passive voice, or drift between present, past, and future tense in one section.

**Why it hurts:** Shifts in address or tense make it unclear who acts and when the behavior applies.

**Fix:** Pick one person and tense for the section or document set, following `google-dev-style-guide-grammar` (if available).

### S. Em dash overuse and avoidance

**Symptom:** Em dashes used for asides, reveals, list lead-ins, or pauses. Several em dashes in one paragraph. Spaced dashes, double hyphens (`--`), or en dashes used in place of em dashes. Dashes in headings, table cells, or procedure steps.

**Why it hurts:** A dash doesn't say whether it introduces an aside, a consequence, a contrast, or an explanation, so the reader has to infer the relationship. Em dashes also frequently appear in unedited AI output.

**Fix:** Avoid em dashes and do not add them when editing. Choose punctuation that states the relationship between the clauses.

| Role of the dash | Replace with |
| --- | --- |
| Aside or definition | Commas, parentheses, or a separate sentence |
| Reveal or elaboration | A colon, or a period and a new sentence |
| List introduction | A colon |
| Consequence or contrast | A comma and a conjunction (`so`, `but`), or separate sentences |
| Interrupting condition | The condition first, followed by a comma |
| Range of values | A hyphen, or `to`, as the style guide specifies |
| Pause for effect | Delete the dash |

Guidelines:
- Don't add em dashes when editing.
- Replace existing em dashes using the table. Keep one only when it is the author's deliberate choice, the style guide allows it, and no other punctuation fits as well.
- Check each replacement for comma splices and for a change in meaning. Don't swap every dash for a comma automatically.
- If a paragraph needs several asides, the sentence is probably overloaded. See pattern T.
- Never alter dashes inside protected literals (code, commands, paths, identifiers, or quoted output).

### T. Overlong or overloaded sentences

**Symptom:** Sentences that pack in multiple ideas, nest clauses, string together long lists, chain `of` or prepositional phrases, or put the subject far from the verb. Procedure steps that contain several actions.

**Why it hurts:** Readers who scan, use assistive technology, or read in a second language lose track of the subject and the action. Multi-action steps make individual steps easy to miss.

**Heuristics (defaults that the user can change):**
- Count words excluding protected literals such as code, commands, paths, and quoted output.
- Review any sentence over 25 words in concept or reference text.
- Review any procedure step over 20 words or with more than one action.
- Split any sentence over 35 words unless it is a single list or a single command.
- Look at the average per paragraph. A paragraph of uniformly long sentences needs more attention than one long outlier.

**Fix:** Mix shorter and longer sentences naturally so pacing stays varied without artificial fragments. Cut padding first, since many long sentences become acceptable without it. Then split at a natural boundary such as a conjunction, a relative clause, or a change of actor. Put conditions and goals first. Convert a long series into a list, and convert a multi-action step into numbered steps. Replace noun chains and `of` chains with a verb. Keep the subject, verb, and object close together.

**Cautions:**
- Don't split smooth prose into a run of short, similar fragments. Rejoin sentences that express one connected thought.
- A long sentence is acceptable when it expresses one idea clearly, such as a single cohesive list or condition.
- Don't split inside code, commands, or quoted text.
- A command or path can make a sentence long without making it hard to read. Don't count it.

### U. Announced insights and reflection phrases

**Symptom:** Phrases that announce an insight instead of stating it ("What struck me," "The moment that stuck with me," "Here's the thing," "Let that sink in," "The real takeaway," "It made me realize," "A reminder that," "The truth is").

**Why it hurts:** The phrase promises information and delays it. In technical writing it also suggests that the author's reaction matters more than the observation behind it.

**Fix:** State the observation itself: what happened, what was measured, or what was seen. If the source doesn't contain the observation, add an author question or delete the sentence.

### V. Connective overuse

**Symptom:** Sentence-opening connectives used by habit, often in chains ("Moreover," "Furthermore," "Additionally," "In addition," "However," "That said," "Notably," "Importantly").

**Why it hurts:** The connective claims a logical relationship that the content may not have, and a chain of them hides weak logic.

**Fix:** Delete the connective when the relationship is obvious. Use a plain word ("and," "but," "so," "because") when the relationship matters. Combine short sentences that share a subject. Keep a connective that carries real logic, such as a contrast the reader needs.

### W. Slogan and aphorism closers

**Symptom:** A short, quotable line that sounds conclusive but doesn't make a checkable claim ("Automation scales the process. People set the standard," "Less X, more Y," "The future of X is Y," "X isn't a feature. It's a mindset").

**Why it hurts:** The reader can't verify, apply, or disagree with it, and it replaces the specific claim the section should have ended on.

**Fix:** Replace the slogan with the specific claim and its evidence, or end on the last substantive fact. If the source doesn't contain the claim, add an author question or delete the line.

## Engineer-written documentation habits (ENG-1 to ENG-12)

Use these patterns for drafts that engineers wrote, such as READMEs, design notes, runbooks, reference stubs, and code comments. If a fix requires missing facts, add an `[Author: ...]` question and don't guess.

### ENG-1. Insider references and undefined jargon

**Symptom:** Internal codenames, team names, ticket IDs (`PLAT-482`), chat channels, people's names, internal host or cluster shorthand ("the usual cluster"), or undefined acronyms.

**Why it hurts:** External and new readers lack the team's shared context, and internal identifiers can leak into public docs.

**Fix:** Use public product and resource names, define acronyms on first use, and remove or relocate internal references. Ask the author what is public when it's unclear.

### ENG-2. Assumed-knowledge words

**Symptom:** Words engineers use to signal that a step needs no explanation: "obviously," "clearly," "trivially," "of course," "as you know," "it's easy," "straightforward," "self-explanatory." See pattern F for "simply," "just," and "easily."

**Why it hurts:** They hide real prerequisites and edge cases, and they make a reader who is stuck feel at fault.

**Fix:** Delete the word and state any real prerequisite, permission, or pitfall (see `google-dev-style-guide-grammar`, Section 6, if available).

### ENG-3. Implementation-first descriptions

**Symptom:** Internal classes, threads, queues, or "under the hood" mechanics come before the reader's goal or the observable behavior. A pointer to "see the code" replaces documentation of the behavior.

**Why it hurts:** Readers need to know what the feature does and how to use it before they need its internals.

**Fix:** Lead with the reader's goal and the observable behavior. Move implementation details to an architecture or concept topic only when readers need them, or point to specific files and say what to look for.

### ENG-4. Telegraphic and commit-message style

**Symptom:** Dropped articles, fragments, arrows, shorthand (`w/`, `b4`, `cfg`, `env`), stacked noun phrases, or commit-log imperatives ("Fix parsing bug").

**Why it hurts:** Shorthand reads like an internal note and forces the reader to decode it.

**Fix:** Write complete sentences with a clear subject, expand abbreviations, and describe the change from the reader's point of view (see `google-dev-style-guide-grammar`, Sections 2 and 3, if available). If an abbreviation's meaning is uncertain, ask the author.

### ENG-5. Tautological reference descriptions

**Symptom:** Descriptions that restate the symbol or field name ("`timeout`: The timeout," "Gets or sets the retry count," "`enabled`: Whether it is enabled").

**Why it hurts:** The reader learns nothing beyond the identifier.

**Fix:** State what the setting or method does, along with units, valid values, defaults, and what happens when it is omitted. If the source lacks these, ask the author. For method descriptions, see `google-dev-style-guide-grammar`, Section 1 (if available).

### ENG-6. Time-relative and roadmap language

**Symptom:** "Currently," "now," "new," "recently," "as of this writing," "soon," "in a future release," "will be supported," "legacy," "previously," "no longer," or version history in body text.

**Why it hurts:** Relative time words go stale, and unannounced roadmap statements create commitments.

**Fix:** Use present tense, state the version scope ("This page describes version 3.1"), move history to release notes, and remove unannounced roadmap statements, listing each one in the edit summary (see `google-dev-style-guide-grammar`, Section 7, if available).

### ENG-7. Work-in-progress markers

**Symptom:** `TODO`, `FIXME`, `XXX`, `TBD`, `WIP`, "coming soon," "details to follow," empty sections, or commented-out blocks.

**Why it hurts:** They leave incomplete or broken guidance in published text.

**Fix:** Fill in confirmed details from the source, convert unknowns into author questions, or remove empty sections and note the removal in the edit summary. The only marker allowed in the cleaned text is an `[Author: ...]` placeholder. It shows where a fact is missing, it is repeated in the open-questions list, and it must be resolved before publishing.

### ENG-8. Chatty, insider, or flippant tone

**Symptom:** "Gotcha," "magic," "hacky," "kinda," "a bit," "stuff," "things," "ninja," "gotta," jokes, snark toward other tools, profanity, ALL CAPS emphasis, or exclamation marks.

**Why it hurts:** A casual or snarky tone can undermine clarity, credibility, and neutrality.

**Fix:** Use neutral, direct prose, and replace "stuff" and "things" with concrete nouns. Keep a deliberate voice when it suits the document set (see the calibration notes).

### ENG-9. Skipped steps and missing context in procedures

**Symptom:** Missing prerequisites, missing OS, version, or directory context, omitted steps, missing expected output, or "should work" and "works on my machine."

**Why it hurts:** Readers hit avoidable errors when steps assume setup or outcomes that nobody stated.

**Fix:** Add prerequisites, working context, explicit steps, and expected results where the source supports them. Ask the author for missing steps and don't invent them. Don't silently delete a workaround or warning: document it precisely, or list it as removed content (see `google-dev-style-guide-formatting`, Section 3, if available).

### ENG-10. Unexplained raw dumps

**Symptom:** Full stack traces, raw logs, large config files, or unannotated screenshots with no explanation.

**Why it hurts:** Raw dumps overwhelm readers instead of showing what matters and what to do.

**Fix:** Trim to the relevant lines or error message, quote them exactly, and explain what to look for and how to resolve it. Add alt text for images you keep, and replace screenshot-only steps with text.

### ENG-11. Environment-specific and sensitive details

**Symptom:** Local user paths (`/Users/...`), internal hostnames and URLs, real email addresses or IP addresses, tokens, credentials, API keys, or account and project IDs.

**Why it hurts:** Exposing internal infrastructure or secrets is a security and privacy risk, and local paths don't work for other readers.

**Fix:** Substitute safe placeholders and reserved example values (see `google-dev-style-guide-formatting`, Sections 7 and 10, if available). If a real credential appears, flag it to the author for rotation, and don't repeat the value.

### ENG-12. Positional and conversation-relative references

**Symptom:** "Above," "below," "as discussed," "in the previous section," "this PR," "in this thread," or "earlier in the chat."

**Why it hurts:** Positional words break when the layout changes, and references to chats or pull requests mean nothing to a standalone reader.

**Fix:** Link to the named section or restate the point, and remove references to chats, threads, and pull requests (see `google-dev-style-guide-formatting`, Section 3, if available).

## Agent-generated documentation artifacts (AGT-1 to AGT-10)

AI assistants and coding agents often produce fluent text with chat framing or with plausible but unverified technical details. Treat any command, flag, option, endpoint, URL, path, version, or number that the source doesn't confirm as unverified.

### AGT-1. Assistant chat artifacts

**Symptom:** Conversational framing ("Certainly!", "Sure," "Great question!", "Here's the updated README," "I hope this helps," "Let me know if...", "Tell me which language you use and I'll show an example," "As an AI") or an outer code fence around the entire document.

**Why it hurts:** Chat wrappers belong to the conversation, not to the documentation.

**Fix:** Delete chat openers, closers, offers, and outer wrapper fences so the document stands on its own.

### AGT-2. Status reports and process narration

**Symptom:** "Successfully implemented," "All tests pass," "First, I analyzed the codebase," "Now you can," or a narration of the work session inside the docs.

**Why it hurts:** Readers need product behavior and instructions, not a log of what an assistant did.

**Fix:** Rewrite in terms of product behavior and user tasks. Move work history to pull request descriptions or release notes.

### AGT-3. Emoji and decoration

**Symptom:** Emoji in headings or bullets, check-mark and cross feature lists, badge walls, ASCII banners, or decorative dividers.

**Why it hurts:** Visual noise makes reference and task documentation harder to scan.

**Fix:** Remove decorative elements, and replace check-mark and cross lists with direct, factual statements, unless a style guide specifies status icons with text labels.

### AGT-4. Boilerplate section skeletons

**Symptom:** Template headings with thin or generic content ("Overview," "Key Features," "Getting Started," "Best Practices," "Conclusion," "Contributing," "License"), and Title Case headings. A short "Contributing" or "License" section that links to a real file is not boilerplate.

**Why it hurts:** Boilerplate sections add empty structure and duplicate information.

**Fix:** Keep only sections that serve the document type and contain real product content. Use sentence case for headings (see `google-dev-style-guide-grammar`, Section 5, if available).

### AGT-5. Unverified or invented specifics

**Symptom:** Flags, options, environment variables, endpoints, paths, versions, error codes, or numbers that the source doesn't contain, plus inflated readiness or performance claims ("production-ready," "enterprise-grade," "battle-tested," "100% test coverage," "improves throughput by 40%").

**Why it hurts:** Invented flags and unsupported claims mislead readers and cause failed commands and poor decisions.

**Fix:** Keep only specifics that the source supports. Standard facts defined in public standards, such as HTTP status codes, can stay (see "What counts as the source" in `SKILL.md`). Remove unverified claims, or flag them with an `[Author: ...]` question that asks for verification or evidence (see `google-dev-style-guide-grammar`, Section 7, if available).

### AGT-6. Comments and docstrings that restate code

**Symptom:** Inline comments that repeat the line below them, or docstrings that restate the function or method name.

**Why it hurts:** Redundant comments add clutter without explaining why the code exists or how it behaves.

**Fix:** When the user's task includes code comments, delete redundant comments or document the non-obvious constraint, return value, side effect, or error behavior. Don't change the code itself. When the task covers only prose, leave code blocks untouched.

### AGT-7. Exhaustive dumps and generic filler

**Symptom:** Full directory trees, option lists with no defaults or descriptions, one-word table cells, generic best practices, or generic troubleshooting ("check your internet connection," "restart your computer").

**Why it hurts:** Exhaustive or generic filler buries the troubleshooting and configuration guidance that readers can act on.

**Fix:** Keep only the relevant paths, options, and product-specific symptom, cause, and fix entries. Cut generic troubleshooting.

### AGT-8. Duplicated or inconsistent content

**Symptom:** Installation or usage steps repeated in several sections with conflicting commands, flags, or terms.

**Why it hurts:** Contradictory instructions confuse readers and multiply maintenance work.

**Fix:** Consolidate into one authoritative section, link to it elsewhere, and standardize terms and commands.

### AGT-9. Hedged or overconfident behavior statements

**Symptom:** "Should," "may," "typically," or "generally" used for deterministic behavior, or unconfirmed behavior stated as absolute fact.

**Why it hurts:** Hedges weaken a deterministic specification, and overconfidence overstates behavior that nobody verified.

**Fix:** Use direct present tense for confirmed deterministic behavior, keep hedges only for genuine conditions or uncertainty, and flag unconfirmed claims (see `google-dev-style-guide-grammar`, Section 7, if available).

### AGT-10. Sample-code disclaimers and leftover placeholders

**Symptom:** "This is a simplified example," "In a real application, you would add error handling," "// Your code here," or unexplained placeholders such as `yourusername`.

**Why it hurts:** Vague disclaimers leave readers unsure what is missing, and unexplained placeholders break copy-and-paste runs.

**Fix:** Complete the sample from the source, or state specifically what it omits ("This snippet omits error handling and retries"). Remove "// Your code here," and define descriptive placeholders on first use (see `google-dev-style-guide-formatting`, Section 7, if available).

## Calibration notes

- **Light touch on clean drafts:** Fix only real issues, and don't change prose that already reads clearly. For clean input, the right output can be "no change."
- **Preserve intentional voice:** Keep deliberate phrasing, domain idioms, or light humor when they suit the document set.
- **No artificial flaws:** Never introduce typos, slang, or a casual tone to make text seem human.
- **Re-scan after edits:** Check that rewrites don't introduce new stock phrases or awkward sentence joins.
- **Protect literals:** Leave code, commands, paths, identifiers, versions, and quoted text intact.
- **Verify over polish:** A fluent sentence can still be wrong. Flag unconfirmed specifics for the author.
