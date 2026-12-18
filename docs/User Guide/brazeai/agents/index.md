# Braze Agents in Agent Console

> Braze Agents are AI-powered helpers you can create inside Braze. Agents can generate content, make intelligent decisions, and enrich your data so you can deliver more personalized customer experiences.

**Important:**


Message or Action Credits are required to access and use Braze Agents. If you don't currently have Action Credits and want to use Braze Agents, contact your account manager for next steps.



Watch this video for an overview of Braze Agents in Agent Console.

<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



## Why use Braze Agents?

Braze Agents help your team deliver personalized experiences—without adding extra work. They understand context, make decisions, and take action toward a goal, rather than only responding to a single prompt.

In practice, agents can automatically create message copy—like subject lines or in-product text—so every customer gets communication that feels tailored to them. They can also adapt in real time, routing people through different Canvas paths based on preferences, behaviors, or other data.

Beyond messaging, agents can enrich your catalogs by calculating or generating product and profile field values, keeping your data fresh and dynamic. By taking on repetitive or complex tasks, they free your team to focus on strategy and creativity instead of manual setup. Braze Agents act more like collaborators than background processes—helping you solve problems and deliver impact at scale.

### When to use Braze Agents versus other BrazeAI features

Use agents when you need to reason over one user's context at send time—including free text or a judgment call. For example, if an agent knows a particular user's favorite ice cream flavor is chocolate and their favorite topping is gummy bears, it can write push copy for that combination as the user passes through the Canvas.

Braze Agents reason over the context you pass in. They don't learn from whether the output worked, so they don't improve on their own from outcomes.

Use other BrazeAI features when you need learning from measured results:

