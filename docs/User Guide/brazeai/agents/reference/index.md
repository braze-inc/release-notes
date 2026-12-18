# Reference for agents

> As you create custom agents, refer to this article for more information on key settings, such as instructions and output schemas. For step-by-step setup, see [Create custom agents](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents). For an introduction, see [Braze Agents](https://www.braze.com/docs/user_guide/brazeai/agents) and [Frequently asked questions](https://www.braze.com/docs/user_guide/brazeai/agents/faq).

## Models

When you set up an agent, you can choose the model it uses to generate responses. You have two options: using a Braze-powered model or bringing your own API key.

**Important:**


The Braze-powered **Auto** model is tuned to handle tasks such as searching knowledge sources and checking segment membership. If you bring your own model, test these tasks specifically. Lower-cost models at low thinking levels may skip tool calls or answer before retrieving data. You may need to adjust your [instructions](#writing-instructions) to give different levels of detail or step-by-step thinking to models with different speeds and capabilities.



### Option 1: Use a Braze-powered model

This is the simplest option, with no extra setup required. Braze provides access to large language models (LLMs) directly. To use this option, select **Auto**, which uses Gemini models.

### Option 2: Bring your own API key

With this option, you can connect your Braze account with providers like OpenAI, Anthropic, or Google Gemini. For the full list of supported providers, see [AI model providers](https://www.braze.com/docs/partners/ai_model_providers). If you bring your own API key from an LLM provider, token costs are billed directly through your provider, not through Braze.

We recommend routinely testing the most recent models, as legacy models may be discontinued or deprecated after a few months. Make sure you have sufficient credits with your provider to run your agents at scale. You can also sign up for Agent Console notifications in [Notification Preferences](https://www.braze.com/docs/user_guide/administer/global/admin_settings/notification_preferences) to be alerted when Braze detects a model is no longer available or encounters billing issues with your LLM provider.

To set this up:

1. Go to **Partner Integrations** > **Technology Partners** and find your provider.
2. Enter your API key from the provider.
3. Select **Save**.

Then, you can return to your agent and select your model.

When you use a Braze-provided LLM, the providers of such a model will be acting as Braze Sub-processors, subject to the terms of the Data Processing Addendum (DPA) between you and Braze. If you choose to bring your own API key, the provider of your LLM subscription is considered a Third Party Provider under the contract between you and Braze.

#### Thinking levels

Some LLM providers may allow you to adjust a selected model's thinking level. Thinking levels define the range of thought the model uses before answering—from quick, direct responses to longer chains of reasoning. This affects response quality, latency, and token usage.

| Level | When to use |
|-------|-------------|
| **Minimal** or **None** | Simple, single-step tasks that don't use knowledge sources or other tools (such as straightforward classification or rewriting). Fastest responses and lowest cost. **None** turns thinking off entirely. |
| **Low** | Tasks that benefit from a bit more reasoning but don't need deep analysis. |
| **Medium** | Multi-step or nuanced tasks (such as analyzing several inputs to recommend an action). |
| **High** | Complex reasoning or edge cases. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Thinking levels" }

Available levels vary by model. Some models offer **None** in place of **Minimal**, and not every model offers **High**.

We recommend starting with **Minimal** (or **None**) and testing your agent's responses. If your agent uses knowledge sources, start with **Low**. At the lowest level, some models answer without running the search. If the agent struggles to provide accurate answers, move up one level at a time. In rare cases, a **High** thinking level may be needed, although using this level can result in high token costs and longer response times or higher risk of [timeout errors](https://www.braze.com/docs/user_guide/brazeai/agents/faq#what-might-cause-a-custom-agent-to-frequently-time-out). If your agent struggles to balance multi-step reasoning with reasonable response times, consider breaking your use case apart into more than one agent that can work together in a Canvas or catalog.

Braze uses the same IP ranges for outbound LLM calls as for Connected Content. The ranges are listed in the [Connected Content IP allowlist](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call#connected-content-ip-allowlisting). If your provider supports IP allowlisting, you can restrict the key to those ranges so only Braze can use it.

**Important:**


When you use a Braze-provided LLM, the providers of such a model will be acting as Braze Sub-processors, subject to the terms of the Data Processing Addendum (DPA) between you and Braze. If you choose to bring your own API key, the provider of your LLM subscription is considered a Third Party Provider under the contract between you and Braze.



#### Determine which model to use

Each LLM provider has a slightly different mix of model capabilities, costs, and thinking levels. Here are some general guidelines and best practices:

- For cost efficiency, prioritize testing lower token cost models over higher cost models. Adjust to higher cost models only if lower cost models are struggling with the use case or generate inconsistent or inaccurate outputs.
- For speed and performance efficiency, prioritize testing lower model thinking levels over higher thinking levels. Adjust to higher thinking level models only if lower thinking levels are struggling with the use case or generating inconsistent or inaccurate outputs.
- If lower cost models or model thinking levels are struggling with the use case or generating inconsistent or inaccurate outputs, consider adjusting to higher cost models or thinking level models.
- During testing, make sure to balance the reliability and accuracy with token usage and invocation duration.
- Each use case may have a different optimal model and thinking level. We recommend thoroughly testing to check for consistent quality without timeouts.

### Invocation flow controls

The following invocation flow controls apply per workspace:

- **Braze-powered model:** 10,000 invocations per minute
- **Bringing your own API key:** 10,000 invocations per minute

When many users enter an Agent step at once, Braze queues invocations according to these limits, so processing may take longer during high-volume sends.

### Daily invocation and credit limits

Each agent has a daily invocation limit of 250,000 by default, up to 10,000,000 per day. If you're interested in increasing the limit higher than 10,000,000, contact your customer success manager. Every invocation counts toward this limit, including Agent Console previews and Test Canvas runs that use **Simulate response**.

In Agent Console, the **Daily action credit cost limit** estimates the maximum credits an agent can consume per day. Braze multiplies your workspace's per-invocation credit ratio for the selected model by the daily invocation limit.

### When credits are consumed {#when-credits-are-consumed}

Braze charges credits only for invocations that complete processing. Credits are not consumed when an invocation fails because of:

- A [rate limit error](#rate-limit-errors) from the LLM provider (including retries that eventually fail)
- The selected model being unavailable
- The agent reaching its daily invocation limit

Credits are consumed when an invocation times out, even though the agent does not return a usable output.

### Monitor credit usage

Go to **Settings** > **Billing** > **Credits Usage** > **Agent Console** to see credit consumption, invocation counts, and per-agent credit ratios. 

To track your contract's included invocations, check the **Free invocation allotment** meter on the **Agents** page. It shows how many free invocations have been used, your total allotment, and when it resets. Everyone on your contract shares the allotment across all companies and workspaces, so the count can include invocations run by other teams. When the allotment runs out, agent invocations use credits until it resets.

Credit ratios come from your contract and appear on the [Credits Usage](https://www.braze.com/docs/user_guide/administer/global/billing/credits_usage) dashboard (**Credit Ratios** tab and **Agent Console** tab). The estimate updates when you change the model or invocation limit.

To manage spend, lower the daily invocation limit. For [bring-your-own (BYO)](#option-2-bring-your-own-api-key) models, you can also choose a lower-cost model or reduce the [thinking level](#thinking-levels) to lower provider token costs. Braze Auto does not support adjusting the thinking level. 

### Rate limit errors

If the LLM provider returns a rate limit error during a Canvas Step Agent or Catalog Agent invocation, Braze continuously retries the request using exponential backoff until the call succeeds or Braze determines it cannot be completed.

When Canvas or catalog retries are exhausted, the **Logs** details panel shows **Error** and the provider message (such as `Rate limit exceeded`) in **Output**. Retries are visible in logs, including the very first invocation regardless of its eventual success or failure. For a given user, if it takes four retries to finally get a success, you can search the user ID and see all five (original plus four retries) in the **Logs**, and the original plus the first three retries will show **Error** with `Rate limit exceeded`.

Rate limit errors do not consume Braze credits, including failed retries shown in **Logs**.

![Agent Console log details showing a rate limit exceeded error in the Output field.](https://www.braze.com/docs/assets/img/ai_agent/rate_limit_error_log.png?46883a9afb3b7c2e5914a0eca5380100){: width="512" height="465" style="max-width:75%;height:auto;"}

## Writing instructions

Instructions are the rules or guidelines you give the agent (system prompt). They define how the agent should behave each time it runs. System instructions can be up to 25 KB.

If you built your agent with [BrazeAI Operator](https://www.braze.com/docs/user_guide/brazeai/operator) using a [starting template](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#agent-templates-built-with-operator), review the pre-filled instructions and edit as needed.

Here are some general best practices to get you started with prompting:

1. Start with the end in mind. State the goal first.
2. Give the model a role or persona ("You are a ...").
3. Set clear context and constraints (audience, length, tone, format).
4. Ask for structure ("Return JSON/bullet list/table...").
5. Show, don't tell. Include a few high-quality examples.
6. Break complex tasks into ordered steps ("Step 1... Step 2...").
7. Encourage reasoning ("Think through the steps internally, then provide a concise final answer," or "briefly explain your decision").
8. Pilot, inspect, and iterate. Small tweaks can lead to big quality gains.
9. Handle edge cases with positive, explicit rules, and add refusal instructions where needed.
10. Measure and document what works internally for reuse and scaling.

Write positive, explicit instructions whenever possible. Tell the agent what to do, and state any restrictions in concrete terms. If an agent ignores your rules, see [Why did my agent not follow my instructions or rules?](https://www.braze.com/docs/user_guide/brazeai/agents/faq#agent-not-following-instructions).

### Formatting instructions with Markdown

Instructions support Markdown formatting, including headings, bulleted and numbered lists, bold text, links, and tables. Use headings such as `# Role`, `## Goal`, and `## Rules` to break long instructions into sections that are easier for you and your team to scan. Formatting only changes how instructions display in Braze. The agent always receives the original text you write.

- In the **Instructions** step, select **Preview** to see your instructions as formatted text, and **Edit** to return to the editor.
- On the agent's view page, instructions display with their Markdown formatting.
- Links in formatted instructions open in a new tab.
- Raw HTML or XML-style tags (such as `<role>`) display as plain text in the preview. The agent still receives them as written.

![Instructions on an agent's view page, formatted with Markdown headings for Role and Inputs and goal, paragraphs, and a bulleted list of user-specific inputs.](https://www.braze.com/docs/assets/img/ai_agent/instructions_markdown_view.png?ea4a6ef0d9a0487bf1a19a76c791717b){: width="1500" height="268"}

### Examples {#examples}

For starting configurations in Agent Console, see [Agent templates built with Operator](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#agent-templates-built-with-operator).

For full instruction examples you can copy or adapt, see the [use case library for Braze Agents](https://www.braze.com/docs/user_guide/brazeai/agents/examples).

| Example | Category | Agent type | What it does |
| --- | --- | --- | --- |
| [Write personalized messaging based on a user's context](https://www.braze.com/docs/user_guide/brazeai/agents/examples#write-personalized-messaging-based-on-a-users-context) | Content generation | Canvas Step Agent | Generates coordinated email subject/preheader and push title/body for users who searched but didn't book. |
| [Analyze user feedback to determine next steps](https://www.braze.com/docs/user_guide/brazeai/agents/examples#analyze-user-feedback-to-determine-next-steps) | Data standardization | Canvas Step Agent | Classifies post-trip survey sentiment and topic, then recommends a CRM next step. |
| [Categorize users into interest buckets from existing attributes](https://www.braze.com/docs/user_guide/brazeai/agents/examples#categorize-users-into-interest-buckets-from-existing-attributes) | Affinity agent | Canvas Step Agent | Classifies users into interest buckets from attributes and high-intent signals, then recommends the best next experience or item. |
| [Route users to the most relevant Canvas path from recent behavior](https://www.braze.com/docs/user_guide/brazeai/agents/examples#route-users-to-the-most-relevant-canvas-path-from-recent-behavior) | Affinity agent | Canvas Step Agent | Infers motivation from recent behavior and returns the best route key for the user's next Canvas step. |
| [Assign users to interest categories from real-time high-intent actions](https://www.braze.com/docs/user_guide/brazeai/agents/examples#assign-users-to-interest-categories-from-real-time-high-intent-actions) | Affinity agent | Canvas Step Agent | Assigns interest categories from high-intent actions and recommends the best next experience or item. |
| [Classify inbound messages for opt-out intent](https://www.braze.com/docs/user_guide/brazeai/agents/examples#classify-inbound-messages-for-opt-out-intent) | Classification and routing | Canvas Step Agent | Returns a strict boolean indicating whether a message is an opt-out request. |
| [Standardize inbound messages into structured data for automation](https://www.braze.com/docs/user_guide/brazeai/agents/examples#standardize-inbound-messages-into-structured-data-for-automation) | Data standardization | Canvas Step Agent | Normalizes inbound SMS or chat into structured intent, entities, and compliance flags for downstream automation. |
| [Write high-converting descriptions that align with brand guidelines](https://www.braze.com/docs/user_guide/brazeai/agents/examples#write-high-converting-descriptions-that-align-with-brand-guidelines) | Content generation | Catalog Agent | Generates short, on-brand descriptions for each catalog row. |
| [Provide translations based on language used by region](https://www.braze.com/docs/user_guide/brazeai/agents/examples#provide-translations-based-on-language-used-by-region) | Catalog enrichment | Catalog Agent | Localizes UI and marketing strings per locale and character limit. |
| [Enrich catalog items with descriptions, categories, and tags](https://www.braze.com/docs/user_guide/brazeai/agents/examples#enrich-catalog-items-with-descriptions-categories-and-tags) | Catalog enrichment | Catalog Agent | Generates enhanced descriptions, categories, and tags from existing catalog item data. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Summary of examples" }

### Using Liquid

Including [Liquid](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid) in your agent's instructions can add an extra layer of personalization in its response. You can specify the exact Liquid variable the agent gets and can include it in the context of your prompt. For example, instead of explicitly writing "first name", you can use the Liquid snippet `{{${first_name}}}`:


```
Tell a one-paragraph short story about this user, integrating their {{${first_name}}}, {{${last_name}}}, and {{${city}}}. Also integrate any context you receive about how they are currently thinking, feeling, or doing. For example, you may receive {{context.${current_emotion}}}, which is the user's current emotion. You should work that into the story.
```


On the agent's **Logs** tab, you can review the details for the agent's input and output to understand what value is rendered from the Liquid.

### What data agents receive {#what-data-agents-receive}

Agent context is not open-ended conversational memory. Unlike a chat assistant, an agent only sees the data you explicitly pass in at invocation time—it does not browse user profiles, infer missing fields, or tell you when required information is absent.

Design each agent as a deliberate input-to-output pipeline. Wire every data point the agent needs using one or more of the following:

1. **Liquid in instructions:** Template user attributes (`{{${first_name}}}`) and [Canvas context variables](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables) (`{{context.${variable_name}}}`) directly in the agent prompt.
2. **+ Agent context:** Select [knowledge sources](https://www.braze.com/docs/user_guide/brazeai/agents/knowledge_sources), segment membership, brand guidelines, **All Canvas Context**, or user interaction data in Agent Console.
3. [Context steps](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/context): Set or update `context.*` variables upstream in the Canvas before an Agent step runs.
4. **Additional context on the Agent step:** Pass any additional Liquid-templated values not already specified using the other methods to the agent at send time from the step configuration.

Make sure to either Liquid template these context variables in the agent instructions, attach [context files](#context-files) the agent should consult, or select **Add All Canvas Context**. If a value is not passed through one of these channels, the agent does not receive it. List required inputs in your instructions or in [use case prerequisites](https://www.braze.com/docs/user_guide/brazeai/agents/examples), and verify inputs on the agent's **Logs** tab after testing.

![The details for an agent that has Liquid in its instructions.](https://www.braze.com/docs/assets/img/ai_agent/using_liquid_example.png?7f3f7b313686fe11fcd0cf8d860600d5){: width="710" height="946" style="max-width:50%;height:auto;"}

For Catalog Agents, use **Fields** in the **Output** section rather than JSON schema; you can still write instructions that ask the model for key-value output matching those field names.

For more details on prompting best practices, refer to guides from the following model providers:

- [OpenAI](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)
- [Anthropic](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Gemini](https://support.google.com/a/users/answer/14200040?hl=en)

## Outputs

If you built your agent with [BrazeAI Operator](https://www.braze.com/docs/user_guide/brazeai/operator) using a [starting template](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#agent-templates-built-with-operator), review the pre-filled output schema and edit as needed.

### Basic schemas

Basic schemas are a simple output that an agent returns. This can be a string, a number, a boolean, an array of strings, or an array of numbers.

For example, if you want to collect user sentiment scores from a simple feedback survey to determine how satisfied your customers are after receiving a product, you can select **Number** as a basic schema to structure the output format.

**Important:**


Arrays are only available for Canvas Step Agents, not Catalog Agents.



![Agent Console with number selected as a basic schema.](https://www.braze.com/docs/assets/img/ai_agent/basic_schema.png?35a2c3c0243513030e03601950791fd6){: width="819" height="330" style="max-width:85%;height:auto;"}

### Advanced schemas

Advanced schema options include manually structuring fields or using JSON.

- **Fields:** A no-code way to enforce an agent output that you can use consistently.
- **JSON:** A code approach to creating a precise output format, where you can nest variables and objects within the JSON schema. Only available for Canvas Step Agents, not Catalog Agents.

We recommend using advanced schemas when you want the agent to return a data structure with multiple values defined in a structured manner, rather than a single-value output. This allows the output to be better formatted as a consistent context variable.

### Fallback output

Fallback values are available for Canvas Step Agents only. In the **Output** section of Agent Console for a Canvas Step Agent, you can define values that Braze uses when an invocation fails.

For **JSON** schemas, Braze reads the schema and generates an input field for each property so you can set a fallback value per key. For **Fields** schemas, you enter a fallback value for each field. For basic schemas, you enter a single fallback value. Canvas Step Agents support Liquid in fallback values.

For setup steps, see [Configure fallback values](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#configure-fallback-values). For runtime behavior in Canvas, see [Error handling and fallback behavior](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#fallback-behavior).

For example, you may use an output format within an agent that is intended to create a sample travel itinerary for a user based on a form they submitted. The output format allows you to define that every agent response should come back with values for `tripStartDate`, `tripEndDate`, and `destination` values. Each of these values can be extracted from context variables and placed in a Message step for personalization using Liquid.




If you want to format responses to a simple feedback survey to determine how likely respondents are to recommend your restaurant's newest ice cream flavor, you can set up the following fields to structure the output format:

| Field name | Value |
| --- | --- |
| **likelihood_score** | Number |
| **explanation** | String |
| **confidence_score** | Number |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Advanced schemas" }

![Agent Console showing three output fields for likelihood score, explanation, and confidence score.](https://www.braze.com/docs/assets/img/ai_agent/output_format_fields.png?2b47a397d346fe87faad4d35a40f11b4){: width="1502" height="1000" style="max-width:85%;height:auto;"}




If you want to collect user feedback for their most recent dining experience at your restaurant chain, you can select **JSON Schema** as the output format and insert the following JSON to return a data object that includes a sentiment variable and reasoning variable.

```json
{
  "type": "object",
  "properties": {
    "sentiment": {
      "type": "string"
    },
    "reasoning": {
      "type": "string"
    }
  },
  "required": [
    "sentiment",
    "reasoning"
  ]
}
```




## Catalog context and fields {#catalogs-and-fields}

To give a Canvas Step Agent access to catalog data, create a [knowledge source](https://www.braze.com/docs/user_guide/brazeai/agents/knowledge_sources) from the catalog and add it as **+ Agent context**. The agent queries the knowledge source to retrieve matching rows and sends only the relevant catalog data to the LLM, which minimizes token use and improves retrieval accuracy. You can't attach the catalog directly as agent context. Agents configured with the legacy **Add catalog fields** option before knowledge sources were available can continue using that context until you migrate them.

![A knowledge source "nyc_restaurants" that references the catalog "nyc_restaurants".](https://www.braze.com/docs/assets/img/ai_agent/knowledge_source_example2.png?cc739bb9fe00c6915ec6773f51215842){: width="676" height="675" style="max-width:75%;height:auto;"}

When you deploy a Catalog Agent to a catalog field, enable the required-input control and choose which selected columns are required to run before the agent invokes. The agent skips a row only when one of those required columns is blank or missing—for example, a `gender` field that has not been filled in yet. Selected columns start as required by default, but you can remove columns that may be empty without blocking the run. This prevents wasted tokens on incomplete data.

Catalog Agents also respect column order when input fields depend on each other. If column D should be generated from columns B and C, the agent does not run on column D until B and C contain values for that row.

For deployment scenarios and examples, see [Use Catalog Agents](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#use-catalog-agents) and [Catalog Agent best practices](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#catalog-agent-best-practices).

## Segment membership context

You can select up to five segments for the agent to cross-reference each user's segment membership against when the agent is used in a Canvas. Let's say your agent has segment membership selected for a "Loyalty Users" segment, and the agent is used in a Canvas. When users enter an Agent step, the agent can cross-reference if each user is a member of each segment you specified in the agent console, and use each user's membership (or non-membership) as context for the LLM.

![The "Loyalty Users" segment selected for agent membership access.](https://www.braze.com/docs/assets/img/ai_agent/segment_membership_context.png?7ca4cc3418fc85c55cc6fcf939e4132c){: width="706" height="216" style="max-width:75%;height:auto;"}

## Brand guidelines

You can select [brand guidelines](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/brand_guidelines) for your agent to adhere to in its responses. For example, if you want your agent to generate SMS copy to encourage users to sign up for a gym membership, you can use this field to reference your predefined bold, motivational guideline.

## Context files {#context-files}

Upload reference documents so an agent can consult static material on every invocation—for example, a tone guide, policy document, or product specification. Context files are available for Canvas Step Agents and Catalog Agents.

To attach files:

1. In the **Instructions** step, select **+ Agent context** > **Upload files**.
2. Add one or more files. Supported types are PDF, TXT, MD, and CSV.
3. Save the agent. Files upload when you save. They remain staged in the browser and are included when you preview the agent.

You can attach up to 10 files per agent. All attached files together can total up to 15 MB. When you attach context files, tell the agent in your instructions how to use them. For example, you can include: "Follow the tone and terminology in the attached style guide." An empty **Files** section counts toward the **needs setup** warning until you attach at least one file.

Braze sends attached files with every agent invocation, including Agent Console previews. Because files are included on each run, larger attachments can increase token use and latency.

Context files differ from [brand guidelines](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/brand_guidelines): brand guidelines are synthesized workspace settings, while context files are documents you upload directly to a single agent. For setup steps, see [Add context](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#add-resources).

### Examples

Use context files for reference material that's too long to keep in your instructions. Each agent stores its own copy of a file, so when the source changes, upload the new version to every agent that uses it. Consider the following examples:

- **Use your industry's terminology:** A collectibles brand attaches a glossary of hobby terms to its reactivation copywriting agents. The instructions tell each agent to use the glossary's terms and not invent new ones.
- **Recommend only from a list you approve:** A streaming service attaches a CSV of its top shows to a Catalog Agent. For each show in the catalog, the agent picks three similar titles from the file and copies their IDs exactly, so every recommendation is a real title.
- **Use internal material as background:** A digital health company attaches its retention strategy and past marketing copy to a re-engagement agent. The instructions tell the agent to use the files only to shape tone and angle, and to never mention them in its output.

## User-specific interaction history {#user-history}

A user's interaction data includes their recently received campaign and Canvas messages by channel, the contents of each message, and whether the user interacted with each message. You can include this as user-specific context for an agent to reference when it's invoked for a user in Canvas. User-specific interaction history can help influence an agent to write copy that resonates with each user when its job is to write personalized message copy.

## Version history {#version-history}

Agent Console records a new version each time you save agent changes. The **Version history** tab lists every saved version and the edits between saves.

1. Open the agent in Agent Console.
2. Select the **Version history** tab.
3. Select a version to review its configuration.

To inspect what changed in a version, select **View**. Braze displays a code-style inline diff that highlights additions and deletions. Deleted content appears with red strikethrough styling. When you add or remove [context files](#context-files), the diff lists the attached file names.

![Agent Console version history with the Differences from previous version panel open, showing inline additions in green and deletions in red for agent instructions.](https://www.braze.com/docs/assets/img/ai_agent/instruction_differences.png?5e1f444f71a3844cf3f6fef2f9db6d94){: width="1024" height="602" style="max-width:75%;height:auto;"}

If you need to restore instructions from a previous version, open **View** for that version, copy the instruction text, and paste it into your current **Instructions** field.

**Tip:**


In the inline diff view, press <kbd>⌘</kbd> + <kbd>A</kbd> (macOS) or <kbd>Ctrl</kbd> + <kbd>A</kbd> (Windows) to select all instructions without the red deletion markup, so you can copy and restore the clean text.



## Duplicate agents

Duplicate an agent to test improvements or iterations side by side against the original. Use [version history](#version-history) to review or restore earlier configurations. To duplicate an agent:

1. Hover over the agent's row and select the <i class="fas fa-ellipsis-vertical"></i> menu.
2. Select **Duplicate**.

## Copy agents to another workspace {#copy-to-workspace}

Copy a Canvas Step Agent, Catalog Agent, or Agentic Standard to another workspace in your company to reuse its setup without rebuilding it. Braze saves the copy as a draft named "Copy of" followed by the original name. To copy an agent:

1. Hover over the agent's row and select the <i class="fas fa-ellipsis-vertical"></i> menu.
2. Select **Copy to workspace**.
3. Select the **Destination Workspace**, then select **Copy as draft**.
4. In the destination workspace, review the copy and reconnect any settings that weren't copied.

The copy keeps the agent's instructions, description, output format, fallback values, rules, context files, and daily invocation limit. If the limit is higher than the destination workspace allows, Braze lowers it to that workspace's maximum. These settings belong to the source workspace and aren't copied:

- Segments
- Teams
- Tags
- Catalog fields
- Brand guideline
- Knowledge sources

If the destination workspace can't run the agent's model, the copy uses Braze Auto.

Note the following limitations:

- You can't copy archived agents.
- A copied Catalog Agent doesn't run until you add it to a catalog field in the destination workspace.
- You need permission to edit that type of agent across the destination workspace.

## Archive agents

As you create more custom agents, you can organize the **Agent Management** page by archiving agents that aren't actively being used. To archive an agent:

1. Hover over the agent's row and select the <i class="fas fa-ellipsis-vertical"></i> menu.
2. Select **Archive**.
