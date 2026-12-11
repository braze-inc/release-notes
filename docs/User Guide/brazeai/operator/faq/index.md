# Frequently asked questions

> This page provides answers to frequently asked questions about BrazeAI Operator<sup>TM</sup>.

## Usage limits

### How much can I use Operator?

Your company has a daily usage limit and a request rate limit for Operator. Limit amounts aren't published. For details, see [Usage limits](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities#usage-limits).

### Does Operator use Message Credits or Action Credits?

No. Operator's daily usage limit is separate from Message Credits and Action Credits, and using Operator doesn't consume them. Messages you send and agents that run in your Canvases use credits as usual, including ones you built with Operator. Queries that Operator runs in [Query Builder](https://www.braze.com/docs/user_guide/analytics/reports/query_builder/) use your Snowflake credits as usual.

## Access

### Who can use Operator?

By default, every user in a workspace can use Operator. If your company limits access, only users with the "Use BrazeAI Operator<sup>TM</sup>" permission for a workspace can use Operator in that workspace. Either way, Operator uses your existing dashboard permissions, so it can only see and do what you can. For more information, see [Data privacy and security](https://www.braze.com/docs/user_guide/brazeai/operator/data_privacy_security#governance-and-access-control).

### Can my company turn off Operator?

Yes. To limit Operator to specific users, or to turn off generative AI features entirely, contact your account manager or Braze Support. After access is limited, no one in your company can use Operator until an admin grants them the permission. For details, see [Restrict access to Operator](https://www.braze.com/docs/user_guide/brazeai/operator/data_privacy_security#restrict-access-to-operator).

## Conversations

### Does Operator remember my past conversations?

No. Operator remembers earlier messages only within your current conversation. A conversation ends when you select **Clear chat history**, refresh the page, or open Operator in a new tab, and Operator doesn't carry anything from it into your next conversation. To give Operator instructions it uses every time, create a [skill](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/skills).

### Can I view or return to a past conversation?

No. Operator doesn't save a list of past conversations that you can open again. To keep a response, select **Copy** and paste it into another tool. For more information, see [Copy responses to other tools](https://www.braze.com/docs/user_guide/brazeai/operator#copy-responses-to-other-tools).

### Does Braze keep my Operator conversations?

Yes. Braze keeps Operator conversations in line with the general [Braze data retention policy](https://www.braze.com/docs/api/data_retention/). There's no setting to turn this off. This is separate from how long OpenAI keeps data sent through Operator, which is covered in [Data privacy and security](https://www.braze.com/docs/user_guide/brazeai/operator/data_privacy_security#openai-data-retention).

### Does clearing my chat history delete my conversation?

No. **Clear chat history** removes the conversation from your chat panel and starts a new one. The stored conversation still follows the general data retention policy.

### Can admins see other users' conversations?

No. The dashboard doesn't include a way for admins or other users to view your Operator conversations.

## Models

### Which model powers Operator?

Operator uses OpenAI's GPT family of models. The specific model version isn't published, because it changes as newer models are released. If you need the current version for a security or procurement review, contact your account manager.

## Tools and skills

### Can I connect other tools, such as Figma or Jira?

Yes. Operator can use tools from any product that your company adds as an [MCP server](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/mcp_servers). To find out whether a product offers an MCP server, check that product's documentation.

### Can I create custom skills?

Yes. Skills are reusable instructions that Operator uses for everyone in your workspace. For more information, see [Skills](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/skills).
