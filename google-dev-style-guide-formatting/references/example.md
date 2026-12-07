# Style guide formatting examples

Use these before-and-after examples from the Google developer documentation style guide to apply `google-dev-style-guide-formatting` consistently alongside `google-dev-style-guide-grammar`.

## Italics# Style guide formatting examples

Use these before-and-after examples, based on the Google developer documentation style guide, to apply `google-dev-style-guide-formatting` consistently alongside `google-dev-style-guide-grammar`. The examples are grouped into eight sets that together cover the 11 rule groups in `SKILL.md`.

## Italics, notices, and paragraph structure (1-8; Section 1)

1. **Italicize first mention of a newly defined term**
   - Before: `A **Clos network** is a kind of multistage circuit switching network.`
   - After: `A *Clos network* is a kind of multistage circuit switching network.`
2. **Italicize words as words**
   - Before: `Don't use "&" (ampersand) as a conjunction. Use the word "and" instead.`
   - After: `Don't use *&* (ampersand) as a conjunction. Use the word *and* instead.`
3. **Avoid notices for in-flow explanations**
   - Before: `**Note:** Generating excessive amounts of traffic to external systems can resemble a denial-of-service attack.`
   - After: `Generating excessive amounts of traffic to external systems can resemble a denial-of-service attack.`
4. **Use `Note` only for non-critical asides**
   - Before: `Important: All VPC networks include firewall rules.`
   - After: `Note: All VPC networks include firewall rules.`
5. **Use `Caution` for potentially risky actions**
   - Before: `Be careful: We don't recommend using a subnet that's part of a dynamic route.`
   - After: `Caution: We don't recommend using a subnet that's part of a dynamic route.`
6. **Use `Warning` for security or data-loss risks**
   - Before: `Danger: Do not manually edit or delete generated table entries.`
   - After: `Warning: Do not manually edit or delete generated table entries.`
7. **Use `Success` only for dynamic feedback**
   - Before: `Done! You've successfully created a Compute Engine instance.`
   - After: `Success: You've successfully created a Compute Engine instance.`
8. **Single-idea scannable paragraph**
   - Before: `Configure the flags before you run the deployment. Deployments can fail for many reasons, such as quota limits, and the logs for a failed deployment are stored in different places depending on the region, and you can also debug errors by using the debugger, which has its own set of flags.`
   - After: `Configure the flags before you run the deployment.` (new paragraph) `If the deployment fails, check the deployment logs to find the cause.`

## Lists and tables (9-18; Section 2)

9. **Complete introductory sentence before a list**
   - Before: `Use the Submit button to:`
   - After: `Use **Submit** to do any of the following:`
10. **Complete introductory sentence before steps**
    - Before: `To get the USB driver:`
    - After: `To get the USB driver, follow these steps:`
11. **Omit redundant intro under an Objectives heading**
    - Before: `Objectives` / `In the following tutorial, you will complete the following tasks:` / `* Create an instance` / `* Snapshot an instance` / `* Delete an instance`
    - After: `Objectives` / `* Create an instance` / `* Snapshot an instance` / `* Delete an instance`
12. **Omit end punctuation on verb-only list items**
    - Before: `The API supports the following actions:` / `* Create.` / `* Replace.` / `* Update.` / `* Delete.`
    - After: `The API supports the following actions:` / `* Create` / `* Replace` / `* Update` / `* Delete`
13. **Include end punctuation on verb-object list items**
    - Before: `You can do any of the following by using the API:` / `* Create an item` / `* Replace one item with another` / `* Update an item` / `* Delete an item`
    - After: `You can do any of the following by using the API:` / `* Create an item.` / `* Replace one item with another.` / `* Update an item.` / `* Delete an item.`
14. **Keep list items syntactically parallel**
    - Before: `The API supports these actions:` / `* Create an item` / `* Removing items` / `* Update` / `* A list of deleted items`
    - After: `The API supports these actions:` / `* Create an item.` / `* Remove an item.` / `* Update an item.` / `* Delete an item.`
15. **Use serial commas without `etc.` in prose lists**
    - Before: `The service processes data like event logs, clickstream data, social network interactions, and e-commerce transactions, etc.`
    - After: `The service processes data like event logs, clickstream data, social network interactions, and e-commerce transactions.`
16. **Complete introductory sentence noting table position**
    - Before: `Environment variables:`
    - After: `Change the environment variables to values for your deployment, as listed in the following table:`
17. **Numbered table caption in sentence case without trailing period**
    - Before: `**Table 1:** Prehistoric Birds.`
    - After: `**Table 1.** Prehistoric birds`
18. **Use `<p>` rather than `<br>` inside multi-paragraph cells**
    - Before: `<td>Defines the URL for a link.<br><br>For example, go to the Google Search page.</td>`
    - After: `<td><p>Defines the URL for a link.</p><p>For example, go to the Google Search page.</p></td>`

