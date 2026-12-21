# Content Optimizer step

> The Content Optimizer step lets you configure and test multiple versions of content components within a single step. It helps you experiment with content variations and automatically optimizes toward the best-performing combinations over time. For an introduction, see [Content Optimizer](https://www.braze.com/docs/user_guide/brazeai/content_optimizer).

**Note:**


On the Free plan, you can have only one active Content Optimizer step at a time per workspace. You can continue editing and save additional steps as drafts, but you can't launch another until you free up the active slot—by disconnecting the existing active step and saving the Canvas, or by stopping or archiving another Canvas that has an active Content Optimizer step.

On the Pro plan, you can launch unlimited Content Optimizer steps. Contact your Braze account manager if you need more than one active step. For details, see [Plan tiers](https://www.braze.com/docs/user_guide/brazeai/content_optimizer#plan-tiers).



## Create a Content Optimizer step

For best results, use Content Optimizer in Canvases where users enter the step gradually over time. If all users enter the step at once, Content Optimizer won’t have time to learn from early results. 

### Step 1: Add a step

Drag and drop the **Content Optimizer** component from the sidebar, or select the <i class="fas fa-plus-circle"></i> plus button at the bottom of a step and select **Content Optimizer**.

### Step 2: Create your base message

The base message is the starting point for your step. Variants for each content component are dynamically inserted based on the combinations defined in the **Content Optimizer Settings** tab. 




From the **Messaging Channels** tab, select **Email** and create your base email message. For help, see the [Email](https://www.braze.com/docs/user_guide/channels/email) section. 

Content Optimizer uses the send settings (such as the email domain and reply-to address) specified in this variant to send all messages. You can either start with a new design or select an existing template for this message. At this step, consider which components of the message you want to optimize for. You define these in [step 4](#step-4).




From the **Messaging Channels** tab, select **Push notifications** and create your base push notification. For help, see the [Push](https://www.braze.com/docs/user_guide/channels/push) section. 

Content Optimizer uses the selected push platforms specified in this variant to send all messages. You can either start with a new design or select an existing template for this message. At this step, consider which components of the message you want to optimize for. You define these in [step 4](#step-4).




From the **Messaging Channels** tab, select **SMS/MMS/RCS** and create your base message. For help, see [SMS, MMS, and RCS](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs). 

Content Optimizer uses the **Content** and **Message** details specified in this variant to send all messages. You can either start with a new design or select an existing template for this message. At this step, consider which components of the message you want to optimize for. You define these in [step 4](#step-4).




### Step 3: Specify delivery settings

In the **Delivery Settings** tab, you can specify if the step should use Intelligent Timing or delivery validations. For more details, refer to [Edit delivery settings](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step#step-2-edit-delivery-settings) in Message step.

### Step 4: Add content components and variants {#step-4}

Content components are the individual elements of your message that you want to test, such as different subject lines or titles. These components allow you to generate multiple versions of a message and automatically optimize based on performance over time.

- **Email:** You can add up to four content components per step and up to five variants per component, for a total of 625 unique content combinations.
- **Push notifications:** You can add up to three components per step and up to five variants per component, for a total of 125 unique content combinations.
- **SMS and MMS:** You can add up to three content components per step and up to five variants per component, for a total of 125 unique content combinations. Image is not supported for SMS or MMS.
- **RCS:** You can add up to four content components per step and up to five variants per component, for a total of 625 unique content combinations.

When you use **Generate AI suggestions**, Braze sends content to OpenAI to generate variant ideas. Send-time traffic allocation does not use OpenAI. For details on what data is sent and how it is used, see [OpenAI and Content Optimizer](https://www.braze.com/docs/user_guide/brazeai/content_optimizer#openai-and-content-optimizer).

#### Step 4.1: Configure content components

To configure components, go to the **Content Optimizer Settings** tab.




Choose which components you want to optimize for email messages. Supported options are:

- Subject
- Preheader
- Sender Name
- Body Header
- Body Content
- Primary CTA
- Image

For each selected component, define a set of alternative versions of that content (variants). Use clear, distinct variants that differ in tone, structure, or content. This helps Content Optimizer identify top performers more effectively. You can:

- Write your own variants manually.
- Use AI-generated suggestions to explore new options quickly.

![Content Optimizer Settings interface showing options to add and configure content components for email optimization. Each component has input fields for entering different variants. Visible text includes component names and fields for entering variant text.](https://www.braze.com/docs/assets/img/content_optimizer/content_optimizer_settings.png?eaa39a50d886c9f7df176a4de208a463)




Choose which components you want to optimize for push notifications. Supported options are:

- Title
- Message
- Image

For each selected component, define a set of alternative versions of that content (variants). Use clear, distinct variants that differ in tone, structure, or content. This helps Content Optimizer identify top performers more effectively. You can:

- Write your own variants manually.
- Use AI-generated suggestions to explore new options quickly.

![Content Optimizer settings showing options to add and configure content components for push optimization.](https://www.braze.com/docs/assets/img/content_optimizer/add_content_components_push.png?c489d481025b66d6838d9f275a8bb796)




After selecting your subscription group and message type (if applicable), choose which components you want to optimize for SMS, MMS, and RCS. 

Supported options for SMS and MMS are:

- Hook
- Body
- CTA

Supported options for RCS messages are:

- Hook
- Body
- CTA
- Image

**Note:**


After an SMS, MMS, or RCS Content Optimizer step is launched, you cannot update the subscription group or message type. 



For each selected component, define a set of alternative versions of that content (variants). Use clear, distinct variants that differ in tone, structure, or content. This helps Content Optimizer identify top performers more effectively. You can:

- Write your own variants manually.
- Use AI-generated suggestions to explore new options quickly.

![Content Optimizer settings showing options to add and configure content components for push optimization.](https://www.braze.com/docs/assets/img/content_optimizer/add_content_components_sms_rcs_mms.png?0e81611c4894b947eb86320ed6d35dd8)




#### Step 4.2: Add Liquid to your message

After defining at least two variants for each component, copy the associated Liquid tag for each one and paste it into the corresponding location in your base message.

- For example, if you're optimizing the subject line, paste the `{% message_component "Subject" %}` tag in the subject field of the email composer.
- You can also include component tags inside longer text to test just a portion of the component. For example: `Hey there, {% message_component "Subject" %}`.

![Options for adding and configuring content components such as Subject, Body Header, Body Content, and Primary CTA. Each component has fields for entering different variants.](https://www.braze.com/docs/assets/img/content_optimizer/optimization_liquid_in_use.png?b96fa79b951a0ff04172371327dff013)

If you don’t add a Liquid tag for a selected content component, you’ll see a warning on the **Content Optimizer Settings** tab and an error on the **Messaging Channels** tab. The Canvas can’t be launched until all selected components are properly added to your base message.

As the Canvas runs, Content Optimizer mixes and matches variants across components to generate different content combinations. Over time, higher-performing combinations are prioritized for delivery, helping you improve performance without manual intervention.

##### Add an image component

How you place the image Liquid tag depends on the editor and channel.




1. Add an **Image with Liquid** block to your email in the drag-and-drop editor.
2. Paste `{% message_component "Image" %}` into the **Dynamic URL** field.

This works like a [dynamic image](https://www.braze.com/docs/user_guide/channels/email/drag_and_drop#dynamic-images): Content Optimizer swaps the image URL at send time based on the assigned variant.




Paste the image Liquid tag where the image should appear in your HTML (for example, in the image `src` attribute). You can also swap the component tag into the relevant place in your HTML from the Content Optimizer component tab.




Add an **Image** content component in **Content Optimizer Settings**, then paste `{% message_component "Image" %}` as the image URL for the media you want to optimize.

Image is supported for push and RCS. Image is not supported for SMS or MMS Content Optimizer steps.




#### Liquid references

| Channel | Component | Liquid snippet |
| --- | --- | --- |
| Email | Subject | `{% message_component "Subject" %}` |
| Email | Preheader | `{% message_component "Preheader" %}` |
| Email | Sender Name | `{% message_component "Sender Name" %}` |
| Email | Body Header | `{% message_component "Body Header" %}` |
| Email | Body Content | `{% message_component "Body Content" %}` | 
| Email | Primary CTA | `{% message_component "Primary CTA" %}` | 
| Email | Image | `{% message_component "Image" %}` | 
| Push | Title | `{% message_component "Title" %}` | 
| Push | Message | `{% message_component "Message" %}` | 
| Push | Image | `{% message_component "Image" %}` |
| SMS, MMS, and RCS | Hook | `{% message_component "Hook" %}` |
| SMS, MMS, and RCS | Body | `{% message_component "Body" %}` |
| SMS, MMS, and RCS | CTA | `{% message_component "CTA" %}` |
| RCS | Image | `{% message_component "Image" %}` |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Liquid references" }

### Step 5: Select optimization event

The optimization event determines how Content Optimizer evaluates performance and allocates traffic to content combinations over time.

Your selected optimization event applies to all content components in this step. Content Optimizer uses qualifying unique events for your selected optimization event (opens, clicks, or reads) that are registered within seven days of sending a message to shift delivery toward higher-performing content combinations.




For email, you can optimize for one of the following events.

| Event | Description | Use cases |
| --- | --- | --- |
| Opens | Optimizes for combinations that get recipients to open the email. | Testing subject lines or aiming to increase visibility |
| Clicks | Optimizes for combinations that drive engagement with links. Does not include bot clicks or Braze-recognized unsubscribe clicks. | Driving traffic, engagement, or conversion from links |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Step 5: Select optimization event" }




For push notifications, you can optimize **Opens**. This optimizes combinations that get recipients to open the push notification. You can use this optimization event to test variations in title, message copy, or image.




For SMS and MMS messages, you can optimize **Clicks**. For RCS messages, you can optimize **Reads** or **Clicks**. 

In order for the step to have an event that it optimizes towards: 
- SMS and MMS messages must contain a link.
- RCS messages must contain a link or a suggested reply.

**Note:**


At this time, RCS messaging with Content Optimizer does not support SMS fallbacks.





## Step states

As a Content Optimizer step runs, Braze evaluates content variant performance and assigns the step one of three optimization states, visible in the Canvas.

A step stays in **Learning** for at least seven days. Within 15 days of launch (or of a content edit that resets the optimizer), Braze moves the step to either **Optimizing** or **Action Recommended**.

| State | What it means |
| --- | --- |
| Learning | Content Optimizer is still collecting performance data across your content variants and hasn't found a consistent, reliable winner yet. Every step remains in Learning for at least seven days. |
| Optimizing | Content Optimizer has found variants that consistently outperform others and is shifting delivery toward the winning combinations. |
| Action Recommended | The step reached the end of the learning window (no more than 15 days) without a clear winner. Review your step setup to help Content Optimizer find one. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Content Optimizer step states" }

To get a daily summary of steps that need action or are optimizing without opening each Canvas, turn on [Content Optimizer status alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts/content_optimizer_alerts) (early access).

### Disconnected steps

**Disconnected** is a Canvas step state that appears when no path from the entry step reaches the step. Users entering through the entry step cannot reach a disconnected step. Users already in the disconnected branch continue according to the step settings. A disconnected step shows no optimization state and doesn't count toward the Free plan's active Content Optimizer step limit. To activate the step, connect it to your Canvas and save. For more information, see [Disconnected steps](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/change_your_canvas_after_launch#disconnected-steps).

### Actions to consider

If your step enters the Action Recommended state, consider the following:

- Increase how many users enter the Canvas, if possible. More sends give Content Optimizer more data to learn from.
- In general, test more combinations rather than fewer (see [Best practices](#best-practices)). This gives Content Optimizer a clearer signal on what's winning. If your audience volume is low (averaging under approximately 3,000 sends per day), consider reducing the number of variants slightly instead, since too many combinations relative to your volume can slow learning.
- Make your content variants more clearly distinct from each other in tone, structure, or content.
- If you can't increase your audience and your variant count and content diversity already look right, try simplifying the test (fewer combinations, clearer differences) and republishing so Content Optimizer can learn again.

## Edit a launched step

After your Canvas is launched, you can update a running Content Optimizer step by opening it in the Canvas editor. You can:

- Add new variants to any existing component, either manually or using AI-generated suggestions, up to the five-variant limit per component.
- Deactivate variants to stop sending them to users.
- Re-activate previously deactivated variants, as long as doing so keeps the component at or below the five-variant limit.


Braze assigns each user a content combination when they enter the Content Optimizer step. If their send is delayed by delivery controls—such as [quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours), Intelligent Timing, rate limiting, or message prioritization—they can still receive a variant you deactivated after assignment.

For example, if quiet hours run overnight and a user was scheduled to send during that window, Braze may hold the message and deliver it after quiet hours end—even if you deactivated the variant overnight. That delayed send may still use the assigned variant and may not attribute cleanly in analytics after deactivation.

To reduce unexpected delayed sends:

- Don't deactivate variants while quiet hours are holding sends for that step.
- For time-bound promotions, deactivate variants about an hour before the offer ends—not at the exact end time—so already-scheduled sends can clear.
- To urgently stop these sends, follow the same steps as for a Message step. See [Stopping Canvases](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/change_your_canvas_after_launch#stopping-canvases).

When you publish changes, the optimizer resets and begins reallocating traffic again across all active variants and combinations. Avoid updating variants while the step is in the Learning state. Historical data from before the edit is retained and viewable in the **Content Analytics** tab.

The following settings cannot be changed after launch:

- The content of existing active variants
- Which components are being tested
- The optimization event

For SMS, MMS, and RCS steps, the subscription group and message type also cannot be changed after launch.

## Best practices

- In general, test more components rather than fewer for the Content Optimizer step. For example, instead of testing two components for email, test four.
- Testing at least 10 total combinations generally yields better results.
- For email, steps that optimize for clicks tend to outperform steps that optimize for opens. Where clicks fit your use case, choose clicks as your optimization event.
- If this is your first time using Content Optimizer, consider using an [Experiment Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/experiment_step) step so only part of your audience enters the branch that contains the Content Optimizer step. For example, you could send half your users down a path with the Content Optimizer step and send the other half of your users down a control path that sends the Message Step with your current business-as-usual content. Then, gather data for 2-3 weeks and compare any key performance indicators (KPIs) or counter-metrics before you increase traffic to the paths with Content Optimizer steps. 
  - For an effective one-to-one comparison, include your business-as-usual content as one of the variants for each component in your Content Optimizer step.
- When you're ready to update after your Content Optimizer step has been in the Optimizing state for some time, deactivate low-performing variants and add new ones that build on the traits of your top performers.
- Deactivate variants with enough lead time for delayed sends to clear. Avoid deactivating during quiet hours or at the exact moment a sale or offer ends; deactivate about an hour beforehand instead.

## Considerations

- You can use the `{% translation %}` Liquid tag in Content Optimizer steps. Content Optimizer optimizes across your entire audience rather than per language. For guidance on multilingual audiences, see [Does Content Optimizer support multi-language sends?](https://www.braze.com/docs/user_guide/brazeai/content_optimizer/#multi-language-sends).
- Liquid tags for Content Optimizer components aren't supported in Message steps, so the Liquid aborts in Message steps.
- After a Content Optimizer step is launched, you can't change which components are being tested, the content of existing active variants, or the optimization event. For SMS, MMS, and RCS steps, the subscription group and message type also can't be changed.
- [Seed Groups](https://www.braze.com/docs/user_guide/administer/global/user_management/internal_groups#seed-groups) don't receive copies from Content Optimizer steps. You can still select a Seed Group on **Send Settings**. The seed copy for that step aborts because Content Optimizer component values aren't included in the seed send. Other steps with email as the messaging channel in the Canvas can still send seed copies.

## Analytics

To review performance, open the step-level analytics panel to see metrics by content variant and overall combination performance. The Content Optimizer step uses the [same analytics as the Message step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step#analytics).

If you've updated the step after launch, the send allocation chart marks when each content edit occurred. Data from deactivated variants is retained and remains viewable in the analytics panel, so you can compare performance across the full lifetime of the step.

![Content Optimizer analytics for three buttons and the percentage of allocation of sends, which trend upwards.](https://www.braze.com/docs/assets/img/content_optimizer/content_optimizer_analytics.png?9f929445053f95a031ecb05e67769bc2)

### Performance by component

The **Performance by component** section displays the performance for each component in the Content Optimizer step. The **Component** column matches the content component you’re testing (for example, **Subject line** or **Primary CTA**). The **Identifier** column matches the identifier for this variant in the **Content Optimizer Settings** tab.

The unique opens and clicks are captured within seven days of sending a message. Which columns you see depends on your channel and selected optimization event.

| Metric | Description |
| --- | --- |
| Sends | The number of sends attributed to this variant for that component in this step, using the same step-level send counting as [*Sends*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#sends) in the [Performance by combination](#performance-by-combination) table. |
| Opens | When this column appears for your channel, the number of **unique** opens for this variant within seven days of send. See [*Unique Opens*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#unique-opens). |
| Open rate | When this column appears, the percentage of sends for this variant that logged at least one qualifying unique open within seven days. |
| Clicks | The number of **unique** clicks for this variant within seven days of send. See [*Total Clicks*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#total-clicks), [*Unique Clicks*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#unique-clicks), and [Step 5: Select optimization event](#step-5-select-optimization-event). |
| Click rate | The percentage of sends for this variant that logged at least one qualifying unique click within seven days, using the same step window as the [Performance by combination](#performance-by-combination) table. For more information, see [Why step analytics differ from general analytics](#why-step-analytics-differ-from-general-analytics). |
| Reads | When this column appears (for example, for RCS when you optimize for reads), counts when a consumer reads the message with read receipts enabled. See [*Reads*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#reads). |
| Read rate | The percentage of sends for this variant that resulted in a read among users with read receipts on. See [*Read Rate*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#read-rate). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Performance by component metrics" }

![Content Optimizer Performance by component analytics with separate tables per component, listing sends, clicks, and click rate for each variant.](https://www.braze.com/docs/assets/img/content_optimizer/analytics_performance_by_component.png?4ad9ed8f3bfe2a05e5cb468b23883fc6)

### Performance by combination

The **Performance by combination** section displays the performance for each combination in the Content Optimizer step. Combinations are the mix of variants that define this row—one selected variant from each content component you’re testing (for example, a subject line paired with a primary CTA).

The unique opens and clicks are captured within seven days of sending a message. The columns you see depend on your channel and selected optimization event.

| Metric | Description |
| --- | --- |
| Sends | The total number of messages sent from this step using this combination. Counts follow the same general meaning as [*Sends*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#sends), scoped to each combination. |
| Opens | The number of unique opens for this combination within seven days of send. For how unique opens are defined for email, see [*Unique Opens*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#unique-opens). |
| Open rate | The percentage of sends for this combination that logged at least one qualifying unique open within seven days. |
| Clicks | The number of unique clicks for this combination within seven days of send. For how Braze defines clicks by channel, see [*Total Clicks*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#total-clicks) and [*Unique Clicks*](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#unique-clicks). |
| Click rate | The percentage of sends for this combination that logged at least one qualifying unique click within seven days. Because Content Optimizer uses the step’s seven-day, de-duplicated counts, this rate may not match click rates in general campaign analytics. For more information, see [Why step analytics differ from general analytics](#why-step-analytics-differ-from-general-analytics). |
| [Reads](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#reads) | When this column appears (for example, for RCS when you optimize for reads), counts when a consumer reads the message with read receipts enabled. |
| [Read rate](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#read-rate) | When this column appears, the percentage of sends for this combination that resulted in a read among users with read receipts on. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Performance by combination metrics" }

![Content Optimizer Performance by combination analytics table with sends, clicks, and click rate for each content combination.](https://www.braze.com/docs/assets/img/content_optimizer/analytics_performance_by_combination.png?a2c1bf628e18190a935a47691c797e1f)

### Why step analytics differ from general analytics

Reasons that analytics in the Content Optimizer step differ from the **Analytics** section include:

- Push sends are de-duplicated for sends to the same user on different devices.
- In general, clicks and opens are de-duplicated to be unique for each user. 
- Only clicks and opens that happen within seven days of sending a message are counted in the Content Optimizer step.

### View variants on a user profile

To see which variants an individual user received, open their user profile and go to the **Messaging History** tab. On the send event row for a Content Optimizer step, the table shows the component variants that were sent to that user. For more information, see [Messaging History tab](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles#messaging-history-tab).

### Compare steps in Report Builder

To compare performance across more than one Content Optimizer step, create a report and select **Canvas Step with Canvas Optimizer**. The report shows step performance by component and by combination for the steps you include, whether those steps are in the same Canvas or in different Canvases. For more information, see [Report Builder](https://www.braze.com/docs/user_guide/analytics/reports/report_builder).

## Troubleshooting

| Issue | Description | Fix |
| --- | --- | --- |
| Missing Liquid tags | If you add a content component (such as Subject or CTA) but don’t insert the corresponding Liquid tag into your base message, you’ll see: <br>- A warning on the **Content Optimizer Settings** tab <br>- An error on the **Messaging Channels** tab | Copy the Liquid snippet shown under each component in the **Content Optimizer Settings** tab and paste it into the appropriate part of your message. |
| Orphaned Liquid tags | If you delete a content component but leave its Liquid tag in the base message, the message may not render as expected when sent. | Remove any unused `message_component` tags from your base message before launching. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Troubleshooting" }
