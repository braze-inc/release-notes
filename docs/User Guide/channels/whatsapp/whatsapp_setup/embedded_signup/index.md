# WhatsApp embedded signup

> Use embedded signup to connect Braze to a WhatsApp account through Meta's hosted signup flow.

The WhatsApp embedded signup workflow opens when you first [integrate WhatsApp](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup) into your Braze workspace, and when you [add a WhatsApp account or phone number](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/subscription_groups) to an existing integration.

**Note:**


You can add [multiple WhatsApp connections](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/multiple_business_accounts) to a Braze workspace. However, each Messaging account can be added to only one Braze workspace. For how WhatsApp accounts and Messaging accounts relate, see [WhatsApp accounts and Messaging accounts](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_accounts_and_messaging_accounts).



## Accessing the workflow

1. Go to **Partner Integrations** > **Technology Partners**.
2. Search for and select **WhatsApp**.
3. Select the option that matches your use case:
   - **First-time integration:** Select **Begin Integration**.
   - **Additional account or number:** On the **WhatsApp Messaging Integration** page, select **Add account or number** or **Add WhatsApp Business Account**.

The Meta embedded signup flow is the same after you launch it from either entry point. Your workspace may also show integration tabs, such as **Native Integration** or **BYO Connector - Infobip**, depending on your configuration. Select the tab that matches your setup before you begin.

## Prepare for signup

When you select **Begin Integration**, Braze opens an onboarding window. Review each slide, then select **Begin Integration** again to launch Meta embedded signup.

Before you start, prepare the following:

- **Meta Business Manager access:** Most companies use Meta Business Manager to manage Facebook Pages, Ads, and related business assets. If you don't have access, ask an admin to grant permissions or create a Business Manager account during signup.
- **Phone number:** Use a number that meets [Meta's WhatsApp phone number requirements](https://developers.facebook.com/docs/whatsapp/phone-numbers). You'll receive a one-time verification code by text message or phone call during signup.

**Important:**


You'll only complete the initial embedded signup once per integration path, so enter your business details as accurately as possible.



## WhatsApp embedded signup workflow {#whatsapp-embedded-signup-workflow}

After Braze launches Meta embedded signup, sign in with a Meta account that has access to your company's Business Manager. Meta hosts the signup screens; Braze doesn't control their layout or labels.

**Note:**


Meta may change embedded signup screens without notice. If the workflow differs from this article, follow Meta's prompts and refer to [Meta's embedded signup documentation](https://developers.facebook.com/docs/whatsapp/embedded-signup/embed-the-flow).



In general, Meta guides you through:

1. **Sign in and grant permissions.** Authenticate with Meta and allow Braze to connect to your WhatsApp account.
2. **Select your business portfolio.** Connect the Business Manager portfolio that should own the WhatsApp account. If you don't see the portfolio you expect, confirm your Meta permissions.
3. **Connect or create a WhatsApp account.** Create a new account or select the WhatsApp account that already holds your phone number. If the number is already used with another provider, you can [share that WhatsApp account with Braze](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_phone_numbers/migrate_a_phone_number) instead of moving the number.
4. **Provide business and display details.** Enter the account name, display name, and category Meta requests for your WhatsApp account.
5. **Verify your phone number.** Add the number you want to use for WhatsApp messaging and complete verification by text message or phone call.

When Meta finishes embedded signup, control returns to Braze.

## Complete the Braze integration

After embedded signup, Braze runs setup steps automatically. On the **WhatsApp Messaging Integration** page, you may see progress messages such as **Sign-up flow completed, integration with WhatsApp in progress** while Braze does the following:

- Retrieves your Messaging account ID and phone numbers from Meta
- Adds the Braze system user to your WhatsApp account
- Registers phone numbers and subscribes to webhook events
- Creates a Braze [subscription group](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/subscription_groups) for each connected number

Wait until integration completes before you send messages. If setup fails, review the error on the integration page and see [WhatsApp setup](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup) for general guidance.

## Troubleshooting 

### Ineligible phone number selection

During Meta embedded signup, a phone number may appear as **Ineligible**. Meta blocks a phone number from selection until the number is free to connect to Braze. The following table describes the different reasons a number could be blocked, and how to unblock the number.

| Cause | Fix |
| --- | --- |
| Number still registered to another Meta developer app | In the [Meta for Developers](https://developers.facebook.com/) dashboard, open the app where the WhatsApp API was previously set up. Go to **WhatsApp** > **API Setup** (or **Getting Started**), find the phone number, and remove it from that app. If the number is live for another WhatsApp account, you may also need to remove it from that account in [WhatsApp Manager](https://business.facebook.com/latest/settings/whatsapp_account) before it becomes available. |
| WhatsApp account shared with another solution provider | Sharing a WhatsApp account with another provider is supported under Meta's newer account model. Confirm Braze has access to the Messaging account for your connection, then retry phone number selection. See [Use an existing WhatsApp phone number](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_phone_numbers/migrate_a_phone_number). |
| Braze partner access missing | If the WhatsApp account isn't shared with Braze yet, assign Braze as a partner when Meta prompts you during signup, then retry phone number selection. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Ineligible phone number causes and fixes" }

After you clear the conflicting registration or partner share, relaunch embedded signup from Braze and select the number again.

## Next steps

- [Acquire or use an existing WhatsApp phone number](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_phone_numbers/)
- [WhatsApp accounts and Messaging accounts](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_accounts_and_messaging_accounts)
- [Create a WhatsApp message](https://www.braze.com/docs/user_guide/channels/whatsapp/create_a_whatsapp_message)
- [Manage subscription groups](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/subscription_groups)