## Procedures (19-28; Section 3)

19. **Parentheses-free `Optional:` prefix on optional steps**
    - Before: `(Optional) Type an arbitrary string...`
    - After: `Optional: Type an arbitrary string...`
20. **State location before action**
    - Before: `Go to the Monitoring page in the Google Cloud console.`
    - After: `In the Google Cloud console, go to the **Monitoring** page.`
21. **State goal before action**
    - Before: `Click File > New > Document to start a new document.`
    - After: `To start a new document, click **File > New > Document**.`
22. **Combine action and resulting dialog into the next step**
    - Before: `Press Enter. The New file dialog appears. In the New file dialog, click Next.`
    - After: ``Press `Enter`. In the **New file** dialog that appears, click **Next**.``
23. **Keep imperative verb forms consistent across steps**
    - Before: `Download the service account key to your local machine by clicking More and then clicking Download file.`
    - After: `Download the service account key to your local machine. Click **More**, and then click **Download file**.`
24. **Avoid directional language for diagrams or UI elements**
    - Before: `In the above diagram, review the network flow.`
    - After: `In the preceding diagram, review the network flow.`
25. **Omit `please` in procedural steps**
    - Before: `To open a document, please click File > Open.`
    - After: `To open a document, click **File > Open**.`
26. **Introduce commands by purpose instead of `run the following command`**
    - Before: `In Cloud Shell, deploy the load generator by running the following command:`
    - After: `In Cloud Shell, deploy the load generator:`
27. **Keep pressing Enter inside the step**
    - Before: `1. Click the search box and type custom function.` / `2. Press Enter.`
    - After: ``1. Click the search box, type `custom function`, and then press `Enter`.``
28. **Describe copy and paste instead of keyboard shortcuts**
    - Before: `Press Ctrl+C, and then press Ctrl+V...`
    - After: `Copy the command, and then paste it...`

## Numbers, math notation, units, and phone numbers (29-42; Section 4)

29. **Spell out ordinal numbers**
    - Before: `1st, 5th, 12th, 43rd`
    - After: `first, fifth, twelfth, forty-third`
30. **Spell out numbers under 10 and numbers starting a sentence**
    - Before: `164 MB is generally considered too large a file to send as an attachment.`
    - After: `In general, avoid sending files larger than 164 MB as attachments.`
31. **Spell out a number preceding another numeral**
    - Before: `This procedure creates 15 100,000-byte files.`
    - After: `This procedure creates fifteen 100,000-byte files.`
32. **Use numerals for technical quantities and mixed-range sentences**
    - Before: `The menu contains 15 options, but six of them are deselected.`
    - After: `The menu contains 15 options, but 6 of them are deselected.`
33. **Include leading zero on decimals under 1 and treat decimals as plural**
    - Before: `.3 inch` and `1.0 inch`
    - After: `0.3 inches` and `1.0 inches`
34. **Format percentages with no space and spell out at sentence start**
    - Before: `40 % of the files`
    - After: `Forty percent of the files` (and `40%` mid-sentence)
35. **Use suspended hyphens on shared numeric modifiers**
    - Before: `You can set up the system to scan for new files at 1, 2, or 3-hour intervals.`
    - After: `You can set up the system to scan for new files at one-, two-, or three-hour intervals.`
36. **Group four-digit and larger numbers with commas, omit spaces after decimals, and use `per` for rates**
    - Before: `The API supports up to 2000 vertices at $0.031 611/vCPU hour.`
    - After: `The API supports up to 2,000 vertices at $0.031611 per vCPU-hour.`
37. **Format dimensions with lowercase `x` and no spaces**
    - Before: `192 x 192`
    - After: `192x192`
38. **Use superscripts and comparison operators instead of carets or words**
    - Before: `Check whether a is greater than b, then calculate 2^3.`
    - After: `Check whether *a* > *b*, then calculate 2<sup>3</sup>.`
39. **Use words when symbol multiplication causes ambiguity**
    - Before: `The area is calculated by multiplying l × w.`
    - After: `The area is calculated by multiplying the length by the width.`
40. **Put a non-breaking space before units and repeat units in temperature ranges**
    - Before: `64GB` and `-40-85 °C`
    - After: `64 GB` and `-40 °C to 85 °C`
41. **Use `per` in prose rates and `p` in established rate abbreviations**
    - Before: `requests/day` and `Gb/s`
    - After: `requests per day` and `Gbps`
42. **Use reserved example phone numbers with non-breaking hyphens and `extension`**
    - Before: `415-555-1234 x987`
    - After: `800‑555‑0132, extension 987` (use numbers from `800‑555‑0100` through `800‑555‑0199`)

## Cross-references, links, and heading targets (43-50; Section 5)

43. **Use descriptive link text instead of vague phrases or raw URLs**
    - Before: `Want more? Click here! Or see http://www.w3.org/Protocols/rfc2616/rfc2616.html.`
    - After: `For more information about HTTP, see [RFC 9110: HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110).`
