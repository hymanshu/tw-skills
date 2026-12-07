---
name: google-dev-style-guide-formatting
description: Format, structure, and audit technical documentation per the Google developer documentation style guide. Use for lists, tables, procedures, numbers, units, code, placeholders, UI elements, links, HTML, filenames, and examples. For grammar, voice, tense, word choice, and inclusivity, use google-dev-style-guide-grammar.
---

# Google developer documentation style guide formatting

Format, structure, and audit technical documentation for scannability, structural consistency, code accuracy, UI precision, and compliant examples per the Google developer documentation style guide. Works alongside `google-dev-style-guide-grammar`, which owns language and tone rules.

## When to use this skill

- Format or review technical documentation for lists, tables, notices, procedures, numbers, units, math notation, or phone numbers.
- Audit inline code, code samples, command-line syntax, placeholders, UI elements, links, headings, HTML formatting, filenames, or example data.
- Align raw technical drafts or reference material with Google developer documentation formatting rules.

## Audit workflow

Run these steps on every input before producing the final output:

- Identify the structural and technical elements in the draft (prose, lists, tables, procedures, code, UI labels, links, filenames, or example values).
- Check every rule group in Sections 1 through 11 against the input.
- Apply formatting fixes while preserving technical accuracy and pairing cleanly with `google-dev-style-guide-grammar`.
- Check `references/example.md` before finishing.
- Present the rewritten Markdown first, followed by a brief edit summary.

## 1. Italics, notices, and paragraph structure

- Italicize the first mention of a newly defined term and do not use bold or quotation marks.
- Italicize words, phrases, or letters referred to as themselves (words as words) rather than using bold or quotation marks.
- Use `Note`, `Caution`, `Warning`, and `Success` (interactive or dynamic content only) sparingly so they stay distinct.
- Do not group multiple notices together, and draft text normally first to see whether a notice is needed.
- Use a note only for relevant, non-critical asides outside the main text flow.
- Never use a note for cross-references, prerequisites, prior steps, full procedural steps, essential success information, or expected results.
- Focus each paragraph on a single idea using concise sentences and short paragraphs (often 5 or 6 sentences or fewer).
- Put critical information first in each paragraph, left-align text, and avoid forced line breaks inside sentences or paragraphs.
- Use `Note` for non-critical asides, `Caution` for potentially risky actions, and `Warning` for security or data-loss risks. Use `Success` only for dynamic or interactive feedback—never in ordinary static documentation.

**Single-idea paragraphs:** Address one idea per paragraph in as few words and sentences as possible. Paragraphs longer than 5 or 6 sentences often indicate too many ideas, though a single-idea paragraph may be longer if it stays focused on one point.

## 2. Lists and tables

- Use numbered lists for significant sequences (`ol`, `li`), bulleted lists for non-sequential items (`ul`, `li`), description lists for terms and descriptions (`dl`, `dt`, `dd`), or bulleted run-in headings (`ul`, `li`) to highlight concepts or save space.
- Do not use a list for a single item except a single-step procedure.
- Use `p` rather than `br` for multiple paragraphs inside a list item or table cell.
- Introduce lists with a complete sentence when context is needed, ending with a colon if immediately preceding the list or a period if separated by other material.
- Keep list items syntactically parallel and capitalize initial letters unless case conveys meaning.
- Omit end punctuation on single words, verb-free items, code-only items, or link-only items; put periods on `dd` descriptions and not `dt` terms.
- Format run-in headings consistently and use serial commas without `etc.` or "and so on" in prose lists.
- Use tables for two-dimensional data with three or more related pieces of information per item.
- Do not use tables for page layout, single-row or single-column data where inappropriate, code snippets, long one-dimensional lists, or mid-procedure placement.
- Introduce tables with a complete sentence noting position ("the following table" or "the preceding table") and place tables adjacent to text, never mid-sentence.
- Add numbered captions (`Table NUMBER. DESCRIPTION` in sentence case without a trailing period) when multiple tables are nearby, and refer to `table 2` in lowercase unless starting a sentence.
- Avoid custom table styling, merged cells, or images-only information; use `th` with `scope` and sentence-case headers without trailing punctuation.

