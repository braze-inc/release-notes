# Copy campaigns, Canvases, landing pages, and agents across workspaces

> Copying campaigns, Canvases, landing pages, and agents across workspaces lets you jumpstart content creation by using existing content from a different workspace as a starting point. This page covers how to copy campaigns, Canvases, landing pages, and agents to different workspaces and lists what is and isn't copied over.

When you copy a campaign, Canvas, landing page, or agent to a different workspace, the copy remains as a draft until you edit it and launch the campaign or Canvas, publish the landing page, or review the agent and reconnect any settings that are not copied. This helps you keep and build off your successful messaging strategies.




**Important:**


Copying campaigns across workspaces is generally available. Channel support for Content Cards isn't currently available.



You can copy campaigns across workspaces for these supported channels: SMS, in-app messages, push notifications, email, and webhooks. You can also copy across email templates, feature flags, and Content Blocks. Note that multi-channel campaigns with unsupported channels can't be copied over to a different workspace.

To copy a campaign to a different workspace:

1. Select the <i class="fas fa-cog"></i> gear icon next to the selected campaign.
2. Select **Copy to workspace**. 
3. After copying, review and test your campaign to confirm that all fields work properly.




**Important:**


Copying Canvases across workspaces is generally available. The following channels aren't currently supported: LINE, Content Cards, and WhatsApp.



You can copy Canvases across workspaces for these supported channels: email, in-app messages, push, webhooks, and SMS.

To copy a Canvas to a different workspace:

1. Select the <i class="fa-solid fa-ellipsis-vertical"></i>&nbsp;menu next to the selected Canvas.
2. Select **Copy to workspace**. 
3. After copying, review and test your Canvas to confirm that all fields work properly.

When copying a Canvas with Audience Sync steps, the settings aren't copied over to the destination workspace, but the steps in the journey are.




You can copy landing pages across workspaces.

To copy a landing page to a different workspace:

1. Go to **Messaging** > **Landing Pages**.
2. Select the <i class="fa-solid fa-ellipsis-vertical"></i>&nbsp;menu next to the selected landing page.
3. Select **Copy to workspace**.
4. Review and test your landing page to confirm that all fields work properly.

**Important:**


