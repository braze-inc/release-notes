# Litecard

> [Litecard](https://litecard.com) helps you create and manage Apple Wallet, Google Wallet, and Samsung Wallet passes—such as loyalty cards, membership cards, and coupons—and distribute them through Braze email, SMS, in-app messages, campaigns, and Canvases.

_This integration is maintained by Litecard._

## About the integration

The Braze and Litecard integration connects Litecard to your Braze workspace so you can:

- Write wallet pass links and status onto Braze user profiles as custom attributes
- Trigger campaigns and Canvases from pass lifecycle events (created, downloaded, or removed)
- Create and update passes from a Braze webhook step, including wallet lock-screen push notifications
- Segment users by whether a pass is currently in their wallet

You complete setup in the Litecard dashboard. No Braze-side development is required. Add your Braze REST endpoint and API key, map your fields, and choose how profiles are matched. Litecard then creates or updates Braze profiles when passes are issued and keeps pass links and status in sync.

For Litecard's full setup walkthrough, see [Integrate Apple & Google Wallet passes in Braze](https://litecard.com/docs/integrate-apple-google-wallet-passes-in-braze/).

## Use cases

- Send an Apple Wallet, Google Wallet, or Samsung Wallet pass in a welcome email or SMS using Liquid personalization
- Start a Canvas when a pass is created, added to a wallet, or removed
- Segment members by pass status and re-engage users who remove their pass
- Update points, tiers, and offers on a pass from a Canvas webhook step
- Send wallet push notifications from Braze when a pass updates (for example, points top-up or tier change)

## Prerequisites

Before you start, you need the following:

| Prerequisite | Description |
| --- | --- |
| Litecard account | A Litecard account with a pass template and sign-up form. |
| Braze REST API key | A Braze REST API key with `users.track`, `campaigns.list`, and `canvas.list` permissions. <br><br>If Litecard triggers a Braze API-triggered campaign or Canvas after the profile update, also include `campaigns.trigger.send` or `canvas.trigger.send`. <br><br>Create this key in the Braze dashboard from **Settings** > **APIs and Identifiers** > **API Keys**. |
| Braze REST endpoint | [Your REST endpoint URL](https://www.braze.com/docs/api/basics#endpoints). Your endpoint depends on the Braze URL for your instance. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Prerequisites" }

## Integration

### Step 1: Connect Braze in Litecard

1. In the Litecard dashboard, open the form on your pass template.
2. Go to **Integrations** and select **Braze**.
3. Select your Braze REST endpoint, paste your API key, and validate the connection.

Litecard loads your campaigns and Canvases from Braze after the key validates. Complete validation before you continue setup.

### Step 2: Choose how profiles are matched

By default, Litecard matches each pass to a Braze profile by email address. You can match on an external ID from a Litecard field instead, such as a member number.

If a matching Braze profile does not exist yet, Litecard creates one.

**Note:**


If you plan to update passes from a Braze webhook, match profiles on an external ID rather than email. The `externalId` you send from Braze must match the pass `externalId` in Litecard. Otherwise, the update does not find the correct pass. Litecard also offers a no personal information (No PI) option that matches on an external ID only, so personal information does not need to be stored in Litecard.



### Step 3: Map your fields

Choose which Litecard fields are written to the Braze profile and name the custom attribute for each one. Default attribute names look like this:

| Litecard field | Braze custom attribute (default) |
| --- | --- |
| Apple Wallet link | `Apple Wallet Link` |
| Google Wallet link | `Google Wallet Link` |
| QR code link | `QR Code` |
| Litecard ID | `Litecard Id` |
| `barcodeValue` | Map to a Braze custom attribute of your choosing |
| `downloadId` | Map to a Braze custom attribute of your choosing |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Step 3: Map your fields" }

Attribute names are configurable in Litecard. Use the names you configure when you write Liquid in Braze.

### Step 4: Turn on wallet status

Litecard can keep a profile attribute up to date as the pass is added to or removed from a wallet. By default:

- `litecard_pass_status` stores the current wallet status
- `litecard_pass_status_updated_at` stores the time of the change

In Litecard, choose whether status is stored as:

- A boolean (whether the pass is currently in a wallet), or
- A string (`ACTIVE` or `INACTIVE`)

The format you choose affects how you build segment filters in Braze. Use these attributes to segment users who have or have not saved the pass.

### Step 5: Choose who sends the pass

You can:

- Let Litecard send the pass invitation (email or SMS), while Braze receives the profile updates and events
- Switch the sender to Braze and distribute the pass from your own campaign or Canvas
- Select a Braze API-triggered campaign or Canvas in Litecard, and Litecard triggers it automatically once the profile is updated

If Braze sends the invitation, Litecard does not send its own email or SMS. Make sure your Braze campaign or Canvas is live before you issue passes. The third option is why the Litecard API key may need `campaigns.trigger.send` or `canvas.trigger.send`.

## Events Litecard sends to Braze

Litecard can send the following custom events to Braze. Use them to trigger action-based campaigns and Canvases. You can rename the events or turn any of them off in Litecard.

| Event | When it is sent |
| --- | --- |
| `ltc_card_created` | A pass is created |
| `ltc_card_downloaded` | The pass is added to Apple Wallet, Google Wallet, or Samsung Wallet |
| `ltc_card_removed` | The pass is removed from the wallet |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Events Litecard sends to Braze" }

According to Litecard, each event can include the Apple Wallet link, Google Wallet link, QR code link, Litecard ID, and download ID. Confirm the exact event property names in your Litecard workspace before you reference them in Liquid or entry criteria.

## Add the wallet pass to a Braze message

After the links are on the profile, reference them in email, SMS, or in-app messages with Liquid. Use the custom attribute names you mapped in Litecard.


```liquid
{{custom_attribute.${Apple Wallet Link}}}
{{custom_attribute.${Google Wallet Link}}}
```


Place each link behind the official Add to Apple Wallet and Add to Google Wallet badge artwork so customers can save the pass in one tap. For badge assets, see Litecard's [Add to Apple Wallet & Google Wallet button artwork](https://litecard.com/docs/apple-wallet-and-google-wallet-button-artwork-guide/) guide.

## Create and update passes from a Braze Canvas

To create or update a pass from Braze, add a webhook step to your Canvas (or webhook campaign) that points to your Litecard listener endpoint from the Litecard dashboard.

1. Create a webhook campaign or Canvas webhook step in Braze.
2. Set the webhook URL to your Litecard listener endpoint.
3. Set the request headers to:
   - `x-api-key`: your Litecard API key
   - `Content-Type`: `application/json`
4. Identify the pass with `externalId` (your customer ID) or `cardId` (the Litecard pass ID), and include the fields you want on the pass.

A new pass is created only when the request includes every required field on the pass template. Otherwise, the request updates an existing pass with that ID. Add `$pnTitle` and `$pnMessage` to include a wallet push notification with the update.

### Example request body

Field names come from your Litecard pass template, so yours may differ.


```json
{
  "externalId": "{{${user_id}}}",
  "firstName": "{{${first_name}}}",
  "points": "1250",
  "$tier": "Gold",
  "$pnTitle": "Points added",
  "$pnMessage": "You earned 50 points"
}
```


| Field | Description |
| --- | --- |
| `externalId` | Your customer ID. Use this or `cardId` to identify the pass. |
| `cardId` | The Litecard pass ID. An alternative to `externalId` when you already have the Litecard ID. |
| Pass template fields | Dynamic fields from your Litecard template (for example, `firstName`, `points`). |
| `$tier` | Reserved key for the pass tier. The value must match a tier set up on the Litecard template. |
| `$status` | Optional reserved key. Set to `ACTIVE`, `INACTIVE`, or `DELETED`. `$status: "DELETED"` deletes the pass. |
| `$cardExpiry` / `$timestamp` | Optional reserved keys. Both use ISO 8601 datetime values. |
| `$pnTitle` / `$pnMessage` | Optional wallet push notification title and message. A push sends only when both are present. |
| `$pnGoogleMessage` | Optional. Sends a different message to Google Wallet users. |
| `$pnSendAt` / `$pnExpiresAt` | Optional. Schedule when the notification sends and when it expires. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Example request body" }

Push notifications can also include links, so you can send customers to a page or offer from the notification.

**Important:**


Keep the Litecard API key server-side. Do not put it in client-side code or a public repository.



For the full request format, see Litecard's [Webhook Integration Guide](https://litecard.com/docs/mobile-wallet-webhook-integration/).

## Considerations

- Validate the Braze API key in Litecard before you finish field mapping or sender settings. Litecard loads campaigns and Canvases only after the key connects.
- Select the REST endpoint that matches your Braze instance, or validation fails.
- The Braze integration is set up per Litecard pass template. If you run more than one program, connect each template separately.
- If Braze sends the pass invitation, launch the Braze campaign or Canvas before you start issuing passes from Litecard.
- Wallet push notifications from a pass update do not require a separate Braze push opt-in or app download. Confirm delivery behavior and platform support with Litecard for your use case.

## Test before you launch

1. Create a test pass with your own email address.
2. Confirm the Braze profile has the wallet links and pass status attributes.
3. Confirm the three Litecard events arrive in Braze.
4. Send yourself a Braze message and add the pass to your phone.
5. Confirm the status attribute updates when you add and remove the pass.

## Troubleshooting

### The API key does not validate in Litecard

- Confirm the key includes the permissions listed in [Prerequisites](#prerequisites).
- Confirm you selected the correct [Braze REST endpoint](https://www.braze.com/docs/api/basics#endpoints) for your instance.

### Pass links are missing from Braze messages

- Confirm field mapping in Litecard and that the Liquid attribute names match those mapped attributes exactly.
- Confirm a pass has been created for the test user and that Litecard successfully wrote attributes through `users.track`.

### Litecard returns `INVALID_MAPPING_PROPERTY`

Custom attribute names can't start with `$` or be `email`, `external_id`, `phone`, `braze_id`, or `user_alias`. Litecard rejects these mappings with `INVALID_MAPPING_PROPERTY`. Choose a different attribute name in the Litecard field mapping.

For additional help, contact Litecard at [support@litecard.com](mailto:support@litecard.com).
