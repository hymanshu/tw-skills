---
name: google-dev-style-guide-grammar
description: Rewrite, review, and edit technical documentation for grammar, voice, person, tense, word choice, capitalization, inclusivity, and claims per the Google developer documentation style guide. Use for language and tone. For lists, tables, code, UI elements, links, and other markup, use google-dev-style-guide-formatting.
---

# Google developer documentation style guide grammar

Rewrite and edit technical content for clarity, consistency, global readiness, accuracy, inclusivity, and prescriptive guidance per the Google developer documentation style guide. Works alongside `google-dev-style-guide-formatting`, which owns structure and markup rules.

## When to use this skill

- Rewrite or review draft technical documentation, prose, procedures, or reference text.
- Check or fix technical writing for grammar, voice, person, tense, word choice, capitalization, inclusivity, or claims.
- Convert raw notes or engineering specs into developer documentation.

## Audit workflow

Run these steps on every input before producing the final output:

- Classify the text type as conceptual overview, procedure, reference, or troubleshooting.
- Check every rule group in Sections 1 through 7 against the input.
- Apply fixes while keeping technical accuracy intact.
- Check `references/example.md` before finishing.
- Present the rewritten Markdown first, followed by a brief edit summary.

## 1. Voice, person, tense, and reference verbs

- Name the actor in the subject position using active voice.
- Write "The system saves the file," not "The file is saved by the system."
- Rewrite passive constructions that name the actor with `by` into active sentences.
- Use passive voice only when the object matters most ("The file is saved").
- Use passive voice when de-emphasizing a sensitive actor ("Over 50 conflicts were found in the file").
- Use passive voice when the actor is irrelevant and context stays clear ("The database was purged in January").
- Address the reader as "you" or "your."
- Do not use "we," "our," "us," "the user," or "one" for the reader.
- Use "user" only for the end user of software the reader builds.
- Use third person for what software or end users do.
- Use `we`, `our`, or `us` only for a named authoring organization with a clear antecedent.
- Use clear imperative verbs for instructions after establishing the audience.
- Do not use `let's` for instructions.
- Use present tense ("returns an error") for general, time-independent behavior.
- Use `will` only for genuinely future or asynchronous events, never for post-release behavior.
- Replace hypothetical `would` with present tense or clear conditionals.
- Start API or method reference descriptions with a third-person singular present verb ("Creates a new task...").
- Do not start method reference descriptions with an imperative verb ("Create a new task...").

## 2. Sentence structure, prepositions, and articles

- State conditions, circumstances, or goals before the instruction ("To save the file, click **Save**").
- Keep subject, verb, and object direct and close together.
- Place prepositions where readability is best, including at the end of a sentence when natural.
- Include prepositions that aid clarity, omit unnecessary ones, and avoid preposition clutter.
- Include articles (`a`, `an`, `the`) for clarity and translation, including in headings ("Create a VM instance").
- Do not omit articles for telegraphic brevity.
- Choose `a` or `an` based on the spoken initial sound of the next word or abbreviation.

## 3. Modifiers, pronouns, possessives, contractions, and plurals

- Do not stack more than two nouns before a noun.
- Place modifiers such as `only` right before what they modify.
- Do not use directional words such as `above` or `below` in procedures.
- Include qualifying nouns such as "the `config.yaml` file."
- Reduce ambiguous gerunds or participles ("verbing") when direct phrasing is clearer.
- Give every pronoun a clear antecedent.
- Repeat nouns or follow `this` or `these` with a noun when needed.
- Use singular `they` instead of gendered pronouns, `he/she`, or `(s)he`.
- Keep optional relative pronouns (`that`, `which`) when they prevent ambiguity.
- Restrict `I`, `we`, `us`, `our`, and `ours` to FAQs, explicit author notes, or named organizations.
- Use `that` with no comma for restrictive clauses.
- Use `which` with a comma for nonrestrictive clauses.
- Use `who` for people and `whose` for possession.
- Form possessives with `'s` for singular nouns, including those ending in `s`.
- Form possessives with `'s` for plural nouns not ending in `s`.
- Use only `'` for plural nouns ending in `s`.
- Rewrite awkward possessives.
- Do not use possessives on product, feature, or trademark names to describe function or performance; use modifiers or `of` instead.
- Add `'s` to company names only when not used as a trademark.
- Do not attach possessives directly to code items; phrase around the following noun instead.
- Use common two-word contractions (`you're`, `don't`, `there's`) for an approachable tone.
- Favor negative contractions (`isn't`, `don't`, `can't`) because readers rarely skip the negative sense.
- Do not use invented contractions (`guides're`), ambiguous `is` contractions (`browser's`), or three-word contractions (`mightn't've`).
- Follow standard US English plural rules and match verb number to the subject.
- Use a plural after "one or more" and a singular after "more than one."
- Pluralize abbreviations like regular words (`APIs`, `OSes`) without `'s`.
- Match singular or plural between spelled-out terms and abbreviations.
- Keep unit abbreviations singular with numbers (`64 GB`), and pluralize spelled-out units for numbers other than `1`.
- Do not pluralize product trademarks, manually pluralize singular class names (`Intent` objects), or use `(s)` for optional plurals.

## 4. Abbreviations and word choice