## 3. Procedures

- Introduce procedures with a complete sentence providing context when needed, without repeating the heading or ending in a partial sentence.
- Write single-step procedures as a sentence or a single bullet.
- Label sub-steps with lowercase letters and sub-sub-steps with lowercase Roman numerals.
- Order complex step parts as action, command, placeholders, command explanation, output, and result or explanation.
- Combine small sequential UI selections with `>`, and separate or tab multiple procedures while favoring keyboard accessibility, shortest path, or familiar language.
- Reference repeated procedures instead of repeating them, and prefix optional steps with `Optional:`.
- State where to complete a task and the goal before the action, and state results or justifications after the action.
- Start the first sentence of a step with an imperative verb, keep verb forms parallel, and separate distinct instructions into separate steps.
- Avoid directional terms (`above`, `below`, `right-hand side`), avoid `please`, avoid `run the following command`, and avoid keyboard shortcuts.
- Include pressing Enter inside the step when required rather than splitting it into its own step, and state advance preparation needs upfront.

## 4. Numbers, math notation, units, and phone numbers

- Spell out ordinal numbers and numbers zero through nine, plus sentence-starting numbers or numbers before a numeral (except four-digit years at sentence start and words for approximate millions or billions).
- Use numerals for 10 and above, technical quantities, page/chapter/step numbers, prices, unitless math numbers, numbers sharing a sentence with a number above 9, negative numbers, most fractions, percentages, dimensions (`192x192` with lowercase `x` and no spaces), decimals (with a leading zero below 1 and plural treatment), measurements, and ranges.
- Prefer Arabic numerals over Roman numerals except for sub-steps.
- Format percentages with numerals and `%` with no space (spelling out number and `percent` at sentence start), join number ranges with a hyphen and no spaces (avoiding en dashes), and use suspended hyphens on shared numeric compound modifiers.
- Format US currency with `$`, commas, and decimal points, group four or more digits with commas (never after decimals), and pair numbers with practical real-world implications.
- Use HTML entities for mathematical symbols (except keyboard `+`, `/`, and `=` where permitted), keep non-breaking spaces around operators without italicizing operators, italicize variables, and use exponent or subscript tags rather than carets.
- Express fractions as decimals when possible or hyphenate word fractions, and use words when mathematical notation causes ambiguity.
- Put a non-breaking space between numbers and most units (except currency, percent, or angle degrees), put a non-breaking space before `°C`, `°F`, or `K` with no space between `°` and `C`/`F` and no degree symbol on `K`, repeat units with `to` in ranges, and hyphenate multiplied units (`vCPU-hours`, `person-hours`).
- Use lowercase `k` with no space and a qualifying noun for thousands (`55k download operations`), clarify ambiguous currency (`US$10`), use `per` instead of `/` in prose rates (shortening to `p` only in established abbreviations like `Gbps`), and match decimal (`kB`, `MB`, `GB`) or binary (`KiB`, `MiB`, `GiB`) byte units to the technology.
- Use reserved example phone numbers in `800-555-0100` through `800-555-0199` with non-breaking hyphens, prefix non-NANP country codes with `+` and no space, and format extensions as `, extension 987`.
- Join ranges with a hyphen and no spaces (do not use an en dash), or use `from ... to ...` or `through` when a hyphen creates ambiguity.
- Use `to` rather than a hyphen so the hyphen is not confused with a minus sign, and repeat the unit on both numbers when using unit symbols or abbreviations (for example, `-40 °C to 85 °C`).

## 5. Cross-references, links, and heading targets