44. **Include code-element nouns outside or alongside linked code items**
    - Before: `This service supports the [GET](...) method, [HEAD](...) method, and [OPTIONS](...) method.`
    - After: ``This service supports the [`GET`](...), [`HEAD`](...), and [`OPTIONS`](...) methods.``
45. **Use `For more information about..., see...` instead of `on`**
    - Before: `For more information on indexes, see [Manage indexes](...).`
    - After: `For more information about indexes, see [Manage indexes](...).`
46. **Indicate file download types and new-tab behavior explicitly**
    - Before: `For more information, download [security features](...).`
    - After: `For more information, download the [security features PDF](...).` (and add `(opens in a new tab)` when opening a new tab)
47. **Keep punctuation and quotation marks outside linked titles**
    - Before: `For more information, see "[Meet Android Studio.](...)"`
    - After: `For more information, see [Meet Android Studio](...).`
48. **Use quotation marks for unlinked sections and italics for unlinked full-length works**
    - Before: `For more information, see Describing system versions in The Chicago Manual of Style.`
    - After: `For more information, see "Describing system versions" in *The Chicago Manual of Style*.`
49. **Add lowercase hyphenated custom anchors and preserve legacy IDs**
    - Before: `## Introduction to everything` (after renaming `Introduction to some things`)
    - After: `## Introduction to everything {: #introduction-to-some-things }`
50. **Use `see` and concise link phrases**
    - Before: `Refer to [the page that explains how you can configure load balancing and scaling for your instances](...).`
    - After: `For more information, see [Load balancing and scaling](...).`

## Code in text, samples, command-line syntax, and placeholders (51-62; Sections 6 and 7)

51. **Put code identifiers, paths, ports, and query parameters in backticks**
    - Before: `Open pg_hba.conf in /etc/postgresql/13/main, listen on TCP port 50000, and pass recursive=true.`
    - After: ``Open the `pg_hba.conf` file, which is typically in the `/etc/postgresql/13/main` directory, listen on TCP port `50000`, and pass `recursive=true`.``
52. **Keep domain names, product names, and browser URLs in ordinary font**
    - Before: ``You can find support for `Google Docs` at `https://support.example.com`.``
    - After: `You can find support for Google Docs at https://support.example.com.`
53. **Combine bold and code font for code-formatted UI items**
    - Before: `In the Network list, select my-net-2.`
    - After: ``In the **Network** list, select **`my-net-2`**.``
54. **Distinguish Boolean code values from condition evaluations**
    - Before: `If true, validates the SSL certificate. If the update succeeds, returns true.`
    - After: ``If `true`, validates the SSL certificate. If the update succeeds, returns `true`.``
    - Also correct: `The check passes if the expression is true.` (ordinary font when describing how a condition evaluates)
55. **Distinguish email input from contact email addresses**
    - Before: `Enter alex@example.com, or contact support@example.com.` (with both addresses in code font)
    - After: ``Enter `alex@example.com`. For help, contact support@example.com.``
56. **Omit class names on method names unless ambiguous**
    - Before: ``To retrieve the zebra's metadata, call its `animal.get` method.``
    - After: ``To retrieve the zebra's metadata, call its `get` method.``
57. **Format HTTP status codes and ranges consistently**
    - Before: `Returns a 400 error or a 200-299 status.`
    - After: ``Returns an HTTP `400 Bad Request` status code or an HTTP `2xx` status code.``
58. **Do not inflect code elements or use HTTP verbs as English verbs**
    - Before: `POST the data after closing the file.`
    - After: ``To add the data, send a `POST` request after calling the `close` method.``
59. **Use language-appropriate comments for omitted lines in code samples**
    - Before: `apiVersion: serving.knative.dev/v1` / `...` / `spec:`
    - After: `apiVersion: serving.knative.dev/v1` / `# Several lines are omitted here.` / `spec:`
60. **Separate command input and output blocks and use prompts for multi-line input**
    - Before: `$ adb devices` / `List of devices attached`
    - After: `Enter the following code into the terminal:` / `$ adb devices` / `The output is the following:` / `List of devices attached`
61. **Use syntax notation (`[]`, `{}`, `|`, `...`) only in syntax blocks**
    - Before: `gcloud dns GROUP [GLOBAL_FLAG ...]` (in a copy-pasteable task step)
    - After: `gcloud dns managed-zones list` (and keep `gcloud dns GROUP [GLOBAL_FLAG ...]` in reference syntax)
62. **Use `ALL_CAPS` placeholders without `MY_` and explain them in order**
    - Before: `Replace MY_BUILD_ID with your build ID.`
    - After: ``Replace `BUILD_ID` with the ID of the `WORKING` build that you copied in the preceding step.``

## UI elements and interaction (63-74; Section 8)

