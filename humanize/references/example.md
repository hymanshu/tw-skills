# Prose cleanup examples

Use these before-and-after examples to apply `humanize` consistently alongside `google-dev-style-guide-grammar` and `google-dev-style-guide-formatting`. Pattern IDs (**A to W**, **ENG-1 to ENG-12**, and **AGT-1 to AGT-10**) refer to `references/patterns.md`.

The examples use invented products, versions, and values. Replace them with facts from the source text, and never copy example details into real documentation. Text in square brackets that starts with `Author:` is a question for the author, not text to publish. An "After" text never adds a product fact that the "Before" text doesn't contain, so where a fix needs one, the example uses a placeholder.

## Openers and meta-commentary (patterns A, B)

1. **Remove a throat-clearing opener**
   - Before: In today's fast-paced world of software development, it's more important than ever to understand how authentication works. In this guide, we will explore how to set up token-based authentication in Example API.
   - After: To set up token-based authentication in Example API, [Author: state the first step, such as how to create a token.]
2. **Replace a "let's dive in" opener with a plain introduction**
   - Before: Let's dive into the configuration options available to you.
   - After: The following configuration options are available:
3. **Remove meta-commentary but keep a real risk**
   - Before: It's important to note that deleting a project is permanent.
   - After: Deleting a project is permanent.
4. **Delete meta-commentary that adds nothing**
   - Before: It's worth mentioning that the cache is cleared every 24 hours.
   - After: The cache is cleared every 24 hours.
5. **Remove an audience-label opener**
   - Before: Whether you're a beginner or an experienced developer, this tutorial will help you get started with Example CLI.
   - After: [Author: open with the first prerequisite or step, such as how to install Example CLI.]

## Closers and summaries (pattern C)

6. **Delete a summary that repeats the section**
   - Before: You've now installed the package, created a config file, and started the service. In summary, these steps set up everything you need to begin using Example Service.
   - After: Example Service is running. [Author: link to the next task.]
7. **Delete a pleasantry**
   - Before: That's it! I hope this guide helped you configure logging. Don't hesitate to reach out if you have any questions.
   - After: Delete the closing paragraph, and end the guide on the last logging step. [Author: add a link to related logging documentation or to support, if appropriate.]

## Hedging and vague claims (patterns D, N)

8. **Remove a stacked hedge**
   - Before: This setting may potentially help to improve performance in some cases.
   - After: This setting can improve performance. [Author: state the condition under which it helps and the measured improvement.]
9. **Keep one hedge and ask for the condition**
   - Before: This approach might possibly cause issues sometimes.
   - After: This approach can cause problems. [Author: state the condition and the problem.]
10. **Replace unattributed authority**
    - Before: Experts agree that you should rotate keys regularly.
    - After: Rotate keys regularly. [Author: state the rotation interval, and cite the policy or standard that requires it.]
11. **Replace a vague quantity**
    - Before: The library supports a wide variety of file formats.
    - After: The library supports the following file formats: [Author: list them.]

## Stock vocabulary and intensifiers (patterns E, F, Q, R)

12. **Replace inflated verbs**
    - Before: You can leverage the built-in scheduler to facilitate the automation of recurring tasks.
    - After: You can use the built-in scheduler to automate recurring tasks.
13. **Replace "robust" with a property**
    - Before: Example Queue provides a robust and seamless retry mechanism.
    - After: Example Queue retries failed jobs. [Author: state the retry limit, the delay between attempts, and what happens after the last attempt.]
14. **Remove intensifiers**
    - Before: This is a really powerful feature that very easily lets you filter results.
    - After: Use this feature to filter results. [Author: name the parameter or command, and list the supported filters.]
15. **Replace figurative nouns and metaphors**
    - Before: This guide takes you on a journey through the complex landscape of cloud configurations.
    - After: [Author: state what the guide covers, such as the specific configuration tasks.]
16. **Replace a nominalization**
    - Before: The service performs a validation of the input and makes a determination about whether to accept it.
    - After: The service validates the input and decides whether to accept it.
