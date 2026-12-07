# Style guide examples (50 examples)

Use these 50 before-and-after examples from the Google developer documentation style guide and referenced repositories to apply `google-dev-style-guide-grammar` consistently.

## Voice, person, and tense (1-10)

1. **Active voice over passive voice**
   - Before: `The service is queried, and an acknowledgment is sent.`
   - After: `Send a query to the service. The server sends an acknowledgment.`
2. **Active voice instead of passive `by` phrasing**
   - Before: `The service is queried by you, and an acknowledgment is sent by the server.`
   - After: `Send a query to the service. The server sends an acknowledgment.`
3. **De-emphasizing sensitive actors in passive voice**
   - Before: `You created over 50 conflicts in the file.`
   - After: `Over 50 conflicts were found in the file.`
4. **Second person (`you`) instead of first-person plural (`we`)**
   - Before: `The following sections describe how we can create a website.`
   - After: `The following sections describe how you can create a website.`
5. **Direct phrasing instead of `let's` and `our`**
   - Before: `Let's add a description to our table.`
   - After: `Consider adding a description to your table.`
6. **Second person (`you`/`your`) instead of `the user` and `their`**
   - Before: `This document shows the user how to develop an app for their organization.`
   - After: `This document shows you how to develop an app for your organization.`
7. **Present tense instead of future `will` for general behavior**
   - Before: `Send a query to the service. The server will send an acknowledgment.`
   - After: `Send a query to the service. The server sends an acknowledgment.`
8. **Future tense (`will`) for genuinely scheduled later events**
   - Before: `Add the filename to the backup list. The file is archived the next time the backup process runs.`
   - After: `Add the filename to the backup list. The file will be archived the next time the backup process runs.`
9. **Future tense (`will`) for asynchronous notifications**
   - Before: `A message is sent that notifies any Pub/Sub subscribers.`
   - After: `A message is sent that will notify any Pub/Sub subscribers.`
10. **Present conditional instead of hypothetical `would`**
    - Before: `You can send an unsubscribe message. The server would then remove you from the mailing list.`
    - After: `If you send an unsubscribe message, the server removes you from the mailing list.`

## Sentence structure, prepositions, and reference verbs (11-18)

11. **Condition before instruction**
    - Before: `Click Delete if you want to delete the entire document.`
    - After: `To delete the entire document, click **Delete**.`
12. **Circumstance before instruction**
    - Before: `Using custom domains might add noticeable latency to responses if your app is located in one of the following regions:`
    - After: `If your app is located in one of the following regions, using custom domains might add noticeable latency to responses:`
13. **Cross-reference ordering**
    - Before: `See [the other doc] for more information.`
    - After: `For more information, see [the other doc].`
14. **Preposition placement for readability**
    - Before: `For details, see the client library documentation for the language with which you're interacting.`
    - After: `For details, see the client library documentation for the language you're interacting with.`
15. **Avoid gerunds ("verbing") when clearer phrasing exists**
    - Before: `Configuring the VPC firewall rules is required before deploying the VM instance.`
    - After: `You must configure the VPC firewall rules before you deploy the VM instance.`
16. **Infinitive phrasing over gerund phrasing**
    - Before: `This guide describes setting up database replication.`
    - After: `This guide describes how to set up database replication.`
17. **Method reference description verb form**
    - Before: `tasks.insert: Create a new task on the specified task list.`
    - After: `tasks.insert: Creates a new task on the specified task list.`
18. **Imperative instructions after establishing reader context**
    - Before: `To hold the backup data, create a storage bucket. In the Google Cloud console, go to the Buckets page. Click Create bucket.`
    - After: `You can obtain the IP address for the appliance from your network administrator. Store the address in a variable for future use in the runbook.`

## Inclusive language and word choice (19-32)

19. **Gender-neutral time units (`person-hours` vs. `man-hours`)**
    - Before: `Equipment installation takes around 16 man-hours to complete.`
    - After: `Equipment installation takes around 16 person-hours to complete.`
20. **Gender-neutral humanity term (`humanity` vs. `mankind`)**
    - Before: `Build AI that benefits mankind.`
    - After: `Build AI that benefits humanity.`
21. **Avoid ableist idiom (`final check` vs. `sanity-check`)**
    - Before: `Before launch, give everything a final sanity-check.`
    - After: `Before launch, give everything a final check for completeness and clarity.`
22. **Avoid ableist adjective (`baffling` vs. `crazy`)**
    - Before: `There are some crazy outliers in the data.`
    - After: `There are some baffling outliers in the data.`
23. **Avoid ableist verb (`slows down` vs. `cripples`)**
    - Before: `It cripples the service, causing a poor user experience until the queue clears.`
    - After: `It slows down the service, causing a poor user experience until the queue clears.`
24. **Avoid `dummy variable` (`placeholder`)**
    - Before: `Replace the dummy variable in this example with the appropriate value.`
    - After: `Replace the placeholder in this example with the appropriate value.`
25. **Prefer `fence` over graphic `STONITH` metaphor**
    - Before: `This approach might require you to STONITH failed nodes.`
    - After: `This approach might require you to fence failed nodes.`