63. **Focus on the task when UI gestures are unnecessary**
    - Before: `Click the Refresh button on the browser toolbar to reload the page.`
    - After: `Refresh the page.`
64. **Bold UI labels without quotation marks or the word `button`**
    - Before: `In the New Project window, select "New Activity", and then click the "Next" button.`
    - After: `In the **New project** window, select the **New activity** checkbox, and then click **Next**.`
65. **Provide context when documenting UI elements outside a procedure**
    - Before: `The service lets you check the status of all jobs in the Current jobs section.`
    - After: `The service lets you check the status of all jobs in the **Current jobs** section of the service console.`
66. **Convert all-uppercase and inconsistently cased UI labels to sentence case**
    - Before: `Click NEW PROJECT, and then click New Activity.`
    - After: `Click **New project**, and then click **New activity**.`
67. **Do not use UI labels as verbs or unqualified nouns**
    - Before: `Name the account, specify a Service account ID, and save the settings.`
    - After: `In the **Name** field, enter an account name. In the **Service account ID** field, enter a name. To save the settings, click **Save**.`
68. **Avoid UI slang like `zippy` or `hamburger icon`**
    - Before: `To expand the Advanced options section, click the zippy.`
    - After: `To expand the **Advanced options** section, click the **expander arrow**.`
69. **Use accurate container terms (`window`, `page`, `dialog`, `pane`, `section`)**
    - Before: `In the Welcome pop-up window, click OK, then go to the Deployments window.`
    - After: `In the **Welcome** dialog, click **OK**, and then go to the **Deployments** page.`
70. **Distinguish `pane` from `section` inside complex views**
    - Before: `In the Create service account section, click New.`
    - After: `In the **Create service account** pane, click **New**.`
71. **Restrict `>` menu notation to menu items and include `aria-label` in HTML**
    - Before: `Select MyApp > Preferences > Languages > + > CSS.`
    - After: `Select **MyApp > Preferences**, and then select the **Languages** preference pane.`
72. **Use `navigation menu` instead of `navigation bar` or `navigation pane`**
    - Before: `In the BigQuery navigation bar, click Scheduled queries.`
    - After: `In the BigQuery navigation menu, click **Scheduled queries**.`
73. **Pair icon buttons with tooltip text and omit trailing ellipses**
    - Before: `Click more_vert, and then click Browse ....`
    - After: `Click **Settings and utilities**, and then click **Browse**.`
74. **Replace directional instructions with tooltips or toolbar context**
    - Before: `In the left-side panel, click the button with three lines.`
    - After: `Click **Menu**.`

## Semantic tagging, HTML, examples, and filenames (75-86; Sections 9-11)

75. **Use semantic HTML elements (`cite`, `em`, `strong`) instead of purely visual elements**
    - Before: `<i>The Chicago Manual of Style</i>`
    - After: `<cite>The Chicago Manual of Style</cite>`
    - Before: `Do <i>not</i> delete the file.`
    - After: `Do <em>not</em> delete the file.`
    - Before: `<b>Warning:</b> This action can't be undone.`
    - After: `<strong>Warning:</strong> This action can't be undone.`
76. **Use `<p>` and CSS instead of `<br>` or layout tables for spacing**
    - Before: `First line.<br><br>Second line.`
    - After: `<p>First line.</p><p>Second line.</p>`
77. **Indent HTML with two spaces per level and wrap lines at 80 characters**
    - Before: `<DIV CLASS="Note">Long line exceeding eighty characters without wrapping...</DIV>` (indented with a tab)
    - After: `  <div class="note">` / `    Wrapped content within 80 characters.` / `  </div>`
78. **Use reserved example domains and Punycode for IDNs**
    - Before: `Visit acme-corp.io or http://مثال.إختبار.`
    - After: ``Visit `example.com` or `xn--mgbh0fb.xn--kgbechtv`.``
79. **Use approved inclusive example names with initial surnames**
    - Before: `John Smith configured his server.`
    - After: `Quinn N. configured their server.`
80. **Use reserved company names, IPs, street addresses, and service account IDs**
    - Before: `Acme Inc. at 123 Main St. uses IP 8.8.8.8 and project foo-bar.`
    - After: ``Example Organization at 1800 Amphibious Blvd. uses IP `192.0.2.1` and project `production-1` with service account ID `123456789012345678901`.``
81. **Use lowercase, hyphens, and ASCII characters in filenames**
    - Before: `avoidingCliches.jd` or `avoiding-clichés.jd`
    - After: `avoiding-cliches.jd`
82. **Keep underscores only when matching existing directory conventions**
    - Before: `lesson-4.jd` (added to a directory with `lesson_1.jd`, `lesson_2.jd`, and `lesson_3.jd`)
    - After: `lesson_4.jd` (added to match existing underscores in that directory)
83. **Reference filenames in code font followed by `file`**
    - Before: `In build.sh, modify the default values.`
    - After: ``In the `build.sh` file, modify the default values.``