Copying a landing page across workspaces clears its subscription group selections. This includes the subscription group set on a [Phone Capture](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks?sdktab=landing%20pages) block and the groups added to a [Manage Subscriptions](https://www.braze.com/docs/user_guide/messaging/landing_pages/manage_subscriptions/) block (email, SMS, or WhatsApp). Reselect the subscription groups in the destination workspace before publishing the copied page.






You can copy [Canvas Step Agents](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#use-canvas-step-agents), Catalog Agents, and [Agentic Standards](https://www.braze.com/docs/user_guide/brazeai/agents/agentic_standards) across workspaces. A copied Catalog Agent doesn't run until you add it to a catalog field in the destination workspace.

To copy an agent to a different workspace:

1. Go to **Agent Console**.
2. Select the <i class="fa-solid fa-ellipsis-vertical"></i>&nbsp;menu next to the selected agent.
3. Select **Copy to workspace**.
4. Select the **Destination Workspace**, then select **Copy as draft**.
5. Review the copied draft and reconnect any settings that weren't copied.

Segments, teams, tags, catalog fields, the brand guideline, and knowledge sources aren't copied. If the destination workspace can't run the agent's model, the copy uses Braze Auto. For details, see [Copy agents to another workspace](https://www.braze.com/docs/user_guide/brazeai/agents/reference#copy-to-workspace).




**Note:**


You can copy a campaign or Canvas to another workspace at any point in its lifecycle, including after it's launched. Braze copies the active version.

If you have [saved draft changes](https://www.braze.com/docs/user_guide/messaging/campaigns/manage_campaigns/change_your_campaign_after_launch#campaign-drafts) for a campaign or [saved a Canvas draft](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/canvas_drafts) that you haven't launched yet, Braze doesn't include those pending edits. Launch the draft in the original workspace first, then copy.



## What's copied across workspaces

Note that the following tables cover campaign and Canvas fields, and are not a comprehensive list of what is copied across workspaces and what is omitted. As a best practice, check the campaign, Canvas, and landing page details and test to confirm your message works as expected. 

Landing pages are copied as drafts. Before publishing a copied landing page, review its page URL, custom domain settings, form submission handling, and any Liquid or workspace-specific references.

**Note:**


Subscription groups aren't copied with a landing page. This clears the subscription group on any [Phone Capture](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks?sdktab=landing%20pages) block and the selected groups on any [Manage Subscriptions](https://www.braze.com/docs/user_guide/messaging/landing_pages/manage_subscriptions/) block (email, SMS, or WhatsApp). Reselect the appropriate subscription groups for the destination workspace before publishing.



**Note:**


Translations are not copied when copying email campaigns, Canvases, or templates across workspaces. After copying, re-enter or re-upload translations in the destination workspace.



### Details




| Copied | Omitted |
|---|---|
| Description | Territories | 
| Type | Tags | 
| Actions (nested) | Segments and filters | 
| Conversion behaviors (nested) | [Approvals](https://www.braze.com/docs/user_guide/messaging/governance/approvals) | 
| Quiet time configurations | Trigger schedule | 
| Frequency capping configurations | Campaign summaries | 
| Recipient subscription state |  | 
| Recurring schedule |  | 
| Is Transactional |  | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Details" }




| Copied | Omitted |
|---|---|
| Description | Territories | 
| Type | Tags | 
| Actions (nested) | Segments and filters | 
| Conversion behaviors (nested) | [Approvals](https://www.braze.com/docs/user_guide/messaging/governance/approvals) | 
| Quiet time configurations | Trigger schedule | 
| Frequency capping configurations | Canvas summaries | 
| Recipient subscription state |  | 
| Recurring schedule | Exit criteria | 
| Is Transactional |  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Details" }

Filter criteria from Canvas steps (for example, [Decision Split](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/decision_split) steps) aren't copied to the destination workspace. Reconfigure those filters after you copy.




### Conversion behaviors




| Copied | Omitted |
|---|---|
| Type behavior | Workspace IDs |
| Campaign interaction |  Campaign ID | 
| Custom event name |  | 
| Product name |  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Conversion behaviors" }




| Copied | Omitted |
|---|---|
| Type behavior | Workspace IDs |
| Canvas interaction |  Canvas ID | 
| Custom event name |  | 
| Product name |  | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Conversion behaviors" }




### Actions




| Copied | Omitted |
|---|---|
| Type behavior | Workspace IDs |
| Campaign interaction |  Campaign ID | 
| Custom event name |  | 
| Product name |  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Actions" }




| Copied | Omitted |
|---|---|
| Type behavior | Workspace IDs |
| Canvas interaction |  Canvas ID | 
| Custom event name |  | 
| Product name |  | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Actions" }




### Message variations




| Copied | Omitted |
|---|---|
| Send percentage | API ID |
| Type |  Seed group IDs | 
|  |  Link template IDs | 
|  |  Internal user group IDs | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Message variations" }




| Copied | Omitted |
|---|---|
| Send percentage | API ID |
| Type |  Seed group IDs | 
|  |  Link template IDs | 
|  |  Internal user group IDs | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Message variations" }





### Email message variation




| Copied | Omitted |
|---|---|
| Email body | From address |
| Message extras |  Reply to | 
| Title |  BCC | 
| Subject |  Link template | 
|  |  Link aliasing |
|  | Translations |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email message variation" }




| Copied | Omitted |
|---|---|
| Email body | From address |
| Message extras |  Reply to | 
| Title |  BCC | 
| Subject |  Link template | 
|  |  Link aliasing |
|  | Translations |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email message variation" }




### Email body




| Copied | Omitted |
|---|---|
| Plain text | Link aliasing |
| HTML and drag-and-drop content | Translations | 
| Preheader |  | 
| Inline CSS |  | 
| AMP HTML |  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email body" }




| Copied | Omitted |
|---|---|
| Plain text | Link aliasing |
| HTML and drag-and-drop content | Translations | 
| Preheader |  | 
| Inline CSS |  | 
| AMP HTML |  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email body" }




### Email templates




| Copied | Omitted |
|---|---|
| Email body | API IDs |
| Description | Image IDs | 
| Subject | Territories | 
| Headers | Tags | 
| | Translations |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email templates" }




| Copied | Omitted |
|---|---|
| Email body | API IDs |
| Description | Image IDs | 
| Subject | Territories | 
| Headers | Tags | 
| | Translations |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email templates" }




### Content Blocks




| Copied | Omitted |
|---|---|
| Name | Link aliasing |
| Description | API keys | 
| Content | Territories | 
| HTML and drag-and-drop content | Tags | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Content Blocks" }




| Copied | Omitted |
|---|---|
| Name | Link aliasing |
| Description | API keys | 
| Content | Territories | 
| HTML and drag-and-drop content | Tags | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Content Blocks" }




### SMS message variation




| Copied | Omitted |
|---|---|
| Body | Messaging service |
| Link shortening | VCF media items | 
| Click tracking |  | 
| Media items |  | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="SMS message variation" }




| Copied | Omitted |
|---|---|
| Body | Messaging service |
| Link shortening | VCF media items | 
| Click tracking |  | 
| Media items |  | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="SMS message variation" }




## Copying messages that contain Liquid

Liquid references within message bodies are copied over to the destination workspace, but the references may not function as expected. This means if a Canvas from Workspace A is copied to Workspace B, then Workspace B can't reference Workspace A's details, including Liquid references. For example, fields like trigger actions, audience filters, and [Decision Split](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/decision_split) filter criteria aren't copied over.

Keep track of the following Liquid references with dependencies when copying campaigns, Canvases, and landing pages across workspaces:

- Catalog item tags
- Connected Content tags
- Content Blocks
- Custom attributes
- Preference centers
- Product recommendations
- Subscription state tags
- Voucher and promotion tags

## Copying webhooks with credentials

Saved credentials belong to one workspace, so a webhook's selected credential isn't copied. Create a credential in the destination workspace and select it in the webhook. For more information, see [Use a saved credential (optional)](https://www.braze.com/docs/user_guide/channels/webhooks/create_a_webhook#use-a-saved-credential-optional).

If you can't edit the original campaign or Canvas, Braze leaves credential values in its webhook URL, request body, and request headers blank in the copy. Re-enter them before you launch. For more information, see [Masked credentials](https://www.braze.com/docs/user_guide/channels/webhooks/create_a_webhook#masked-credentials).

## Copying messages with feature flags

To copy a feature flag campaign and a Canvas with a Feature Flag step between workspaces, make sure the destination workspace has a [feature flag experiment](https://www.braze.com/docs/developer_guide/feature_flags/experiments) configured with an ID that matches either the feature flag referenced in the original campaign or the Feature Flag step referenced in the original Canvas.

If you copy a campaign or Canvas that has a Feature Flag step with a feature flag ID that doesn't exist in the destination workspace, the Feature Flag step will be copied but its contents will not be.

## Copying messages with Content Blocks

When you copy a campaign across workspaces, Content Blocks won't be copied. However, a Content Block can be referenced in the destination workspace if a block with the same name exists. Alternatively, you can create the Content Block (or these Liquid references) in the destination workspace to avoid errors when launching a campaign.

For Canvases that reference a Content Block, the Content Block must first be copied to the destination workspace.