17. **Replace "we" and "our" when no organization is named**
    - Before: In our platform, we recommend that you enable audit logging before we roll out changes to production.
    - After: Before you deploy changes to production, enable audit logging. [Author: confirm whether audit logging is required or only recommended.]

## Sentence structure and rhythm (patterns G, H, I, J, K)

18. **Remove a contrast formula**
    - Before: Caching isn't just about speed. It's about reducing load on your database.
    - After: Caching reduces load on your database and speeds up responses.
19. **Replace a padded triple with measurements**
    - Before: The new version is faster, more efficient, and more performant.
    - After: [Author: replace these claims with measured differences, such as processing time for a stated workload.]
20. **Reduce parentheticals and asides**
    - Before: The proxy, which, by default, listens on port 8080, forwards requests to the backend (assuming it is healthy) and returns the response.
    - After: By default, the proxy listens on port 8080. It forwards requests to the backend if the backend is healthy and returns the response.
21. **Remove a rhetorical question**
    - Before: So what happens when the connection drops? The client retries three times.
    - After: When the connection drops, the client retries three times.
22. **Combine repeated sentence templates and vary sentence length naturally**
    - Before: The server receives the request. The server validates the request. The server processes the request. The server returns the response.
    - After: Incoming requests are validated and processed before the server returns a response. If validation fails, the server rejects the request immediately.

## Structure and formatting (pattern L)

23. **Replace bold lead-in bullets that make one connected point**
    - Before: Bullets: **Speed:** The tool runs faster. **Simplicity:** The tool is simpler to use. **Reliability:** The tool fails less often.
    - After: The tool runs faster and fails less often than the previous version. [Author: add measured differences.]
24. **Replace bold lead-in bullets with plain sentences**
    - Before: Bullets: **Structure:** Topics must stand alone. **Metadata:** Tags help retrieval filter results. **Governance:** Owners retire stale content.
    - After: Each topic must stand alone. Tags help retrieval filter results, and owners retire stale content.
25. **Keep plain bullets without bold lead-ins for scannable items**
    - Before:
      - **Config file:** `config.yaml`
      - **Default port:** `8080`
      - **Log format:** JSON
    - After:
      - Configuration file: `config.yaml`
      - Default port: `8080`
      - Log format: JSON
26. **Remove an unneeded heading and summary box**
    - Before: A section titled "Overview" containing one sentence, followed by a box titled "Key takeaways" repeating that sentence.
    - After: Merge the sentence into the preceding section, and delete the box.
27. **Keep a list when the reader must follow steps**
    - Before: First, you will want to install the package, and then after that you can go ahead and initialize the project, and finally you should run the build.
    - After: To build the project, complete the following steps: 1. Install the package. 2. Initialize the project. 3. Run the build. (Format as a numbered list, one step per item.)

## Tone, specificity, and references (patterns M, O, P)

28. **Replace promotional language**
    - Before: Example Cloud offers a game-changing, best-in-class storage solution.
    - After: Example Cloud provides storage. [Author: list the capabilities that the source supports, such as regions, versioning, and lifecycle rules.]
29. **Replace a generic example with a placeholder for the author**
    - Before: For example, imagine you have a company called Company A that wants to process some data.
    - After: [Author: add a realistic example, such as a team that loads daily sales files and handles a missing file.]
30. **Replace a vague pronoun**
    - Before: The scheduler passes the job to the worker, which sends the result to the queue. This can cause delays.
    - After: The scheduler passes the job to the worker, which sends the result to the queue. [Author: replace "This" with the specific cause of the delays.]

## Announced insights, connectives, and slogans (patterns U, V, W)

31. **State the observation instead of announcing it (pattern U)**
    - Before: What struck me most was how often reviewers disagreed about the same pull request.
    - After: Reviewers often disagreed about the same pull request. [Author: add how often, and one example of a disagreement.]
32. **Delete a "here's the thing" lead-in (pattern U)**
    - Before: Here's the thing: documentation is part of the product. Let that sink in.
    - After: Documentation is part of the product. [Author: add the evidence or consequence, such as what happens when the documentation is wrong.]
33. **Replace "it made me realize" with the finding (pattern U)**
    - Before: It made me realize that our onboarding docs assumed too much.
    - After: The onboarding docs assume that the reader already knows [Author: name what the docs assume.].