84. **Do not use file types as verbs**
    - Before: `Unzip a zip file.`
    - After: `Extract a zip file.`
85. **Use formal file type names instead of bare extensions**
    - Before: `Upload a .png file or run an .sh file.`
    - After: `Upload a PNG file or run a Bash file.`
86. **Map common extensions to standard file type names**
    - Before: `Edit the .yaml file, .json file, or .md file.`
    - After: `Edit the YAML file, JSON file, or Markdown file.`, notices, and paragraph structure (1-8)

1. **Italicize first mention of a newly defined term**
   - Before: `A **Clos network** is a kind of multistage circuit switching network.`
   - After: `A *Clos network* is a kind of multistage circuit switching network.`
2. **Italicize words as words**
   - Before: `Don't use "&" (ampersand) as a conjunction. Use the word "and" instead.`
   - After: `Don't use *&* (ampersand) as a conjunction. Use the word *and* instead.`
3. **Avoid notices for in-flow explanations**
   - Before: `**Note:** Generating excessive amounts of traffic to external systems can resemble a denial-of-service attack.`
   - After: `Generating excessive amounts of traffic to external systems can resemble a denial-of-service attack.`
4. **Use `Note` only for non-critical asides**
   - Before: `Important: All VPC networks include firewall rules.`
   - After: `Note: All VPC networks include firewall rules.`
5. **Use `Caution` for potentially risky actions**
   - Before: `Be careful: We don't recommend using a subnet that's part of a dynamic route.`
   - After: `Caution: We don't recommend using a subnet that's part of a dynamic route.`
6. **Use `Warning` for security or data-loss risks**
   - Before: `Danger: Do not manually edit or delete generated table entries.`
   - After: `Warning: Do not manually edit or delete generated table entries.`
7. **Use `Success` only for dynamic feedback**
   - Before: `Done! You've successfully created a Compute Engine instance.`
   - After: `Success: You've successfully created a Compute Engine instance.`
8. **Single-idea scannable paragraph**
   - Before: `Paragraphs should explain how to configure flags, run deployments, and debug errors in one thorough section so readers have every detail together in a single block.`
   - After: `Each paragraph should address a single idea in the fewest words and in the fewest sentences possible.`

## Lists and tables (9-18)

9. **Complete introductory sentence before a list**
   - Before: `Use the Submit button to:`
   - After: `Use the **Submit** button for any of the following purposes:`
10. **Complete introductory sentence before steps**
    - Before: `To get the USB driver:`
    - After: `To get the USB driver, follow these steps:`
11. **Omit redundant intro under an Objectives heading**
    - Before: `Objectives` / `In the following tutorial, you will complete the following tasks:` / `* Create an instance` / `* Snapshot an instance` / `* Delete an instance`
    - After: `Objectives` / `* Create an instance` / `* Snapshot an instance` / `* Delete an instance`
12. **Omit end punctuation on verb-only list items**
    - Before: `The API supports the following actions:` / `* Create.` / `* Replace.` / `* Update.` / `* Delete.`
    - After: `The API supports the following actions:` / `* Create` / `* Replace` / `* Update` / `* Delete`
13. **Include end punctuation on verb-object list items**
    - Before: `You can do any of the following by using the API:` / `* Create an item` / `* Replace one item with another` / `* Update an item` / `* Delete an item`
    - After: `You can do any of the following by using the API:` / `* Create an item.` / `* Replace one item with another.` / `* Update an item.` / `* Delete an item.`
14. **Keep list items syntactically parallel**
    - Before: `The API supports these actions:` / `* Create an item` / `* Removing items` / `* Update` / `* A list of deleted items`
    - After: `The API supports these actions:` / `* Create an item.` / `* Remove an item.` / `* Update an item.` / `* Delete an item.`
15. **Use serial commas without `etc.` in prose lists**
    - Before: `The service processes data like event logs, clickstream data, social network interactions, and e-commerce transactions, etc.`
    - After: `The service processes data like event logs, clickstream data, social network interactions, and e-commerce transactions.`
16. **Complete introductory sentence noting table position**
    - Before: `Environment variables:`
    - After: `Change the environment variables to values for your deployment, as listed in the following table:`
17. **Numbered table caption in sentence case without trailing period**
    - Before: `**Table 1:** Prehistoric Birds.`
    - After: `**Table 1.** Prehistoric birds`
18. **Use `<p>` rather than `<br>` inside multi-paragraph cells**
    - Before: `<td>Defines the URL for a link.<br><br>For example, go to the Google Search page.</td>`
    - After: `<td><p>Defines the URL for a link.</p><p>For example, go to the Google Search page.</p></td>`

## Procedures (19-28)

19. **Parentheses-free `Optional:` prefix on optional steps**
    - Before: `(Optional) Type an arbitrary string...`
    - After: `Optional: Type an arbitrary string...`