26. **Accurate connection behavior (`doesn't respond` vs. `hangs`)**
    - Before: `If the connection hangs, check for errors.`
    - After: `If the connection doesn't respond, check for errors.`
27. **Precise UI interaction (`point to` and `click` vs. `hover` and `hit`)**
    - Before: `Hover over File, and hit New.`
    - After: `Point to File, and then click New.`
28. **Objective wording instead of subjective effort/thoroughness**
    - Before: `Make sure that you carefully and thoroughly review all of the audit logs for potential security issues.`
    - After: `Review the audit logs for security issues. For example, ensure that the user accounts have multi-factor authentication enabled.`
29. **Objective verification instead of `properly`**
    - Before: `Ensure the daemon is properly installed and running.`
    - After: `To verify that the daemon is running, run systemctl status DAEMON_NAME and confirm that the output shows Active: active (running).`
30. **Remove subjective `simply` and `quickly`**
    - Before: `Simply open the configuration file to quickly add your custom key.`
    - After: `Open the configuration file and add your custom key.`
31. **Inclusive allowlist phrasing over `allowlist` as a verb**
    - Before: `You can allowlist a range of IP addresses by entering a CIDR block instead of a single address in the field.`
    - After: `You can allow requests from a range of IP addresses by entering a CIDR block instead of a single address in the field.`
32. **Write around non-inclusive code terms (`parent node` and `replica`)**
    - Before: `The configuration file creates a master cluster and a slave replica.`
    - After: `The configuration file helps you create a parent node (which is named master in the file). Start the replica by using the START SLAVE statement.`

## Translation, modifiers, helper words, and pronouns (33-42)

33. **Simpler verb (`uses` vs. `makes use of`)**
    - Before: `This document makes use of the following terms:`
    - After: `This document uses the following terms:`
34. **Avoid stacking more than two noun modifiers**
    - Before: `A hybrid cloud-native DevSecOps pipeline`
    - After: `A cloud-native DevSecOps pipeline in a hybrid environment`
35. **Place `only` immediately before what it modifies**
    - Before: `Only request one token.`
    - After: `Request only one token.`
36. **Repeat conditional helper words for clarity**
    - Before: `If the VM has started and you're able to connect...`
    - After: `If the VM has started and if you're able to connect...`
37. **Repeat nouns instead of stacking pronouns**
    - Before: `An egress rule whose action is allow, destination is 0.0.0.0/0, and priority is the lowest possible (65535).`
    - After: `An egress rule whose action is allow, whose destination is 0.0.0.0/0, and whose priority is the lowest possible (65535).`
38. **Include helper word `then` after a conditional clause**
    - Before: `If the attribute key is not found, the default value is returned.`
    - After: `If the attribute key is not found, then the default value is returned.`
39. **Include helper word `of` in dataset phrasing**
    - Before: `Identify all the datasets.`
    - After: `Identify all of the datasets.`
40. **Include helper word `then` between sequential actions**
    - Before: `Start the profiler, then run the app.`
    - After: `Start the profiler, and then run the app.`
41. **Include optional relative pronoun `that`**
    - Before: `You can programmatically update the rules you previously defined.`
    - After: `You can programmatically update the rules that you previously defined.`
42. **Clarify pronoun antecedent instead of ambiguous `it`**
    - Before: `If you use the term green beer in an ad, then make sure that it's targeted.`
    - After: `If you use the term green beer in an ad, then make sure that the ad is targeted.`

## Articles, pronouns, capitalization, possessives, and claims (43-50)

43. **Include article `a` in headings and titles**
    - Before: `Create VM instance`
    - After: `Create a VM instance`
44. **Follow demonstrative pronoun (`this`) with a noun**
    - Before: `Set this to true.`
    - After: `Set this value to true.`
45. **Distinguish restrictive `that` (no comma) from nonrestrictive `which` (comma)**
    - Before: `The echidna, which has a long snout, is furry.` (when specifying one echidna) / `The echidna that has a long snout is furry.` (when describing all echidnas)
    - After: `The echidna that has a long snout is furry.` (restrictive) / `The echidna, which has a long snout, is furry.` (nonrestrictive)
46. **Describe casing rules with examples instead of style names**
    - Before: `Enter the value for the attribute field in PascalCase.`
    - After: `Enter the value for the attribute field in the format where there are no spaces between words and the first letter of each word is capitalized—for example, AssertionAccount.`
47. **Avoid possessives on product names when describing performance**
    - Before: `You can use this template to monitor Google Search's performance.`
    - After: `You can use this template to monitor Google Search performance.`
48. **Avoid possessives directly on code items**
    - Before: `Compare the number to wordCount's return value.`
    - After: `Compare the number to the value returned by the wordCount method.`
49. **Avoid optional plurals in parentheses like `(s)`**
    - Before: `To find your API key(s), visit the Credentials page.`
    - After: `To find your API key, visit the Credentials page.`
50. **Avoid excessive claims and security guarantees**
    - Before: `Our product is faster than ExampleCorp's product. Our security product prevents account takeovers from phishing attacks.`
    - After: `Our product distributes datasets and computation in memory across a cluster, and therefore it can be faster for this scenario than ExampleCorporation's product. Using our security product is part of an overall strategy that helps prevent account takeovers from phishing attacks.`