34. **Delete a chain of connectives (pattern V)**
    - Before: The service validates the request. Additionally, it checks the API key. Furthermore, it logs the result. Moreover, it returns the response.
    - After: The service validates the request, checks the API key, logs the result, and returns the response.
35. **Replace repeated "However" with plain words (pattern V)**
    - Before: The cache is cleared every 24 hours. However, you can change the interval. However, the minimum is one hour.
    - After: The cache clears every 24 hours. You can change the interval, though the minimum is one hour.
36. **Replace a slogan with the claim (pattern W)**
    - Before: Automation scales the process. People set the standard.
    - After: [Author: state which process the automation scales, what the standard is, who sets it, and what you observed. Replace the slogan with that claim.]
37. **Delete a "future of" closer (pattern W)**
    - Before: The future of documentation is conversational.
    - After: [Author: state the specific change, the product, and the timing, or delete the sentence if there is none.]

## Full-paragraph examples

38. **Concept paragraph**
    - Before: In the rapidly evolving world of cloud computing, it is crucial to understand the importance of load balancing. Load balancing is a powerful technique that plays a vital role in ensuring that your applications remain highly available and performant. By leveraging a load balancer, you can seamlessly distribute traffic across multiple servers, which helps to improve reliability, scalability, and efficiency. In conclusion, load balancing is an essential component of any robust architecture.
    - After: A load balancer distributes traffic across multiple servers, which helps keep your application available. [Author: describe how the load balancer handles a failed server and how it affects performance.]
39. **Procedure introduction**
    - Before: Now that we've covered the basics, let's walk through the process of configuring the firewall. It's important to note that you'll want to make sure you have the necessary permissions before proceeding.
    - After: Before you configure the firewall, make sure that you have the necessary permissions. [Author: name the required role and where to check it.]
40. **Release note**
    - Before: We're thrilled to announce an exciting new update that brings numerous improvements to your experience! This release includes enhancements to performance and several bug fixes.
    - After: This release improves performance and fixes several bugs. [Author: list each change, with the version number and the measured improvement.]

## Em dashes and sentence length (patterns S, T)

41. **Replace a dashed aside with separate sentences (pattern S)**
    - Before: The cache — a simple in-memory store — clears every 24 hours.
    - After: The cache is a simple in-memory store. It clears every 24 hours.
42. **Replace a dashed reveal (pattern S)**
    - Before: There is one catch — the token expires after 15 minutes.
    - After: The token expires after 15 minutes.
43. **Replace a dash before a list with a colon (pattern S)**
    - Before: The service supports three formats — CSV, JSON, and Parquet.
    - After: The service supports three formats: CSV, JSON, and Parquet.
44. **Replace a dashed consequence with a conjunction (pattern S)**
    - Before: Retries are automatic — you don't need to write retry logic.
    - After: Retries are automatic, so you don't need to write retry logic.
45. **Fold a dashed interruption into the condition (pattern S)**
    - Before: If the file is missing — or if it's empty — the importer stops.
    - After: If the file is missing or empty, the importer stops.
46. **Rewrite a paragraph with several dashes (pattern S)**
    - Before: The agent — running as a background service — polls the server every minute — and caches the response — unless the server returns an error.
    - After: The agent runs as a background service and polls the server every minute. It caches each response unless the server returns an error.
47. **Replace a dash in a range (pattern S)**
    - Before: Use a port in the range 8000 — 8100.
    - After: Use a port in the range 8000 to 8100.
48. **Replace an em dash in a warning (pattern S)**
    - Before: Back up your data first—the upgrade can't be undone.
    - After: Back up your data first because the upgrade cannot be undone.
49. **Split a sentence that carries several ideas (pattern T)**
    - Before: When you run the deployment command, the tool reads the configuration file, validates each setting against the schema, creates the resources that are listed in the manifest, and then prints a summary of what was created, which you can use to verify the deployment.
    - After: The deployment command reads the configuration file and validates every setting against the schema. It then creates the resources listed in the manifest and prints a summary that you can use to verify the deployment.