| If you want to | Use instead |
| --- | --- |
| Score how likely a user is to churn or act | [Predictive Suite](https://www.braze.com/docs/user_guide/brazeai/predictive_suite) |
| Pick items from a large catalog | [Item recommendations](https://www.braze.com/docs/user_guide/brazeai/item_recommendations) (then use an agent to write copy around those items) |
| Improve results against a metric over time, or decide offers | [Decisioning Studio](https://www.braze.com/docs/user_guide/brazeai/decisioning_studio) |
| Draft or refine content while you build in the dashboard | [BrazeAI Operator](https://www.braze.com/docs/user_guide/brazeai/operator) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="When to use Braze Agents versus other BrazeAI features" }

**Tip:**


If a rule on clean data answers the question, use a standard Canvas step. Agent runs consume credits. For how Braze Agents differ from decisioning agents in Decisioning Studio, see [Braze Agent versus decisioning agent](https://www.braze.com/docs/user_guide/brazeai#braze-agent-versus-decisioning-agent).



For a full comparison of BrazeAI features, see [BrazeAI](https://www.braze.com/docs/user_guide/brazeai).

## Features

Features for Braze Agents include:

- **Flexible setup:** Use a Braze-provided LLM or connect your own [AI model providers](https://www.braze.com/docs/partners/ai_model_providers) (such as OpenAI, Anthropic, Google Gemini, Databricks Mosaic, or Snowflake Cortex AI).
- **Seamless integration:** Deploy agents directly in Canvas steps or catalog fields.
- **Testing, logging, and version history:** Preview your agent's output by testing with sample inputs before you launch. View logs for each time the agent runs, including the input and output for that run. Use the **Version history** tab to review past versions and inline diffs of instruction changes.
- **Usage controls:** Daily limits help manage performance and costs.
- **[Agentic Standards](https://www.braze.com/docs/user_guide/brazeai/agents/agentic_standards):** Define rules and rulesets in Agent Console, then run an agentic evaluation before you launch a campaign or Canvas to check brand guidelines, organizational conventions, and technical requirements.

## About Braze Agents

Agents are configured with instructions (system prompts) that define how they behave. When an agent runs, it uses your instructions along with any data you explicitly pass in to generate a response. They cannot access user data beyond what you configure—Liquid variables, Agent context selections, Canvas context variables, and Context step values. Agents do not search profiles or warn when data is missing. See [What data agents receive](https://www.braze.com/docs/user_guide/brazeai/agents/reference#what-data-agents-receive).

### Key concepts

| Term | Definition |
| --- | --- |
| [Model](https://www.braze.com/docs/user_guide/brazeai/agents/reference#models) | The agent’s “brain,” in this case a large language model (LLM). It interprets inputs, generates responses, and performs reasoning. A stronger model (trained on more relevant data) makes the agent more capable and versatile. |
| [Instructions](https://www.braze.com/docs/user_guide/brazeai/agents/reference#writing-instructions) | The rules or guidelines you give the agent (system prompt). They define how the agent should behave each time it runs. Clear instructions make the agent more reliable and predictable. |
| Context | Data passed into the agent at runtime, wherever it is deployed, such as user profile fields or catalog rows. This input provides the information the agent uses to generate outputs. |
| [Canvas context variables](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables#how-context-variables-work) | Temporary pieces of data you can create and use within a user’s journey through a specific Canvas. |
| [Output variable](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/agent_step#define-the-output-variable) | The output the agent produces when used in Canvas steps. Output variables store the agent’s result to personalize content or guide workflow paths. Output variables can be a string, a number, a boolean, an array of strings or numbers, or a JSON object defined by a schema. |
| [Invocation](#what-happens-in-an-invocation) | A single run of the agent. This counts against your daily limits. |
| [Output format](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#select-output) | The predefined data structure of the agent's response. |
| [Knowledge sources](https://www.braze.com/docs/user_guide/brazeai/agents/knowledge_sources) | A type of agent context used to retrieve data from a catalog more accurately than if the catalog is referenced directly in the agent's instructions. |
| [Conversational Agent](https://www.braze.com/docs/user_guide/brazeai/agents/conversational_agent) | A channel for multi-turn user conversations. You define conversational workflows with tools so users can complete tasks over SMS, RCS, WhatsApp, or web chat. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Key concepts" }

### What happens in an invocation {#what-happens-in-an-invocation}

An invocation is one run of an agent. Braze passes your instructions and context to the model, the model reasons over them, and the agent returns one output. Each invocation counts toward the agent's [daily invocation limit](https://www.braze.com/docs/user_guide/brazeai/agents/reference#daily-invocation-and-credit-limits).

| Agent type | One invocation is |
| --- | --- |
| Canvas Step Agent | One user entering the Agent step |
| Catalog Agent | One catalog row the agent processes |
{: .reset-td-br-1 .reset-td-br-2 aria-label="What counts as one invocation" }

Agent Console previews and Test Canvas runs that use **Simulate response** also count as invocations. Cached responses for repeated identical inputs still count toward total and daily invocations.

#### What goes in

- **Model:** The Braze-provided **Auto** model (Google Gemini), or your own [AI model provider](https://www.braze.com/docs/partners/ai_model_providers), such as OpenAI, Anthropic, Google Gemini, Amazon Bedrock, Microsoft Foundry, Databricks Mosaic, or Snowflake Cortex AI.
- **Instructions:** The system prompt, applied on every run.
- **User context (Canvas Step Agents):** User attributes and Canvas context variables referenced with Liquid, [segment membership](https://www.braze.com/docs/user_guide/brazeai/agents/reference#segment-membership-context), **All Canvas Context**, and [user interaction history](https://www.braze.com/docs/user_guide/brazeai/agents/reference#user-history).
- **Catalog data (Catalog Agents):** The fields of the catalog row being processed.
- **Workspace context:** [Knowledge sources](https://www.braze.com/docs/user_guide/brazeai/agents/knowledge_sources) (such as catalog data), [brand guidelines](https://www.braze.com/docs/user_guide/brazeai/agents/reference#brand-guidelines), and [context files](https://www.braze.com/docs/user_guide/brazeai/agents/reference#context-files).

#### How it runs

The agent interprets the inputs and context, reasons over them, and generates a response. During each run:

- **The agent has no memory across runs:** Each run is independent and doesn't carry over anything from previous runs.
- **The agent sees only what you pass in:** If a value isn't passed through one of the inputs in [What goes in](#what-goes-in), the agent doesn't receive it. See [What data agents receive](https://www.braze.com/docs/user_guide/brazeai/agents/reference#what-data-agents-receive).
- **Plan for each run to take up to 20 seconds:** Braze waits up to 20 seconds by default for each response from the model. Agents that search catalogs or knowledge sources can go back and forth with the model several times in one run, and each exchange has its own 20-second limit. If any exchange times out, the whole run fails and isn't retried. The agent returns `null` or your configured fallback value for Canvas Step Agents.
- **Each agent has a daily invocation limit of 250,000 by default and up to 10,000,000:** If you're interested in increasing the limit higher than 10,000,000, contact your customer success manager.

For more information about time and volume limits, see [Limitations](#limitations).

#### What comes out

Each invocation returns one output in the [Outputs](https://www.braze.com/docs/user_guide/brazeai/agents/reference#outputs) format you define: a string, number, boolean, or (for Canvas Step Agents only) an array or an advanced JSON schema. You can use the output to:

- Personalize message copy
- Route a user down a Canvas path
- Store a value in Canvas context for later steps
- Fill a catalog field

## Limitations

The following limitations apply:

- Each agent has a default daily invocation limit of 250,000 runs, which can be increased up to a maximum of 10,000,000 runs per day. Contact your customer success manager if you're interested in increasing this limit.
- Agent Console shows a **Daily action credit cost limit** for each agent—the estimated maximum credits per day based on your model's per-invocation credit ratio and the daily invocation limit. See [Daily invocation and credit limits](https://www.braze.com/docs/user_guide/brazeai/agents/reference#daily-invocation-and-credit-limits).
- By default, Braze waits up to 20 seconds for each response from the model. Agents that search catalogs or knowledge sources can make several requests in one run, and each has its own 20-second limit. If any request times out, the whole run fails and isn't retried, and the agent returns a `null` response where it is used.
    - If your agents consistently time out, contact your Braze account manager to increase this limit.
- Input data is limited to 125&nbsp;KB (125,000 bytes) per request, measured after Liquid renders. Longer inputs are truncated.

## Best practices

Target high-value use cases where agents can drive the biggest return on investment (ROI), and choose audiences who are likely to respond. A smaller, high-opportunity audience often outperforms a large audience with low opportunity—for example, retargeting users who searched recently but did not convert, rather than sending agent-generated copy to your entire user base.

To validate ROI before scaling, use an [Experiment Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/experiment_step) step to send only part of your audience through an Agent step. When a small-scale test looks good, scale the agent to your full target audience and raise the [daily invocation limit](https://www.braze.com/docs/user_guide/brazeai/agents/reference#daily-invocation-and-credit-limits) so invocations are not capped mid-send. Confirm you are comfortable with the estimated credit consumption before scaling to your full audience. For more deployment guidance, see [Deploy custom agents](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents).

## Error handling

If the connected model returns a [rate limit error](https://www.braze.com/docs/user_guide/brazeai/agents/reference#rate-limit-errors) from the LLM provider during a Canvas Step Agent or Catalog Agent invocation, Braze continuously retries the request using exponential backoff. 

For other failures (such as a timeout or invalid API key), the Canvas Step Agent output is set to `null` unless the agent has [fallback values configured](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#configure-fallback-values) in Agent Console (Canvas Step Agents only). Catalog agents do not retry non-rate-limit failures. If an agent reaches its daily invocation limit, Braze applies configured fallback values when present; otherwise the output is set to `null`.

Rate limit errors, model unavailability, and daily invocation limit failures do not consume Braze credits. Timeouts do consume credits. See [When credits are consumed](https://www.braze.com/docs/user_guide/brazeai/agents/reference#when-credits-are-consumed).

When many users enter an Agent step at once, processing may take longer because of [invocation flow controls](https://www.braze.com/docs/user_guide/brazeai/agents/reference#invocation-flow-controls). Configure fallback values in Agent Console for Canvas Step Agents so users still receive output when an invocation fails, or use [default Liquid values](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/setting_default_values) in downstream Message steps.

## How is my data used and sent to Braze-provided LLMs?

In order to generate AI output through Braze AI features that Braze identifies as leveraging Braze-provided LLMs (“Output”), Braze will send your system prompt or any other input, as applicable (“Input”) to the Braze-provided LLM. Data sent to the applicable Braze-provided LLM is not used to train or improve the Braze-provided LLM. Between you and Braze, Output is your intellectual property. Braze will not assert any claims of copyright ownership on such Output. Braze makes no warranty of any kind with respect to any AI-generated content generally, including Output.

The Braze-provided LLM for Braze Agents, identified as "Auto", uses Google Gemini models. Google may retain Inputs and Outputs submitted through Braze for up to 90 days for abuse monitoring, after which the data is permanently deleted.

For a summary of data access, model retention, and compliance, see [Data access and privacy](https://www.braze.com/docs/user_guide/brazeai/agents/faq#data-access-and-privacy).

## Next steps

Now that you know about Braze Agents, you’re ready for the next steps:

<ul class="guide_tiles"><li><a href="/docs/user_guide/brazeai/agents/creating_agents"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Create custom agents</span></span></div></a></li><li><a href="/docs/user_guide/brazeai/agents/deploying_agents"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Deploy custom agents</span></span></div></a></li><li><a href="/docs/user_guide/brazeai/agents/agentic_standards"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Agentic Standards</span></span></div></a></li><li><a href="/docs/user_guide/brazeai/agents/conversational_agent"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Conversational Agent</span></span></div></a></li></ul>