- Include links selectively, provide brief context on the page when possible, avoid duplicate links on the same page unless justified, and link to the most relevant page or heading.
- Use descriptive link text (exact page title or concise descriptive phrase starting with key words) rather than vague text ("this document", "click here") or raw URLs.
- Include both long form and abbreviation in link text when paired, and include code-element descriptions with linked commands or code items.
- Introduce dedicated cross-references with "For more information, see..." or "For more information about..., see..." (using `about`, not `on`).
- Clarify link purpose and unexpected behavior (file downloads with file type, email links, same-page sections, other-page sections with matching titles, or new tabs).
- Let links open in the current tab unless explained otherwise, avoid external link icons, place punctuation outside link tags, and omit quotation marks on linked titles.
- Use quotation marks for unlinked short works or sections and italics for unlinked full-length titles.
- Reserve underlining for links so static text is not mistaken for links.
- Add custom anchors (`{: #anchor-name }`) in lowercase with hyphens for shorter anchors, frequently linked sections, or revised headings, and preserve older IDs when revising headings.
- Use site-root-relative URLs for internal links, prefer HTTPS for external links, avoid reusing identical link text for different targets in one document, and use `see` when referring to links.

## 6. Code in text and code samples

- Use code font (backticks) for verbatim entry, boundary demarcation, and code items: attributes/values, class names, command output, CLI utilities, data types, database elements, defined constants, DNS record types, HTML/XML element names without `<>`, enum names, environment variables, filenames/paths, folders/directories, HTTP content-types/status codes/verbs, IAM roles, IP addresses, language keywords, methods/functions, namespace aliases, placeholders, package names, port numbers, query parameters/values, code strings, text input, and dynamic UI text.
- Use fenced code blocks for multi-line code or output.
- Keep domain names, product/service/organization names, and browser URLs in ordinary font unless they appear as computer input, output, or code entities.
- Combine code font and bold for code-formatted UI elements, and avoid extra quotation marks around code.
- Format Boolean literals (`true`, `false`, `1`, `0`) as code when they are values, such as a parameter value or a returned value, and in ordinary font when they describe how a condition evaluates ("the expression is true").
- Format email addresses as code for input or output and as non-code links for contact references, omit class names on method names unless ambiguous, and format HTTP status codes as `HTTP 400 Bad Request` or `2xx` ranges.
- Avoid inflecting or using code elements as verbs or nouns; attach a noun to inflect instead ("the `ADDRESS` constant's value", "send a `POST` request").
- Link to authoritative third-party documentation rather than duplicating external standards in full, while providing brief on-page context when helpful.
- Follow the relevant code style guide for indentation (commonly two spaces per level, no tabs), wrap lines around 80 characters, use language-appropriate comments instead of dots or ellipses for omitted code (and avoid click-to-copy on blocks with omissions), and end code sample introductions with a colon if immediately preceding the sample or a period if separated.

## 7. Command-line syntax and placeholders