20. **State location before action**
    - Before: `Go to the Monitoring page in the Google Cloud console.`
    - After: `In the Google Cloud console, go to the **Monitoring** page.`
21. **State goal before action**
    - Before: `Click File > New > Document to start a new document.`
    - After: `To start a new document, click **File > New > Document**.`
22. **Combine action and resulting dialog into the next step**
    - Before: `Click Enter. The New file dialog appears. In the New file dialog, click Next.`
    - After: `Click **Enter**. In the **New file** dialog that appears, click **Next**.`
23. **Keep imperative verb forms consistent across steps**
    - Before: `Download the service account key to your local machine by clicking More and then clicking Download file.`
    - After: `Download the service account key to your local machine. Click **More**, and then click **Download**.`
24. **Avoid directional language for diagrams or UI elements**
    - Before: `In the above diagram, review the network flow.`
    - After: `In the preceding diagram, review the network flow.`
25. **Omit `please` in procedural steps**
    - Before: `To open a document, please click File > Open.`
    - After: `To open a document, click **File > Open**.`
26. **Introduce commands by purpose instead of `run the following command`**
    - Before: `In Cloud Shell, deploy the load generator by running the following command:`
    - After: `In Cloud Shell, deploy the load generator:`
27. **Keep pressing Enter inside the step**
    - Before: `1. Click the search box and type custom function.` / `2. Press Enter.`
    - After: `1. Click the search box, type \`custom function\`, and then press \`Enter\`.`
28. **Describe copy and paste instead of keyboard shortcuts**
    - Before: `Press Ctrl+C, and then press Ctrl+V...`
    - After: `Copy the command, and then paste it...`

## Numbers, math notation, units, and phone numbers (29-42)

29. **Spell out ordinal numbers**
    - Before: `1st, 5th, 12th, 43rd`
    - After: `first, fifth, twelfth, forty-third`
30. **Spell out numbers under 10 and numbers starting a sentence**
    - Before: `164 MB is generally considered too large a file to send as an attachment.`
    - After: `In general, avoid sending files larger than 164 MB as attachments.`
31. **Spell out a number preceding another numeral**
    - Before: `This procedure creates 15 100,000-byte files.`
    - After: `This procedure creates fifteen 100,000-byte files.`
32. **Use numerals for technical quantities and mixed-range sentences**
    - Before: `The menu contains 15 options but six of them are deselected.`
    - After: `The menu contains 15 options but 6 of them are deselected.`
33. **Include leading zero on decimals under 1 and treat decimals as plural**
    - Before: `.3 inch` and `1.0 inch`
    - After: `0.3 inches` and `1.0 inches`
34. **Format percentages with no space and spell out at sentence start**
    - Before: `40 % of the files`
    - After: `Forty percent of the files` (and `40%` mid-sentence)
35. **Use suspended hyphens on shared numeric modifiers**
    - Before: `You can set up the system to scan for new files at 1, 2, or 3-hour intervals.`
    - After: `You can set up the system to scan for new files at one-, two-, or three-hour intervals.`
36. **Group four-digit and larger numbers with commas and omit spaces after decimals**
    - Before: `The API supports up to 2000 vertices at $0.031 611/vCPU hour.`
    - After: `The API supports up to 2,000 vertices at $0.031611/vCPU hour.`
37. **Format dimensions with lowercase `x` and no spaces**
    - Before: `192 x 192`
    - After: `192x192`
38. **Use superscripts and comparison operators instead of carets or words**
    - Before: `Check whether a is greater than b, then calculate 2^3.`
    - After: `Check whether *a* > *b*, then calculate 2<sup>3</sup>.`
39. **Use words when symbol multiplication causes ambiguity**
    - Before: `The area is calculated by multiplying l × w.`
    - After: `The area is calculated by multiplying the length by the width.`
40. **Put a non-breaking space before units and repeat units in temperature ranges**
    - Before: `64GB` and `-40-85 °C`
    - After: `64 GB` and `-40 °C to 85 °C`
41. **Use `per` in prose rates and `p` in established rate abbreviations**
    - Before: `requests/day` and `Gb/s`
    - After: `requests per day` and `Gbps`
42. **Use reserved example phone numbers with non-breaking hyphens and `extension`**
    - Before: `415-555-1234 x987`
    - After: `415‑555‑0132, extension 987` (or `800‑555‑0100` through `800‑555‑0199` for generic examples)

## Cross-references, links, and heading targets (43-50)

43. **Use descriptive link text instead of vague phrases or raw URLs**
    - Before: `Want more? Click here! Or see http://www.w3.org/Protocols/rfc2616/rfc2616.html.`
    - After: `For more information about protocols, see [HTTP/1.1 RFC](https://www.w3.org/Protocols/rfc2616/rfc2616.html).`
