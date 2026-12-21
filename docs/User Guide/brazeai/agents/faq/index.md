# Agents frequently asked questions

> This article answers frequently asked questions about Braze Agents.

## General

### What's the difference between a Braze Agent and a decisioning agent?

A Braze Agent reasons over one user's context in a Canvas step or catalog field. A decisioning agent in Decisioning Studio learns from measured outcomes across your population. For more information, see [Braze Agent versus decisioning agent](https://www.braze.com/docs/user_guide/brazeai#braze-agent-versus-decisioning-agent).

### What's the difference between Braze Agents and BrazeAI Operator?

Operator works with you in the dashboard while you build. Braze Agents run at send time and produce a different result for each user. For more information, see [Generate content](https://www.braze.com/docs/user_guide/brazeai#generate-content).

### What is the difference between Canvas Step Agents and Catalog Agents?

When creating an agent, you specify if you want to create a Canvas Step Agent or Catalog Agent. This determines the types of instructions and options the agent can support. Canvas Step Agents process users in real-time within journeys, while Catalog Agents enrich catalog data by adding or updating columns with processed information.

### What are the benefits of using Auto model versus bring-your-own (BYO) model?

Benefits of using the Braze Auto model include:

- Not requiring any retrieval or entry of API keys or integration setup
- Automatic routing of each invocation to the most effective model to do the job

### Where can I find my current agent usage?

Go to **Settings** > **Billing** > **Credits Usage** > **Agent Console** to see credit consumption, invocation counts, and per-agent credit ratios. See [Daily invocation and credit limits](https://www.braze.com/docs/user_guide/brazeai/agents/reference#daily-invocation-and-credit-limits) for more details.

### Can I use conditional Liquid statements in agent instructions?

No, attempting to write Liquid blocks like `{% if %}` statements can result in a validation error. Agents can handle different scenarios through natural language descriptions in the prompt instead.

### Can agents access user data beyond the specific Liquid attributes or Canvas context that I pass to them?

No. Agents only receive the specific user data points that are passed using Liquid in instructions, [+ Agent context](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#add-resources) selections, upstream [Context steps](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/context) in Canvas, or additional context on the Agent step. Agents cannot search user profiles for attributes you did not configure them to receive.

Agents also cannot warn you when required data is missing—they proceed with whatever is in the prompt. Treat agent setup as deliberate input-to-output design: pass every field the agent needs and verify inputs on the agent's **Logs** tab. For guidance, see [What data agents receive](https://www.braze.com/docs/user_guide/brazeai/agents/reference#what-data-agents-receive).

## Troubleshooting

### Why did my agent not follow my instructions or rules? {#agent-not-following-instructions}

Write positive, explicit instructions whenever possible. Tell the agent what to do, and state any restrictions in concrete terms. For example: "If `{{product_name}}` is empty, treat it as if it was never provided."

Use [Operator](https://www.braze.com/docs/user_guide/brazeai/operator) to review your prompt. Operator walks through your instructions and explains where the agent likely diverged.

### Why did my Catalog Agent skip some rows?

Catalog Agents skip a row when a column you marked **required to run** is blank or missing—for example, a `gender` field that has not been filled in. After you select input columns, enable the required-input control for the catalog field and choose which columns must contain values before the agent runs; selected columns start as required by default, but you can remove columns that are allowed to be empty without blocking the invocation. This avoids wasted tokens on incomplete data.

The agent also respects column dependencies. If an output column depends on other columns (for example, column D requires values in columns B and C), the agent does not run until those upstream columns are populated for that row.

For more details, see [Catalog Agent best practices](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#catalog-agent-best-practices).

### Do failed agent invocations consume credits?

It depends on the failure type:

| Failure | Consumes credits? |
| --- | --- |
| Rate limit error | No |
| Model unavailable | No |
| Daily invocation limit reached | No |
| Timeout | Yes |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Do failed agent invocations consume credits?" }

See [When credits are consumed](https://www.braze.com/docs/user_guide/brazeai/agents/reference#when-credits-are-consumed) for details.

### My agent is struggling with a complex task. How might I improve its performance? {#subagent-approach}

If you find that the agent is struggling with the tasks you're asking it to do, consider a sub-agent approach. For example, you could use three agents to do the following:

- Agent 1 standardizes and transforms inbound unstructured Canvas context data.
- Agent 2 references a catalog of item details and identifies which items might be relevant.
- Agent 3 references a different catalog that has a variety of possible descriptions for each item and identifies the item description most relevant to the user to place in an email.

### What might cause a custom agent to frequently time out? {#what-might-cause-a-custom-agent-to-frequently-time-out}

A custom agent may time out if:

- The agent instructions have incomplete or contradictory instructions
- The agent instructions do not cover off on all scenarios or include a fallback condition (such as "If all inputs are blank, output 'Could not personalize'")
- The agent instructions ask the agent to output a different output format than the one specified in the **Output** tab (for example, if the agent instructions ask for a string, but in **Output** tab the output is defined as a number)
- The agent's task is too complex and would benefit from a [sub-agent approach](#subagent-approach) instead

#### How to reduce timeouts

If your agent times out often, try the following before contacting your account manager about a higher timeout limit:

- **Choose a simpler or lower-cost model:** Faster models usually complete within the default timeout window. See [Determine which model to use](https://www.braze.com/docs/user_guide/brazeai/agents/reference#determine-which-model-to-use).
- **Lower the thinking level (BYO models only):** Start at **Minimal** and increase only if output quality suffers. See [Thinking levels](https://www.braze.com/docs/user_guide/brazeai/agents/reference#thinking-levels).
- **Simplify the prompt:** Remove redundant instructions, shorten examples, and narrow the output schema. Use [Operator](https://www.braze.com/docs/user_guide/brazeai/operator) to review and tighten your instructions.
- **Split complex workflows into multiple agents:** If the use case has several sub-steps (for example, classify intent, then generate copy), use separate agents in sequence in Canvas or catalog instead of one agent that does everything. See [sub-agent approach](#subagent-approach).

**Note:**


Timeouts consume Braze credits even when the agent returns no usable output. See [When credits are consumed](https://www.braze.com/docs/user_guide/brazeai/agents/reference#when-credits-are-consumed).



For Canvas Step Agents, configure [fallback values](https://www.braze.com/docs/user_guide/brazeai/agents/creating_agents#configure-fallback-values) in Agent Console so users still receive output when an invocation fails.

### Why did my agent do fine in testing but isn't getting any user-specific data when I launch it in a Canvas?

If your agent works correctly during testing but does not receive user-specific data in a live Canvas, try these troubleshooting steps:

- Make sure the user-specific data you want the agent to receive is entered as Liquid variables in the agent instructions.
- If you have important data in Canvas context, use the **Add all Canvas context** option in the agent configuration to ensure the agent receives the entire Canvas context.
- Make sure any Canvas context you want the agent to access is stored as Canvas context. Use a context step before the agent step to store this data.

## Data access and privacy

### What user data can an agent access?

Agents receive only the data you explicitly pass in. They don't have open access to user profiles.

You pass that data with Liquid in the instructions, **+ Agent context** (including knowledge sources), upstream Context steps, or additional context on the Agent step. For the full list, see [What data agents receive](https://www.braze.com/docs/user_guide/brazeai/agents/reference#what-data-agents-receive).

### Are inputs to Braze Auto used to train the underlying LLM?

No. Data sent to that model isn't used to train or improve it. For more information, see [How is my data used and sent to Braze-provided LLMs](https://www.braze.com/docs/user_guide/brazeai/agents#how-is-my-data-used-and-sent-to-braze-provided-llms).

### How is data handled if I bring my own API key?

Your provider is a Third-Party Provider under your agreement with Braze. Processing is governed by your agreement with that provider, including any data processing addendum or business associate agreement you have with them. The agreements between Braze and Google apply only when you use Braze Auto. For more information, see [Bring your own API key](https://www.braze.com/docs/user_guide/brazeai/agents/reference#option-2-bring-your-own-api-key) and [Is Agent Console HIPAA compliant?](#is-agent-console-hipaa-compliant).

### How long does the model provider keep agent inputs and outputs?

Retention is set by the model provider and isn't configurable in Braze. For Braze Auto, see [How is my data used and sent to Braze-provided LLMs](https://www.braze.com/docs/user_guide/brazeai/agents#how-is-my-data-used-and-sent-to-braze-provided-llms).

## Compliance

### Is Agent Console GDPR/CCPA compliant?

Yes. When a Customer uses Braze Auto model (powered by Gemini), Google will be acting as a Braze Sub-processor, subject to the terms of the Data Processing Addendum (DPA) between the Customer and Braze.

### Is Agent Console HIPAA compliant?

Yes. When using the Braze Auto model, we have a specific HIPAA agreement, the Business Associate Addendum (BAA), with Google covering Gemini, which powers our Auto model.

Our BAA applies only to customers using the Braze Auto model. If customers use their own LLM key, Braze does not send Protected Health Information (PHI) subject to HIPAA to an LLM on their behalf; customers send it directly. In this case, the BAA between Braze and Google does not apply. Data processing through their own LLM key is governed by the customer's contract and any BAA they have directly with their LLM provider.

### What happens to agent logs when a user is deleted? {#agent-logs-user-deletion}

When you delete a user profile, Braze redacts that user's content from your agents' **Logs**. This applies when you delete a single user, delete a segment of users, or delete a workspace.

In each of that user's log entries, Braze replaces or clears:

- The agent's input, including rendered Liquid and Canvas context
- Profile data Braze added to the input
- The agent's output and any fallback value
- Tool call arguments and outputs

Braze also removes the user ID, so searching **Logs** for that user no longer returns those entries. Your agent's instructions don't change.

The log entries themselves remain, so invocation counts and token totals still include them. Logs exported before the deletion remain unchanged.

### Can I limit how long agent logs keep user information? {#agent-log-retention}

Yes. A company admin can turn on **Agent Console log retention** in **Settings** > **Admin Settings** > **AI Settings**. This setting is off by default, so **Logs** keep user information until you delete the user.

When this setting is on, Braze redacts user information from log entries older than the number you set in **Days to keep user information**, from 1 to 365 days. Braze checks once a day and clears the same content as [user deletion](#agent-logs-user-deletion). The setting applies to every workspace in your company.

The details panel of a redacted log entry shows **User information was removed from this log.** Note the following details:

- Invocation counts and token totals don't change.
- Agentic Standards logs aren't affected.
- Redacted information can't be restored, even if you lengthen the period or turn the setting off.
- Copies outside **Logs**, such as Currents events and logs you've exported, keep their own retention.