50. **Convert a multi-action step into numbered steps (pattern T)**
    - Before: In the console, open the Settings page, find the Security section, click Add key, enter a name for the key, select the expiration date, and click Create.
    - After: 1. In the console, go to the **Settings** page. 2. In the **Security** section, click **Add key**. 3. Enter a name for the key. 4. Select an expiration date. 5. Click **Create**. (Format as a numbered list, one action per step.)
51. **Untangle nested clauses (pattern T)**
    - Before: If the connection fails, which can happen when the network is unstable or when the server is overloaded, the client retries the request, unless the request isn't idempotent, in which case it returns an error.
    - After: Network instability or server overload can cause connection failures. When a failure occurs, the client retries idempotent requests and returns an error immediately for non-idempotent requests.
52. **Replace a chain of prepositional phrases with a verb (pattern T)**
    - Before: The configuration of the authentication of users for the application in the production environment is done in the settings file.
    - After: Configure user authentication for the production environment in the settings file.
53. **Turn a long series into a list (pattern T)**
    - Before: The report includes the request count, the error rate, the median latency, the 95th percentile latency, the ten slowest endpoints, and the number of unique clients for each day.
    - After: Each daily report includes the following values: (bulleted list) request count, error rate, median latency, 95th percentile latency, the ten slowest endpoints, and unique client count.

## Engineer-written documentation habits (ENG-1 to ENG-12)

54. **Remove internal references (ENG-1)**
    - Before: Deploy to the usual staging cluster. If Priya's job fails, ping #platform-oncall and mention PLAT-482.
    - After: Deploy the application to the staging cluster. [Author: the original names a person, an internal chat channel, and a ticket. Name the cluster, and state what readers should do if the deployment fails, or remove the sentence.]
55. **Replace a codename and define an acronym (ENG-1)**
    - Before: Hermes retries failed messages through the DLQ.
    - After: Example Messaging retries failed messages through the dead-letter queue (DLQ). [Author: replace the codename Hermes with the public product name, and explain how the DLQ is involved in retries.]
56. **Remove assumed-knowledge words (ENG-2)**
    - Before: Obviously, you need to set the API key first. Then just run the importer. It's trivial to configure.
    - After: Set your API key, and then run the importer. [Author: list the importer settings that the reader must configure and where to set them.]
57. **Replace a pointer to the source with behavior (ENG-3)**
    - Before: See the code for the list of supported options.
    - After: The following options are supported: [Author: list each option with its type, default, and effect. The original refers readers to the source code.]
58. **Lead with the reader's goal, not the internals (ENG-3)**
    - Before: The SyncManager spawns a worker pool that polls an internal queue and reconciles state with the remote store under the hood.
    - After: Sync reconciles local state with the remote store. [Author: describe what the reader sees, how often sync runs, and how conflicts are resolved. Move the worker-pool details to an architecture topic if readers need them.]
59. **Expand commit-style notes (ENG-4)**
    - Before: Fixes bug in cfg parser w/ nested envs, crash on load.
    - After: Fixed a crash that occurred when the configuration parser loaded a file with nested environment sections. [Author: confirm that "envs" means environment sections.]
60. **Expand telegraphic notes (ENG-4)**
    - Before: cfg must exist b4 start. Else, error.
    - After: The configuration file must exist before you start the service. If it doesn't, the service returns an error. [Author: confirm that "cfg" is the configuration file and what the error is.]
61. **Replace a tautological description (ENG-5)**
    - Before: `timeout`: The timeout.
    - After: `timeout`: How long to wait for a response before the request fails. [Author: confirm the unit, default value, and valid range.]
62. **Replace a docstring-style description (ENG-5)**
    - Before: `RetryCount`: Gets or sets the retry count.
    - After: `RetryCount`: The number of retry attempts. [Author: state what is retried, the default, and the maximum.]
63. **Remove time-relative and roadmap wording (ENG-6)**
    - Before: Currently, the API only supports JSON. XML support is coming soon. The new v2 endpoint was recently added and replaces the legacy endpoint.
    - After: The API returns responses in JSON. The `v2` endpoint replaces the earlier endpoint. [Author: name the earlier endpoint and the version that introduced `v2`. Remove the XML statement unless the feature is announced.]