44. **Include code-element nouns outside or alongside linked code items**
    - Before: `This service supports the [GET](...) method, [HEAD](...) method, and [OPTIONS](...) method.`
    - After: `This service supports the [\`GET\`](...), [\`HEAD\`](...), and [\`OPTIONS\`](...) methods.`
45. **Use `For more information about..., see...` instead of `on`**
    - Before: `For more information on indexes, see [Manage indexes](...).`
    - After: `For more information about indexes, see [Manage indexes](...).`
46. **Indicate file download types and new-tab behavior explicitly**
    - Before: `For more information, download [security features](...).`
    - After: `For more information, download the [security features PDF](...).` (and add `(opens in a new tab)` when opening a new tab)
47. **Keep punctuation and quotation marks outside linked titles**
    - Before: `For more information, see "[Meet Android Studio.](...)"`
    - After: `For more information, see [Meet Android Studio](...).`
48. **Use quotation marks for unlinked sections and italics for unlinked full-length works**
    - Before: `For more information, see Describing system versions in The Chicago Manual of Style.`
    - After: `For more information, see "Describing system versions" in *The Chicago Manual of Style*.`
49. **Add lowercase hyphenated custom anchors and preserve legacy IDs**
    - Before: `## Introduction to everything` (after renaming `Introduction to some things`)
    - After: `## Introduction to everything {: #introduction-to-some-things }`
50. **Use `see` and concise link phrases**
    - Before: `Refer to [the page that explains how you can configure load balancing and scaling for your instances](...).`
    - After: `For more information, see [Load balancing and scaling](...).`

## Code in text, samples, command-line syntax, and placeholders (51-62)

51. **Put code identifiers, paths, ports, and query parameters in backticks**
    - Before: `Open pg_hba.conf in /etc/postgresql/13/main, listen on TCP port 50000, and pass recursive=true.`
    - After: `Open the \`pg_hba.conf\` file, which is typically in the \`/etc/postgresql/13/main\` directory, listen on TCP port \`50000\`, and pass \`recursive=true\`.`
52. **Keep domain names, product names, and browser URLs in ordinary font**
    - Before: `You can find support for \`Google Docs\` at \`https://support.example.com\`.`
    - After: `You can find support for Google Docs at https://support.example.com.`
53. **Combine bold and code font for code-formatted UI items**
    - Before: `In the Network list, select my-net-2.`
    - After: `In the **Network** list, select **\`my-net-2\`**.`
54. **Distinguish Boolean code values from condition evaluations**
    - Before: `If true, validates the SSL certificate. If the update succeeds, returns true.`
    - After: `If true, validates the SSL certificate. If the update succeeds, returns \`true\`.`
55. **Distinguish email input from contact email addresses**
    - Before: `Enter alex@example.com, or contact \`support@example.com\`.`
    - After: `Enter \`alex\`, not \`alex@example.com\`. For help, contact support@example.com.`
56. **Omit class names on method names unless ambiguous**
    - Before: `To retrieve the zebra's metadata, call its \`animal.get\` method.`
    - After: `To retrieve the zebra's metadata, call its \`get\` method.`
57. **Format HTTP status codes and ranges consistently**
    - Before: `Returns a 400 error or a 200-299 status.`
    - After: `Returns an HTTP \`400 Bad Request\` status code or an HTTP \`2xx\` status code.`
58. **Do not inflect code elements or use HTTP verbs as English verbs**
    - Before: `POST the data after closeing the file.`
    - After: `To add the data, send a \`POST\` request after calling the \`close\` method.`
59. **Use language-appropriate comments for omitted lines in code samples**
    - Before: `apiVersion: serving.knative.dev/v1` / `...` / `spec:`
    - After: `apiVersion: serving.knative.dev/v1` / `# Several lines are omitted here.` / `spec:`
60. **Separate command input and output blocks and use prompts for multi-line input**
    - Before: `$ adb devices` / `List of devices attached`
    - After: `Enter the following code into the terminal:` / `$ adb devices` / `The output is the following:` / `List of devices attached`
61. **Use syntax notation (`[]`, `{}`, `|`, `...`) only in syntax blocks**
    - Before: `gcloud dns GROUP [GLOBAL_FLAG ...]` (in a copy-pasteable task step)
    - After: `gcloud dns managed-zones list` (and keep `gcloud dns GROUP [GLOBAL_FLAG ...]` in reference syntax)
62. **Use `ALL_CAPS` placeholders without `MY_` and explain them in order**
    - Before: `Replace MY_BUILD_ID with your build ID.`
    - After: `Replace \`BUILD_ID\` with the ID of the \`WORKING\` build that you copied in the preceding step.`

## UI elements and interaction (63-74)

63. **Focus on the task when UI gestures are unnecessary**
    - Before: `Click the Refresh button on the browser toolbar to reload the page.`
    - After: `Refresh the page.`
64. **Bold UI labels without quotation marks or the word `button`**
    - Before: `In the New Project window, select "New Activity", and then click the "Next" button.`
    - After: `In the **New project** window, select the **New activity** checkbox, and then click **Next**.`