- Use familiar abbreviations to save reading time.
- Spell out unfamiliar abbreviations on first use with the abbreviation in parentheses.
- Capitalize the spelled-out term only when proper or conventional ("data manipulation language (DML)").
- Use the abbreviation alone after first use.
- Omit the abbreviation if used once unless it is equally common.
- Spell out first mentions from headings in the first paragraph below.
- Treat word-like short forms (`app`, `demo`, `sync`) as regular words with no period.
- Do not abbreviate topics unrelated to the main subject.
- Omit periods in acronyms, initialisms, and country, state, or DC abbreviations.
- Keep periods on shortened words except dates and times.
- Never use abbreviations as verbs ("Use SSH to log in," not "ssh into").
- Do not use `i.e.`, `e.g.`, or `etc.` in most lists; use "that is," "for example," or "such as" instead.
- Avoid internet slang (`tl;dr`, `ymmv`, `RTFM`).
- Spell out common words and multipliers instead of `approx.` or `10x` for throughput.
- Do not spell out universally known abbreviations (`API`, `HTML`, `PDF`, `RAM`, `URL`, standard units) when expansion adds no clarity.
- Prefer plain verbs ("use," not "make use of" or "utilize").
- Cut filler ("please note," "at this time"), `please` in instructions, hype ("simply," "easily," "just"), idioms, metaphors, and exclamation points.
- Use contractions naturally outside formal legal or policy text.
- Do not give software or hardware human traits, feelings, or intent ("A `Delimiter` object specifies..." instead of "tells the splitter").
- Do not say hardware or software "sees" when it detects or senses ("The computer detects..." instead of "sees").
- Describe an unresponsive connection or process as one that "doesn't respond" or "stops responding," not one that "hangs."
- Use standard US English spelling and serial commas.
- Include helper words (`then`, `that`, `of`, relative pronouns) when they prevent ambiguity.
- When spelling out a term and introducing its abbreviation in parentheses on first mention, italicize both the spelled-out term and the abbreviation (for example, *Border Gateway Protocol (BGP)*).

## 5. Capitalization and punctuation

- Use sentence case for titles, headings, references to guide-compliant titles or headings, figure captions, diagram text, glossary definitions, list items, and table text.
- Keep glossary terms lowercase unless proper nouns, and keep original casing when quoting external non-compliant titles.
- Avoid unnecessary caps, all-uppercase, or camel case outside official names, standard all-caps abbreviations, and code identifiers.
- Do not distinguish meaning by capitalization alone.
- Start text after a colon with lowercase unless it is a proper noun, heading, quotation, or notice label (`Note`, `Caution`).
- Capitalize only the first part of a hyphenated word at a sentence or heading start unless a later part is a proper noun or adjective.
- Describe casing rules with concrete examples instead of unlocalized style names.
- Use sentence case for headings with no period or colon at the end.
- Use `click` for mouse, `tap` for touch, `select` for menus or checkboxes, and `enter` for text input.
- Follow US English punctuation and quotation rules.
- Write "and" instead of `&` unless matching an exact UI label or menu name that uses `&`.
- For code font, bold UI labels, italics, links, lists, tables, and other markup, follow `google-dev-style-guide-formatting`.

## 6. Inclusive documentation

- Replace gendered terms (`man-hours`, `mankind`) with neutral ones (`person-hours`, `humanity`).
- Avoid idioms and metaphors (`pets versus cattle`) when literal technical terms are clearer.
- Avoid ableist terms (`sanity-check`, `crazy`, `cripple`, `dummy variable`) and graphic or violent metaphors (`STONITH`, `hit` for clicking).
- Replace subjective effort or quality words (`simple`, `simply`, `easy`, `easily`, `quick`, `quickly`, `careful`, `carefully`, `thorough`, `thoroughly`, `proper`, `properly`) with objective facts.
- Use diverse names, genders, ages, and locations without US-centric cultural assumptions.
- Avoid ageist labels (`the elderly`, `seniors`), divisive labels (`native speakers`), and socially charged terms (`blacklist`, `first-class citizen`).
- Gloss legacy terms in parentheses on first use only when needed (`allowlist (sometimes called a whitelist)`).
- Keep legacy code names or keywords in code font without spreading them as prose terms.
- Avoid disability bias (`normal` or `healthy` as contrast, `suffering from`, `wheelchair-bound`) and respect community identity preferences.
- Keep terminology consistent and put new information in text rather than untranslated images.
- Do not use figurative or metaphorical terms such as "hangs" or "crashes" to describe system or network states when literal behavior is clearer.

## 7. Prescriptive guidance, claims, and future features

- Recommend a clear path for complex tasks around primary use cases.
- Use `must` or imperatives for required actions instead of ambiguous `should`.
- Use `We recommend` or `Google recommends` for suggestions, reserving `should` only for widely recognized best practices when appropriate.
- Use `can` for optional actions or abilities and `might` for possible outcomes.
- State expected outcomes directly, clarify actual vs. required states instead of ambiguous `should`, and keep the actor clear.
- Avoid unverifiable performance or cost claims without reader-accessible data.
- Avoid security claims invalidated by security incidents, subjective or disparaging third-party claims, and superlatives (`best`, `simplest`, `fastest`, `never`, `always`).
- Account for future product or competitor changes.
- Use `ensure` and `guarantee` only when truly guaranteed. For instructions to check something, use `verify` or `check`.
- Cite sources for performance or storage metrics, frame security around intent and design (`helps with security`, `is designed for security`), compare products objectively, and stick to durable facts.
- Do not document unreleased features or products, and do not pre-announce anything without legal counsel approval.
- **Use `might` and `can` accurately:**
  * Use `might` to express possibility or an uncertain outcome.
  * Use `can` to express ability, permission, or an optional action. When `can` describes a possible outcome (such as duration or behavior), ensure the sentence does not read as an optional action for the user.

## Examples

See `references/example.md` for 50 before-and-after examples for a pre-submission checklist.