64. **Replace a time-stamped statement with version scope (ENG-6)**
    - Before: As of this writing, the latest version is 3.1.
    - After: This page describes version 3.1.
65. **Resolve empty sections and TODO markers (ENG-7)**
    - Before: Section "Authentication" contains only: TODO: document OAuth flow. Section "Rate limits" contains only: TBD.
    - After: Complete both sections from verified source material, or remove them from the published page. [Author: supply the OAuth flow and the rate limit details.]
66. **Resolve an inline TBD (ENG-7)**
    - Before: Supported formats: CSV, JSON, [TBD].
    - After: Supported formats: CSV and JSON. [Author: confirm whether other formats are supported.]
67. **Neutralize flippant tone (ENG-8)**
    - Before: Gotcha: this is a bit hacky, but it kinda works if you tweak some stuff in the config. Don't ask why!
    - After: This workaround isn't officially supported. [Author: name the settings to change, the expected result, and any risks.]
68. **Fill gaps in a procedure (ENG-9)**
    - Before: Install the deps, configure the service, and deploy. Should work on most machines.
    - After: Before you begin: [Author: list prerequisites, supported operating systems, and versions.] 1. Install the dependencies: [Author: command and expected output.] 2. Configure the service: [Author: file, settings, and values.] 3. Deploy the service: [Author: command and expected output.]
69. **Trim a raw dump (ENG-10)**
    - Before: You may see this error: (followed by a 40-line stack trace).
    - After: Quote only the one or two lines that identify the error, and add a sentence that states the cause and the fix. [Author: supply the cause and the fix.]