65. **Provide context when documenting UI elements outside a procedure**
    - Before: `The service lets you check the status of all jobs in the Current jobs section.`
    - After: `The service lets you check the status of all jobs in the **Current jobs** section of the service console.`
66. **Convert all-uppercase and inconsistently cased UI labels to sentence case**
    - Before: `Click NEW PROJECT, and then click New Activity.`
    - After: `Click **New project**, and then click **New activity**.`
67. **Do not use UI labels as verbs or unqualified nouns**
    - Before: `Name the account, specify a Service account ID, and save the settings.`
    - After: `In the **Name** field, enter an account name. In the **Service account ID** field, enter a name. To save the settings, click **Save**.`
68. **Avoid UI slang like `zippy` or `hamburger icon`**
    - Before: `To expand the Advanced options section, click the zippy.`
    - After: `To expand the **Advanced options** section, click the **expander arrow**.`
69. **Use accurate container terms (`window`, `page`, `dialog`, `pane`, `section`)**
    - Before: `In the Welcome pop-up window, click OK, then go to the Deployments window.`
    - After: `In the **Welcome** dialog, click **OK**, and then go to the **Deployments** page.`
70. **Distinguish `pane` from `section` inside complex views**
    - Before: `In the Create service account section, click New.`
    - After: `In the **Create service account** pane, click **New**.`
71. **Restrict `>` menu notation to menu items and include `aria-label` in HTML**
    - Before: `Select MyApp > Preferences > Languages > + > CSS.`
    - After: `Select **MyApp > Preferences**, and then select the **Languages** preference pane.`
72. **Use `navigation menu` instead of `navigation bar` or `navigation pane`**
    - Before: `In the BigQuery navigation bar, click Scheduled queries.`
    - After: `In the BigQuery navigation menu, click **Scheduled queries**.`
73. **Pair icon buttons with tooltip text and omit trailing ellipses**
    - Before: `Click more_vert, and then click Browse ....`
    - After: `Click **Settings and utilities**, and then click **Browse**.`
74. **Replace directional instructions with tooltips or toolbar context**
    - Before: `In the left-side panel, click the button with three lines.`
    - After: `Click **Menu**.`

## Semantic tagging, HTML, examples, and filenames (75-86)

75. **Use semantic HTML elements (`cite`, `em`, `strong`) instead of visual misuse**
    - Before: `<i>The Chicago Manual of Style</i> and <strong>Note:</strong>`
    - After: `<cite>The Chicago Manual of Style</cite> and <b>Note:</b>`
76. **Use `<p>` and CSS instead of `<br>` or layout tables for spacing**
    - Before: `First line.<br><br>Second line.`
    - After: `<p>First line.</p><p>Second line.</p>`
77. **Indent HTML with two spaces per level and wrap lines at 80 characters**
    - Before: `\t<DIV CLASS="Note">Long line exceeding eighty characters without wrapping...</DIV>`
    - After: `  <div class="note">` / `    Wrapped content within 80 characters.` / `  </div>`
78. **Use reserved example domains and Punycode for IDNs**
    - Before: `Visit acme-corp.io or http://مثال.إختبار.`
    - After: `Visit \`example.com\` or \`xn--kgbechtv\`.`
79. **Use approved inclusive example names with initial surnames**
    - Before: `John Smith configured his server.`
    - After: `Quinn N. configured their server.`
80. **Use reserved company names, IPs, street addresses, and service account IDs**
    - Before: `Acme Inc. at 123 Main St. uses IP 8.8.8.8 and project foo-bar.`
    - After: `Example Organization at 1800 Amphibious Blvd. uses IP \`192.0.2.1\` and project \`production-1\` with service account ID \`123456789012345678901\`.`
81. **Use lowercase, hyphens, and ASCII characters in filenames**
    - Before: `avoidingCliches.jd` or `avoiding-clichés.jd`
    - After: `avoiding-cliches.jd`
82. **Keep underscores only when matching existing directory conventions**
    - Before: `lesson-4.jd` (added to a directory with \`lesson_1.jd\`, \`lesson_2.jd\`, and \`lesson_3.jd\`)
    - After: `lesson_4.jd` (added to match existing underscores in that directory)
83. **Reference filenames in code font followed by `file`**
    - Before: `In build.sh, modify the default values.`
    - After: `In the \`build.sh\` file, modify the default values.`
84. **Do not use file types as verbs**
    - Before: `Unzip a zip file.`
    - After: `Extract a zip file.`
85. **Use formal file type names instead of bare extensions**
    - Before: `Upload a .png file or run an .sh file.`
    - After: `Upload a PNG file or run a Bash file.`
86. **Map common extensions to standard file type names**
    - Before: `Edit the .yaml file, .json file, or .md file.`
    - After: `Edit the YAML file, JSON file, or Markdown file.`
