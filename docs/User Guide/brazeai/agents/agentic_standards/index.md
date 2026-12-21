# Agentic Standards

> Agentic Standards are rules and rulesets to enforce enterprise policies and guardrails on campaigns and Canvases in Braze. Operator can help you draft rules as you configure a standard. Before a campaign or Canvas launches, you can run an agentic evaluation against your standards to validate brand guidelines, organizational conventions, and technical requirements. For an introduction to Braze Agents, see [Braze Agents](https://www.braze.com/docs/user_guide/brazeai/agents).

Agentic Standards reduce manual oversight so every message Braze sends is accurate, compliant, and launch-ready.

## Plan tiers

Agentic Standards availability depends on your plan tier: free or paid.

| Feature | Free tier | Paid tier |
| --- | --- | --- |
| Build Campaign Standards and Canvas Standards | Available | Available |
| Evaluation runs per month per workspace | 25 | Unlimited |
| Monthly usage cap per company | Not applicable (run-count limit only) | High |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Agentic Standards plan tiers" }

On the Free tier, **Evaluation preview** (**Simulate response**) and launch-time **Run evaluation** or **Re-run evaluation** count toward the 25 runs. Each standard counts as a separate run, so if you select multiple standards and run them at the same time, each one counts toward the limit. For example, running three standards against a campaign uses three runs. Contact your Braze account representative to upgrade.

On the Paid tier, there is no monthly run-count limit. More intensive evaluations contribute more toward the monthly usage limit. To see how much of the limit each evaluation used, check the standard's [evaluation logs](#review-evaluation-logs). Most companies don't reach this cap. If you do, contact your customer success manager.

## How it works

Agentic Standards are available in two types: **Campaign Standards** and **Canvas Standards**. When you create a standard, you define specific rules grouped into "rulesets" that are evaluated before you launch.

You can choose from pre-built rulesets covering common marketing needs or create custom rules specific to your team. When configured, you can test a standard in the **Evaluation preview** pane against any existing campaign or Canvas in your workspace. The agentic evaluation provides a detailed report with categories of its findings.

### Content Blocks and Liquid

Before evaluation, Braze expands Content Blocks into their content. Each block's text is labeled with the block's name, and Agentic Standards also get a list of the blocks each field uses, including nested blocks and any block that failed to expand. This means rules can reference a block by name (for example, "the footer uses Legal_Disclaimer").

Liquid isn't rendered against a specific user. Agentic Standards evaluate the Liquid as written, and they check for syntax errors, unrecognized variables, and conditionals that have no `{% else %}` fallback. Connected Content isn't called to fill in content. Links and tracking rulesets still request each Connected Content URL to check that it responds. For details, see [Link checks](#link-checks).

### Canvas steps that don't send messages

Step rulesets can also evaluate [Decision Split](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/decision_split), [User Update](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/user_update), [Experiment Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/experiment_step), and [Context](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/context) steps. For each of these steps, Agentic Standards view the Canvas settings, whether the Canvas is live, the steps before it, and how each of its paths starts, up to the first Message step. Path previews include delays, Intelligent Timing, and each Message step's channel, and show when a path exits the Canvas. 

Agentic Standards also view the following details for each step:

- **Decision Split:** The split criteria, including the definitions of the segments they reference.
- **User Update:** The update payload and a reference for User Update payloads.
- **Experiment Paths:** The path distribution, control group, conversion tracking window, Randomized Paths setting, Winning Path settings, and experiment status.
- **Context:**
    - Each context variable's name, data type, and Liquid definition, in the order they're defined.
    - The Context steps before it on each path.
    - The later steps that use its variables.
    - The Canvas entry type and re-entry setting.

When evaluating a User Update or Context step, Agentic Standards also use a reference for Braze Liquid. This applies to both built-in and custom rulesets.

### Image sizes

Agentic Standards get each image's original size in pixels, as uploaded, so rules about image dimensions can pass or fail. For example, "Push images are 600 x 300&nbsp;px." For an animated GIF, the size is the frame size. For an SVG, it's the size the file declares. If an SVG declares no size, rules about its dimensions show on the **Warning** tab.

### Link checks

Links and tracking rulesets check that the links in a message work. During an evaluation, Braze sends a `GET` request to each static link and Connected Content URL in the message, without downloading the content of pages that load successfully. The ruleset gets each link's status code, redirects, and content type.

- Braze checks the status and redirects only, without reading the page. A rule that a link's destination matches the message is judged from the URL and where it redirects.
- Braze checks up to 50 links per evaluation run, shared across all the standards evaluated together, and requests each link once. It follows up to 3 redirects per link, and each request times out after 5&nbsp;seconds. Links past the limit are reported as unchecked.
- These links aren't checked: links built with Liquid, image and stylesheet URLs, webhook endpoints, app deep links, and private or internal addresses.
- Connected Content URLs are requested with `GET`, without the tag's method, headers, or credentials. If an endpoint answers with an authentication or method error, such as `401` or `405`, it's treated as reachable rather than broken.
- Some sites turn away automated requests, for example with a `403` or `429`, even when the page works in a browser. Rules about those links show on the **Warning** tab instead of failing.
- Braze requests every static link, so a static link that changes something when it's opened, such as a single-use coupon, is used by the check. Build these links with Liquid so they aren't requested.

Only Links and tracking rulesets get link check results. Put rules about working links in a Links and tracking ruleset, because other rulesets can't verify them.

## Create an Agentic Standard

Campaign Standards enforce rules on one-time and recurring campaigns. Canvas Standards enforce rules on multi-step customer journeys. Both types use the same Details and preview workflow, but Canvas Standards add a second rules step for per-step checks.

For each type, the **Create Agentic Standard** menu offers two starting points:

- **Create from Braze template:** Start with every pre-built ruleset for that type already added. You can edit or remove any of these rulesets and rules before you save.
- **Create from scratch:** Start with no rulesets. Add your own rulesets or generate them from a file.




### Step 1: Choose the standard type

To create your standard, go to **Agents** > **Agentic Standards**. Select **Create Agentic Standard**, then under **Campaign Standards**, select **Create from Braze template** or **Create from scratch**.

### Step 2: Set up details

Next, set up the details for your standard:

1. Enter a name and description to help your team understand its purpose.
2. (Optional) Add tags to filter your standard.
3. (Optional) Assign a team to scope which campaigns this standard applies to.

![A Campaign Standard "Abandoned Cart Campaign Standards" that defines the rules and rulesets for Abandoned Cart Campaigns in Braze.](https://www.braze.com/docs/assets/img/agentic_standards/campaign_standard_details.png?1b1d815008f5fafde8e98ea4d4523c0e){: style="max-width:80%;"}

### Step 3: Configure campaign rules

In the **Campaign Rules** step, define the rules that should be enforced as part of this standard. You can add up to 15 rulesets per standard, and up to 20 rules per ruleset.

If you started from the Braze template, a ruleset for each pre-built category is already added. Review each one, and edit or remove rules that don't fit your team.

You can build your rules by selecting either:

- **Generate from file:** Upload a PDF, TXT, Markdown, CSV, Word (DOCX), or Excel (XLSX) file containing your existing checklists or policies. Braze uses the Braze Auto model to convert the content into rules and rulesets that Agentic Standards can evaluate.
- **Add ruleset:** Build rules from scratch.

When you select **Add ruleset**, these categories appear:

- **Campaign setup:** Validates naming conventions, tags, and conversion tracking.
- **Audience and targeting:** Checks segments, exclusions, and audience size.
- **Content and copy:** Defines requirements for text quality, character limits, and message completeness.
- **Links and tracking:** Verifies URLs, CTAs, deep links, and UTM parameters, and checks that links work. For details, see [Link checks](#link-checks).
- **Personalization and dynamic content:** Defines checks for Liquid logic and fallback values.
- **Compliance and deliverability:** Defines requirements for legal obligations and sending safeguards.
- **Custom rules:** Select **Create custom ruleset** to define unique requirements that don't fit cleanly into any of the pre-configured categories.

**Tip:**


If you aren't sure how to phrase a rule, select **Generate with Operator** to have Operator help you draft specific logic based on your requirements.



![Four rules set up for the Audience and targeting category.](https://www.braze.com/docs/assets/img/agentic_standards/campaign_standard_instructions.png?e96a31c014ce39ed0f1dc03f4004662b){: style="max-width:80%;"}

### Step 4: Test your standard

Before using your standard for campaigns in Braze, use the **Evaluation preview** pane to simulate an agentic evaluation.

1. Choose an existing campaign from the dropdown menu to use as a test case.
2. Choose to test all rulesets or a specific one.
3. Select **Simulate response**.

Next, review the results. The evaluation runs against the campaign and displays results in the following categories:

- **Pass:** These rules were met successfully. For example, the evaluation can confirm that your naming conventions match expected patterns.
- **Warning:** These are non-critical issues that may require attention. For example, if you are testing an email ruleset against a webhook campaign, the agentic evaluation may issue a warning that sender names do not apply.
- **Fail:** These are critical issues that should be fixed before launch. Examples include scheduled dates that are in the past or missing required organizational tags.




### Step 1: Choose the standard type

To create your standard, go to **Agents** > **Agentic Standards**. Select **Create Agentic Standard**, then under **Canvas Standards**, select **Create from Braze template** or **Create from scratch**.

### Step 2: Set up details

Next, set up the details for your standard:

1. Enter a name and description to help your team understand its purpose.
2. (Optional) Add tags to filter your standard.
3. (Optional) Assign a team to scope which Canvases this standard applies to.

![A Canvas Standard that defines the rules and rulesets for reviewing abandoned cart Canvases in Braze.](https://www.braze.com/docs/assets/img/agentic_standards/canvas_standard_details.png?87cda6868c1420f6052714d1842301f6){: style="max-width:80%;"}

### Step 3: Configure Canvas configuration rules

In the **Canvas configuration** step, define rules that are evaluated once for the whole Canvas. You can add up to 15 rulesets per standard across both rules steps combined, and up to 20 rules per ruleset.

If you started from the Braze template, both rules steps include pre-built rulesets. This step includes the **Canvas setup**, **Canvas structure**, and **Audience and targeting** rulesets. The **Canvas steps** step includes pre-built rulesets for each step type in [Step 4](#step-4-configure-canvas-step-rules). Review each one, and edit or remove rules that don't apply to your team.

You can build your rules by selecting either:

- **Generate from file:** Upload a PDF, TXT, Markdown, CSV, Word (DOCX), or Excel (XLSX) file containing your existing checklists or policies. Braze uses the Braze Auto model to convert the content into rules and rulesets that Agentic Standards can evaluate.
- **Add ruleset:** Build rules from scratch.

When you select **Add ruleset**, these categories appear:

- **Canvas setup:** Validates naming conventions, tags, conversion events, entry schedule, and re-entry settings.
- **Canvas structure:** Validates flow connectivity, branching, delays, and exit criteria.
- **Audience and targeting:** Checks segments, exclusions, entry limits, and audience size.
- **Custom rules:** Select **Create custom ruleset** to define unique requirements that don't fit cleanly into any of the pre-configured categories.

![Four rules set up for the Canvas setup category.](https://www.braze.com/docs/assets/img/agentic_standards/canvas_standard_instructions.png?f84503bb63ee78740b5a41d724b7b528){: style="max-width:80%;"}

### Step 4: Configure Canvas step rules

In the **Canvas steps** step, define rules that are evaluated on individual steps in the journey. These rulesets run against every matching step in a Canvas. For example, Message-step rulesets run on each Message step, and context rulesets run on each Context step.

Select **Add ruleset** and choose a step type to see the following categories:

- **Message and Content Optimizer steps**
    - **Content and copy:** Defines requirements for text quality, character limits, and message completeness.
    - **Links and tracking:** Verifies URLs, CTAs, deep links, and UTM parameters, and checks that links work. For details, see [Link checks](#link-checks).
    - **Personalization and dynamic content:** Defines checks for Liquid logic and fallback values.
    - **Compliance and deliverability:** Defines requirements for legal obligations and sending safeguards.
- **Audience Paths**
    - **Path and priority:** Validates path labels, narrow-before-broad ordering, and intentional priority.
- **Decision Split**
    - **Split logic and routing:** Validates split criteria, "Yes" or "No" routing, channel fit, timing, and re-entry behavior.
- **User Update**
    - **Profile updates and data integrity:** Validates payload syntax, data types, Liquid fallbacks, subscription changes, and write safety.
- **Experiment Paths**
    - **Experiment design and Winning Path:** Validates distribution, control group, conversion window, re-entry randomization, and Winning Path settings.
- **Context**
    - **Variable definitions and data safety:** Checks data types, object and array construction, variable order, missing-data handling, Connected Content loading and failures, time zones, downstream use of each variable, and the 50 KB per-user limit.

You can also create custom rules for any of these step types. Custom rules can also check how Message steps link to each other, such as whether a step with push notifications opens the card that an earlier step sends. To check a single step of any of these types from the Canvas builder, see [Run an evaluation](#run-an-evaluation).

**Tip:**


If you aren't sure how to phrase a rule, select **Generate with Operator** to have Operator help you draft specific logic based on your requirements.



### Step 5: Test your standard

Before using your standard for Canvases in Braze, use the **Evaluation preview** pane to simulate an agentic evaluation.

1. Choose an existing Canvas from the dropdown menu to use as a test case.
2. Choose to test all rulesets or a specific one.
3. Select **Simulate response**.

Next, review the results. The evaluation runs against the Canvas and displays results in the following categories:

- **Pass:** These rules were met successfully. For example, the evaluation can confirm that your naming conventions match expected patterns.
- **Warning:** These are non-critical issues that may require attention. For example, if you are testing an email ruleset against a Canvas that contains only push notification message steps, the agentic evaluation may issue a warning that sender names do not apply.
- **Fail:** These are critical issues that should be fixed before launch. Examples include entry schedules that are in the past, missing required organizational tags, or exit criteria that are not configured.




## Use Agentic Standards

After you configure a Campaign Standard or Canvas Standard, you can use it to evaluate a campaign or Canvas during the final review process. This confirms your messaging meets all requirements before it is sent to your users or users enter the journey.

### Run an evaluation




To run an automated evaluation, go to the **Review Summary** step of your campaign creation workflow.

1. Go to the **Agentic Standards** section and select one or more standards from the dropdown menu. If you select multiple standards, they're all evaluated at the same time. On the Free tier, each standard counts as a separate run (see [Plan tiers](#plan-tiers)).
2. Select **Run evaluation**.

If you make changes to your campaign after running an initial evaluation, select **Re-run evaluation** to refresh the results.




To run an automated evaluation, go to the **Summary** step of your Canvas creation workflow.

1. Go to the **Agentic Standards** section and select one or more standards from the dropdown menu. If you select multiple standards, they're all evaluated at the same time. On the Free tier, each standard counts as a separate run (see [Plan tiers](#plan-tiers)).
2. Choose what to evaluate:
   - **Configuration only:** Evaluates Canvas-wide rulesets from the **Canvas configuration** step.
   - **Steps only:** Evaluates per-step rulesets from the **Canvas steps** step.
   - **Run evaluation:** Evaluates both configuration and steps.
3. Select **Run evaluation**.

If you make changes to your Canvas after running an initial evaluation, select **Re-run evaluation** to refresh the results.

You can also evaluate specific steps instead of the entire Canvas. Start a step-scoped run from the Canvas builder while editing a step, or select **Go to step** from the **Summary** step and then select **Re-run evaluation** for those steps. Full results appear on the **Summary** step.




### Build with BrazeAI Operator

When you ask BrazeAI Operator to build a campaign or Canvas, it follows the rules in the standards selected for it, so the first draft already meets them. Operator uses these standards, in order:

1. The standards you selected in the **Agentic Standards** section
2. The standards from the last evaluation
3. The standards recommended for the campaign or Canvas's tags
4. The only available standard, if there's just one

This applies to campaign types that have an **Agentic Standards** section on the **Review Summary** step, and to Canvases.

### Review evaluation results

After the evaluation is complete, a summary shows the findings in these categories: **Pass**, **Fail**, **Warning**, and **Ignored**.

If an evaluation fails due to a rate limiting error, select **Try again**.

The **Fail** tab lists rules that were not met. For each failure, the standard provides the:

- **Rule:** The specific criteria being checked, such as "Spelling & Grammar Check".
- **Reason:** An explanation of why the check failed. For example, the evaluation might identify that "personalized" was used instead of the Australian English spelling "personalised", or that a delay step is shorter than your team's minimum wait time.

The **Pass** tab lists all rules that were successfully followed. This confirms that checks like **Offensive Language Detection** or **Naming Convention Validation** have been cleared.

The **Warning** tab lists non-critical issues that may require attention. For example, if you're testing an email ruleset against a webhook campaign or a Canvas with only in-app message steps, the evaluation may yield a warning that sender names do not apply.

The **Ignored** tab lists issues you chose to skip for the current evaluation run.

The **Last run** indicator shows when a standard was last evaluated against your campaign or Canvas. It stays visible for 90 days after the most recent run, even if the campaign or Canvas is stopped or archived.

#### Results based on the agent's judgment

A result in any tab can show **Based on the agent's judgment** under its reason. The marker applies only to that rule, not the entire standard. It means the result reflects the agent's own assessment rather than a directly verifiable fact, such as a setting's value, a tag, or whether a link is present. For example, deciding whether copy is well-written, correctly spelled, clear, or on-brand is a judgment, even though the agent can read the copy.

When the agent assumes something that it didn't find stated in your campaign or Canvas, the marker is followed by a short note that explains what it assumed and why. For example: **Based on the agent's judgment: The campaign's name and copy suggest it is a Home campaign.**

If you want a rule to be checked against concrete facts instead, revise it to reference specific settings, tags, or content. For example, use "The email footer includes an unsubscribe link" instead of "The email makes it easy to opt out."

### Resolve or ignore issues

For every identified failure or warning, you can decide how to proceed before launching. Select **Resolve** next to an issue, then select from the following options:

- **Mark as fixed:** Select this after you have updated your campaign or Canvas configuration, journey structure, or copy based on the evaluation suggestion.
- **Ignore this issue:** Select this to skip the issue for this run only. This is useful for intentional deviations or edge cases where the evaluation suggestion may not apply.
- **Ask BrazeAI Operator:** Select this to fix the issue using Operator.

After all critical issues are resolved or ignored, you can proceed to launch your campaign or Canvas.

## Review evaluation logs

To review past evaluations of a standard, go to **Agents** > **Agentic Standards**, select the standard, then select the **Evaluation logs** tab. Each row is one evaluation run. Use the **Details** column to expand a run and see its individual rule evaluations, or to open the details for an evaluation. To export the logs, select **Export CSV**.

If a run evaluated a campaign or Canvas on a team you can't view, its row still appears, but its name, results, and notes show as "Hidden: this campaign or Canvas is on a team you can't view."

![The Evaluation logs tab for a Canvas Standard, showing the Date range, Outcome, and Filters controls and a table of evaluation runs with Timestamp, Source, Duration, Outcome, Limit used, Run by, and Details columns.](https://www.braze.com/docs/assets/img/agentic_standards/evaluation_logs.png?c3c173c61264d027ad3d1c0db489e34e)

### See who ran an evaluation

The **Run by** column shows the name of the Braze user who ran each evaluation, or their email address if no name is on file. Rule evaluations inside a run were run by the same user, so their rows leave this column blank. Evaluations that weren't run by a user show **N/A**. The CSV export also includes a **Run by** column.

To show only evaluations run by a specific user, select **Filters**, then choose the user under **Run by**. Users who ran the standard in the selected date range are listed first. Other users in your company are listed but can't be selected.

### Usage per evaluation

On the Free tier, evaluation logs don't show usage because your limit is the number of evaluation runs per month rather than usage.

On the Paid tier, the **Limit used** column shows the percentage of your company's monthly usage limit that each run and rule evaluation used, such as "0.2%". A share too small to show at two decimal places appears as "< 0.01%". Use this column to spot evaluations that use more of your limit than you expect, such as runs of standards with many rulesets.

- **Cached** means the result was reused from an earlier, identical evaluation and didn't count toward your limit.
- The same percentage appears as **Limit used** in the details panel and as **Limit used (%)** in the CSV export.

For details, see [Plan tiers](#plan-tiers).

## Limitations

Agentic Standards evaluate the configuration and content of your campaign or Canvas as they're saved in Braze. Agentic Standards don't send messages, render them for individual users, or read external pages. 

Keep the following limitations in mind when you write rules, and keep your existing manual checks for these areas.

- **No test sends or per-user previews:** Agentic Standards can't send test messages, preview a message as a specific user, or render previews for many users at once. Rules that depend on what a particular user receives aren't supported. Use [test sends](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages) and previews for those checks.
- **Liquid and Connected Content aren't rendered:** Agentic Standards evaluate Liquid as it's written, not as it renders for a user, and they don't use Connected Content responses. For details, see [Content Blocks and Liquid](#content-blocks-and-liquid).
- **Link checks don't read pages:** Links and tracking rulesets can detect broken links, such as links that return a `404` error. They judge whether a destination matches the message from its URL and redirects only, without reading the page. Links built with Liquid aren't checked. For details, see [Link checks](#link-checks).
- **No user or segment lookups:** Agentic Standards can't look up individual user profiles or check whether a specific user is in a segment. They can only evaluate the targeting settings on the campaign or Canvas itself.
- **Canvas step coverage:** Step rulesets run only on Message, Content Optimizer, Audience Paths, Decision Split, User Update, Experiment Paths, and Context steps. Other step types can't be evaluated.
- **Image limit:** Agentic Standards can see the contents of up to 32 unique images per campaign, or per Message step in a Canvas. An image used in more than one variant counts once. This includes images added by Content Blocks and the email footer, with footer images counted last. Because there's also a total size budget, a campaign or Canvas with many large images may have fewer images checked. Images whose URL is built with Liquid aren't checked. Rules about how an image looks apply only to the images within this limit.
- **Very large messages:** If a multivariate campaign has more content than Agentic Standards can evaluate at once, Braze evaluates each variant separately and combines the results into one result per rule. The most severe result wins (**Fail**, then **Warning**, then **Pass**), and the reason names each variant that got that result. If a single variant or Canvas message step is still too large, its content is shortened before evaluation. The results then show a warning, and rules may have been checked against incomplete content.

## Best practices

- **Start with templates:** Use the pre-built rulesets for setup and links and tracking first, as these cover the most common manual errors and give the agentic evaluation the right context.
- **Be specific:** When writing custom rules, provide clear examples of what "correct" looks like. For example, instead of writing "Check the naming convention," try "The campaign or Canvas name starts with the current year (for example, 2026_)."
- **Test with known outcomes:** In **Evaluation preview**, test against a campaign or Canvas that should pass all rules and one that should fail specific rules. This confirms your rules are evaluated accurately before you rely on them at launch.
- **Iterate often:** As your brand guidelines or internal processes change, update your Campaign Standard and Canvas Standard rulesets to keep your automated checks relevant.