- Link to the command reference in introductory text, keep optional arguments minimal in non-reference tasks, and provide runnable click-to-copy commands without syntax brackets, braces, pipes, or ellipses.
- Wrap command lines over 80 characters with four-space indentation and continuation characters (` \` on Linux/Cloud Shell or ` ^` on Windows).
- Include prompts (`$`) on multi-line input without directory paths (adding prompts when context changes), and separate input and output blocks.
- Mark optional arguments with `[...]`, mutually exclusive choices with `{... | ...}`, and repeating arguments with `...` (no spaces).
- Show command output only when helpful with standard lead-ins and three-dot lines (`...`) for omitted output lines.
- Use descriptive `ALL_CAPS` placeholder names with underscore delimiters, avoiding single or repeated `x` (except `xx` in HTTP status codes) and avoiding possessive prefixes like `MY_` or `YOUR_`.
- Keep syntax delimiters (`[]`, `{}`, `|`, `...`) outside placeholder formatting, explain each placeholder on first use, use `Replace PLACEHOLDER with...` for one placeholder, and use `Replace the following:` in appearance order for two or more placeholders (or `This output includes the following values:` for output placeholders).

## 8. UI elements and interaction

- State instructions in terms of what the reader accomplishes rather than widgets or gestures when practical.
- Format visible UI element names in **bold** using `**`, not `__`, combining bold with code font only when the UI element also meets code-font rules.
- Do not bold official product or feature names unless directly naming a UI element on the page, and provide context when documenting UI elements outside a procedure.
- Convert all-uppercase or inconsistently cased UI labels to sentence case.
- Do not turn UI element names into verbs or nouns; pair them with an appropriate verb or noun ("In the **Name** field, enter an account name." or "To save the settings, click **Save**.").
- Avoid UI slang such as `hamburger icon` or `zippy`, and distinguish `window`, `page`, `dialog`, `pane` (or `panel`), and `section` without mislabeling panes or sections as areas or columns.
- Refer to menu entries as `command` (or `menu item` when documenting interface construction), use `the LABEL_NAME menu` or `>` with non-breaking spaces before `>` and a single bold span with `aria-label` (restricting `>` to menu items), avoid calling a menu a `drop-down`, and call navigation controls a `navigation menu`.
- Name toolbars when helpful, refer to buttons by label without quotes or the word "button", pair icon buttons with their tooltip text and non-breaking spaces, omit trailing ellipses from UI names, and avoid directional terms (`above`, `below`, `right-hand side`) by using tooltips, context, or screenshots instead.
- Use accurate terms for tabs, text boxes or fields, list/combo/spin boxes, checkboxes, radio buttons, expander arrows, and toggles, format keyboard keys in code font (uppercase letters, spelled-out modifiers), and use standard verbs (`click`, `select`, `enter`, `clear`) consistently. Use `press` for keyboard keys.

## 9. Semantic tagging and HTML formatting

- Use HTML elements for their semantic meaning (such as `cite` for standalone works), use CSS rather than tables or frames for layout, and use heading tags (`h1`, `h2`) strictly for hierarchy rather than visual styling.
- Use `em` for emphasis vs. `i` for non-emphasis italics, use `strong` for strong importance vs. `b` for visual bold, and use `p` plus CSS rather than `br` for line spacing.
- Follow Google's HTML/CSS style guide while retaining optional elements, indent with two spaces per level rather than tabs, use lowercase tags and attributes, and avoid trailing spaces unless required by Markdown.
- Wrap HTML lines at 80 characters, except `meta` lines, long URLs (which can sit on their own line with `href`), code blocks when preserving existing file style or code meaning, or small edits matching an existing file's line length.

## 10. Example domains, names, and anonymized data

- Never expose real PII or real domain, email, person, or project names.
- Use reserved domains (`example.com`, `example.org`, `example.net`, Google documentation domains, or IDN test domains with Punycode) and generic example emails (`dana@example.com`, `support@example.net`).
- Use inclusive names from the approved list with first-name-plus-initial surnames (`Quinn N.`), gender-neutral singular pronouns (`they`, `their`, `theirs`), and non-stereotypical roles (using `Alice` and `Bob` only when matching a specification).
- Use `Example Organization` (or `Enterprise Example Organization` and `Startup Example Organization`), US `800-555-0100` through `800-555-0199` phone numbers, RFC 5737 IPv4 (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), RFC 3849 IPv6 (`2001:db8::/32`), fictional street addresses (`1800 Amphibious Blvd.`), meaningful non-`foo`/`bar`/`baz` project names (`staging`, `production-1`), and service account ID `123456789012345678901`.

## 11. Filenames and file types

- Use lowercase, hyphens (not underscores, for search and SEO), and standard ASCII alphanumeric characters for file and directory names, and avoid generic names like `document1.html`.
- Keep existing underscore, tool, or API naming when consistency or generated output requires it, and use the exact spelling when referencing a file.
- Put filenames in code font followed by the word `file` ("the `build.sh` file"), and introduce file code samples with a sentence naming the file.
- Avoid turning file types into verbs ("Extract a zip file," not "Unzip a zip file").
- Use formal file type names (`PNG file`, `Bash file`, `JSON file`, `Markdown file`, `YAML file`) rather than bare extensions (`.png` file or `.sh` file).

## Examples

See `references/example.md` for before-and-after formatting examples covering the 11 rule groups above.