70. **Replace local paths and internal hosts (ENG-11)**
    - Before: Open /Users/alex/projects/acme/config.yaml and set host to db-prod-3.corp.acme.net.
    - After: Open the `config.yaml` file in your project directory, and set `host` to your database host name, for example `db.example.com`. [Author: if db-prod-3.corp.acme.net is a real internal host, confirm that it isn't exposed in published docs.]
71. **Flag and replace an apparent secret (ENG-11)**
    - Before: `export API_KEY=7f3a9c1e5b`
    - After: `export API_KEY=KEY_VALUE`. Replace `KEY_VALUE` with your API key. [Author: the original appears to contain a real key. Confirm, and rotate it if so.]
72. **Replace relative references (ENG-12)**
    - Before: Use the flags described above. As discussed in the PR, this behavior may change.
    - After: Use the flags described in [Command flags](#). [Author: state the current behavior, and remove the pull request reference.]

## Agent-generated documentation artifacts (AGT-1 to AGT-10)

73. **Remove chat opener and closer (AGT-1)**
    - Before: Great question! Here's how to configure the proxy: (steps). I hope this helps! Would you like me to add a troubleshooting section?
    - After: To configure the proxy, follow these steps: (steps).
74. **Remove an outer code fence and closing offer (AGT-1)**
    - Before: The whole document is wrapped in a code fence labeled markdown, followed by "Let me know if you want any changes."
    - After: Remove the fence and the closing offer, and deliver the Markdown as the document itself.
75. **Replace a status report with product behavior (AGT-2)**
    - Before: I've successfully implemented the retry logic and all tests pass. Now you can configure retries using the new `max_retries` option.
    - After: Set `max_retries` to control how many times the client retries a failed request. [Author: confirm the option name, default value, and valid range.]
76. **Remove process narration (AGT-2)**
    - Before: First, I analyzed the codebase to understand its structure. Then I created a configuration module.
    - After: Delete both sentences, and describe how the configuration module behaves for the reader. Move the work history to the pull request description.
77. **Remove emoji and checklists (AGT-3)**
    - Before: Heading: "Getting Started" with a rocket emoji. Bullets: a check mark and "Fast," a check mark and "Secure," a cross and "No config needed."
    - After: Heading: "Get started". Replace the bullets with factual statements. [Author: provide measurable details, or delete the list.]
78. **Remove boilerplate sections (AGT-4)**
    - Before: Sections: Overview, Key Features, Getting Started, Best Practices, Conclusion.
    - After: For a README, keep a one-sentence description, installation, a usage example, and links. Delete "Conclusion," and delete "Best Practices" unless it contains guidance specific to the product.
79. **Use sentence case in headings (AGT-4)**
    - Before: ## Getting Started With The Configuration Options
    - After: ## Configuration options
80. **Remove unverified flags and claims (AGT-5)**
    - Before: Run `example-cli deploy --fast --region auto --retry-all` to deploy in seconds. The tool is production-ready and has 100% test coverage.
    - After: Run `example-cli deploy`. [Author: verify that the `--fast`, `--region auto`, and `--retry-all` flags exist, and describe what each does. The claims "production-ready" and "100% test coverage" were removed because the source doesn't support them.]
81. **Remove an invented benchmark (AGT-5)**
    - Before: This approach improves throughput by 40% and is battle-tested in enterprise environments.
    - After: [Author: provide the benchmark, its conditions, and a source for the 40% figure, or delete the claim. Delete "battle-tested in enterprise environments" unless you can cite usage.]
82. **Remove a comment that restates code (AGT-6, when the task covers code comments)**
    - Before: `counter++;  // Increment the counter by one`
    - After: `counter++;`
83. **Replace a docstring that restates the name (AGT-6, when the task covers code comments)**
    - Before: `"""Gets the user."""`
    - After: `"""Returns the user with the given ID. Raises an error if no user has that ID."""` [Author: confirm the error behavior and the exception name.]
84. **Trim an exhaustive tree (AGT-7)**
    - Before: A README section that lists a 40-file directory tree.
    - After: List only the directories that readers need to open, such as `src/` for source code and `docs/` for documentation. [Author: confirm which directories to list.]
85. **Replace generic troubleshooting (AGT-7)**
    - Before: If it doesn't work, check your internet connection, restart your computer, and make sure everything is installed correctly.
    - After: If installation fails, [Author: add the specific error message, its cause, and the fix.] Delete advice that doesn't apply to this product.
86. **Merge duplicated sections (AGT-8)**
    - Before: The same installation steps appear in "Quick start," "Installation," and "Usage," with slightly different commands.
    - After: Keep one authoritative installation section, link to it from the other places, and use the same commands and terms everywhere.
87. **Remove hedges on deterministic behavior (AGT-9)**
    - Before: The function should return a list of users. It may throw an error if the ID is invalid.
    - After: The function returns a list of users. It throws an error if the ID is invalid. [Author: confirm the error type.]
88. **Replace a sample disclaimer (AGT-10)**
    - Before: // This is a simplified example. In a real application, you would add error handling. // Your code here
    - After: Complete the sample from the source, or state what it omits, such as "This sample omits error handling for brevity." Delete the "Your code here" line.

## End-to-end cases

89. **Rewrite an assistant's chat answer as reference text (A, C, D, L, AGT-1, AGT-9)**
    - Before: Handling rate limits well comes down to three things: respecting what the server tells you, retrying safely, and not hitting the limit in the first place.

      **Read the response headers.** Most APIs return `429 Too Many Requests` when you exceed the limit, often with a `Retry-After` header that tells you how long to wait. Some also send headers like `X-RateLimit-Remaining` so you can slow down before you hit the limit. Check your provider's docs for the exact names, since they vary.

      **Retry with exponential backoff and jitter.** If there's no `Retry-After`, wait 1 second, then 2, then 4, and so on, with some random jitter so that many clients don't retry at the same moment. Cap the number of retries and the maximum wait.

      **Throttle on the client side.** A token bucket or a simple queue that limits requests per second keeps you under the limit, which is better than relying on retries.

      **Only retry safe requests.** GET requests are generally safe to retry. For POST requests, use an idempotency key if the API supports one, or you might create duplicates.

      In practice, you'll want to combine these: throttle proactively, honor `Retry-After`, and fall back to backoff. Let me know which language you're using and I can show a concrete example.
    - After: Most APIs signal that a client exceeded a rate limit by returning HTTP `429 Too Many Requests`. Many responses also include a `Retry-After` header that states how long to wait, and some include headers that report the remaining quota, such as `X-RateLimit-Remaining`. Header names vary by provider.

      To handle rate limits, combine these techniques:

      1. Throttle requests on the client, for example with a token bucket or a queue that caps requests per second. This keeps the client under the limit, so it doesn't depend on retries.

      2. When the server returns `429`, wait for the time in the `Retry-After` header. If the header is missing, retry with exponential backoff, for example after 1, 2, and 4 seconds, and add random jitter so that many clients don't retry at the same moment. Cap the number of retries and the maximum wait.

      3. Retry only requests that are safe to repeat. GET requests are safe to retry. For POST requests, send an idempotency key if the API supports one. Without a key, a retry can create duplicate records.

      Open question for the user: header names vary by provider, so confirm `X-RateLimit-Remaining` for your API. The delays of 1, 2, and 4 seconds are examples. Standard facts such as `429` and `Retry-After` were kept without flags.
90. **Clean up engineer notes and report what was removed (ENG-1 to ENG-12)**
    - Before: `## Auth`

      Obviously u need a token. Grab it from the dashboard (ask Sam if you dont have access), then just export it as TOKEN. TODO: document refresh. Currently tokens last 1h but this will change soon. See auth.py for details.

      `## Run`

      Run `./start.sh`. It's a bit hacky but works on my machine. If it hangs, kill it and try again lol.
    - After: `## Authentication`

      Create an API token, and then set it as the `TOKEN` environment variable. Tokens expire after one hour. [Author: see open questions 1 to 3.]

      `## Run`

      Run `./start.sh` to start the service. [Author: see open questions 4 and 5.]

      Removed content: "ask Sam if you dont have access" (a person's name), "this will change soon" (an unannounced change), and "If it hangs, kill it and try again" (a workaround that needs a documented cause and fix).

      Open questions: (1) Where do readers create a token, and how do readers without access get it? (2) What command sets the variable in each supported shell? (3) How does a reader refresh a token, and what does "see auth.py" refer to? (4) Which operating systems does the script support, and what does it do? (5) What symptom, cause, and fix go with the process that stops responding?
91. **Return a minimal rewrite and questions for low-content text (patterns G, H, W)**
    - Before: Two days in Bengaluru. Two rooms. One conclusion: AI scales the standard. Humans set it.
    - After: I spent two days in Bengaluru, in two different rooms, and came away with one conclusion: AI can scale a standard, but people have to set it.

      Questions for the author: (1) What were the two rooms? (2) What did you see in each room that led to this conclusion? (3) What does "the standard" mean here, such as documentation quality or code review?

## Leave alone

92. **Do not edit protected content**
    - Before: Run `npm install --save-dev example-lint@3.2.1` and wait for the message "Added 14 packages."
    - After: No change. Do not edit commands, version numbers, or quoted output.
93. **Do not remove a distinctive voice or a useful hedge**
    - Before: This is the part that trips everyone up the first time: the token expires after 15 minutes, not 15 hours.
    - After: No change, unless the style guide for the document set disallows the informal tone. The sentence is specific, and the emphasis is useful.
94. **Do not over-edit a clean draft**
    - Before: To rotate a key, create a new key, update your application to use it, and then delete the old key.
    - After: No change. Return the text unchanged with a one-line note such as "No edits needed," and omit the edit summary.
95. **Do not remove a defined placeholder**
    - Before: Replace `PROJECT_ID` with the ID of your project.
    - After: No change. The placeholder is descriptive and explained.
96. **Do not remove a connective that carries logic**
    - Before: The build passes. However, the deploy step fails.
    - After: No change. "However" marks a contrast that the reader needs.
97. **Do not split a clear sentence**
    - Before: Set the timeout to 30 seconds so that the client doesn't wait indefinitely for a response.
    - After: No change. The sentence is 16 words and states one clear requirement.
98. **Do not count a command toward sentence length**
    - Before: Run `docker run --rm -it -v $(pwd):/app -p 8080:8080 example/image:1.2.3 --config /app/config.yaml` to start the service.
    - After: No change. The length comes from the command, which is protected content, and the surrounding sentence is short.
