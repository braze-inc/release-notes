# Dataships

> [Dataships](https://www.dataships.io) is the direct marketing consent engine for modern commerce. Dataships optimizes every surface where direct marketing consent is collected, helping brands grow email, SMS, and WhatsApp audiences, stay compliant with relevant laws everywhere they sell, and understand the impact marketing consent has on their business. It increases marketing consent rates at checkout while keeping every opt-in compliant with global privacy laws, including GDPR, ePrivacy, and CASL.

_This integration is maintained by Dataships._

## About the integration

The Braze and Dataships integration syncs email marketing opt-ins from the Dataships checkout widget to Braze. For each opted-in shopper, Braze sets the email subscription state on the user profile and records the original consent date. Unsubscribes that happen in Braze are sent back to Dataships through a webhook campaign, so consent records stay accurate in both platforms.

The integration currently supports the email channel.

## Prerequisites {#prerequisites}

Before you start, you need the following:

| Requirement | Description |
| --- | --- |
| Dataships account | A [Dataships](https://www.dataships.io) account connected to your Shopify store. |
| Braze REST API key | A Braze REST API key with the following permissions:<br><br>{::nomarkdown}<ul><li>User data: <code>users.track</code>, <code>users.export.ids</code>, <code>users.export.segment</code>, <code>users.delete</code></li><li>Email: <code>email.unsubscribe</code>, <code>email.hard_bounces</code>, <code>email.status</code></li><li>Analytics: <code>campaigns.list</code>, <code>segments.list</code>, <code>purchases.revenue_series</code>, <code>purchases.quantity_series</code></li><li>SMS and WhatsApp: <code>subscription.status.get</code>, <code>subscription.status.set</code>, <code>subscription.groups.get</code>, <code>sms.invalid_phone_numbers</code>, <code>sms.invalid_phone_numbers.remove</code></li></ul>{:/}<br>Create this key in the Braze dashboard from **Settings** > **APIs and Identifiers**. |
| Braze REST endpoint | [Your REST endpoint URL](https://www.braze.com/docs/api/basics#endpoints). Your endpoint depends on the Braze URL for your instance. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Prerequisites" }

**Important:**


Braze API keys can't be edited after they're created. Select every permission listed in the [Prerequisites](#prerequisites) table when you create the key. If a permission is missed, create a new key and enter it in Dataships again. The SMS and WhatsApp permissions are included so you won't need a new key if Dataships adds support for those channels.



## Use cases

- Grow your email audience in Braze with shoppers who opt in at Shopify checkout through the Dataships widget.
- Segment on the original date each shopper gave consent, even for subscribers migrated from another platform.
- Keep consent records in sync when a user unsubscribes in Braze.
- A/B test consent capture at checkout, with the results synced to Braze as single opt-in email subscribers.

## Integration

### Step 1: Create a Braze API key

1. In Braze, go to **Settings** > **APIs and Identifiers** > **API Keys**.
2. Select **Create API Key** and name it `Dataships`.
3. Under **Permissions**, select every permission listed in [Prerequisites](#prerequisites).
4. Select **Save API Key** and copy the key.
5. From the same page, copy your REST endpoint (for example, `https://rest.iad-03.braze.com`).

### Step 2: Connect Braze in Dataships

1. In Dataships, go to **Integrations** > **Marketing Platforms**.
2. Find the Braze card and select **Install**.
3. In the **Authentication** section, enter your REST endpoint and API key.
4. Select **Submit**.

After saving, the API key is masked and the **Authentication** section shows as enabled.

### Step 3: Set up the subscription change webhook

Braze doesn't allow third parties to register a webhook on your behalf, so you'll create a webhook campaign in your Braze workspace that sends email subscription changes to Dataships.

In Dataships, go to **Braze Email Settings** > **Subscription Change Webhook**. Your webhook URL and account token are pre-filled. Complete one of the following options:

- Option 1 (recommended): Copy the instructions from the Dataships Control Panel and paste them into [BrazeAI Operator](https://www.braze.com/docs/user_guide/brazeai/operator), which builds the campaign for you.
- Option 2: Follow the step-by-step instructions in the Dataships Control Panel to build the webhook campaign yourself.

Before launching the campaign, confirm the following settings:

| Setting | Value |
| --- | --- |
| Re-eligibility | Under **Delivery Controls**, allow users to become re-eligible after 1 minute. |
| Conversion event | Add **Starts Session** as a conversion event. |
| Request body | The four body properties, including Liquid tags, must match the Dataships instructions exactly. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Webhook campaign settings" }

**Warning:**


If re-eligibility is left at the default setting, users who change their subscription status more than once won't re-enter the campaign, and those unsubscribes won't reach Dataships. No error is shown in either platform when this happens.



When testing the campaign, select a real user from your workspace. Tests sent without a user selected return a blank result.

### Step 4: Activate the email channel

In Dataships, return to the Braze **Configuration** screen and go to the **Email Configuration** section:

- If the button reads **Onboard with Email**, select it and confirm to begin onboarding.
- If the button reads **Go-live with Email**, select it and confirm to activate the integration.

If neither button appears, your email channel is already active.

## Data mapping

Braze stores subscription status on the user profile rather than in lists, so no lists or segments need to be created. Dataships sets the user's email subscription state and adds the following custom attributes:

| Attribute | Data type | Description |
| --- | --- | --- |
| `dataships_source` | String | Identifies the profile as one synced by Dataships. |
| `dataships_email_consented_at` | Time | The date and time Dataships captured the user's email consent. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Data mapping" }

**Note:**


Braze records its own timestamp when a user's subscription state changes, and this timestamp can't be backdated. Use `dataships_email_consented_at` to segment on a user's original consent date.



## Uninstalling the integration

To disconnect Braze, go to **Integrations** > **Marketing Platforms** in Dataships, select the trash icon on the Braze card, and select **Uninstall** to confirm.

Uninstalling stops Dataships from syncing new contacts to Braze. Existing Braze user profiles aren't changed or deleted. You may also want to stop the subscription change webhook campaign in Braze.

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| Unsubscribes aren't reaching Dataships | Confirm the webhook campaign is launched and not saved as a draft, re-eligibility is set to 1 minute, and the request body properties match the Dataships instructions exactly. |
| The webhook campaign can't be launched | Braze requires a conversion event on campaigns with a control group. Add **Starts Session** under **Conversion Events**. |
| A test send returns a blank result | Re-run the test with a real user from your workspace selected. |
| A permission is missing from the API key | Braze API keys can't be edited. Create a new key with all the required permissions and enter it in Dataships again. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Troubleshooting" }

For further help, contact [Dataships support](https://learn.dataships.io/kb-tickets/new) or see [Connecting and configuring Braze](https://learn.dataships.io/connecting-configuring-braze).
