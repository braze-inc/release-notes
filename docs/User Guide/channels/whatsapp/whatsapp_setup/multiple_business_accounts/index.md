# Multiple WhatsApp accounts and phone numbers

> You can add multiple WhatsApp connections and subscription groups (and phone numbers) to each workspace. <br><br>Each subscription group is connected to one unique phone number within a workspace, so you can't connect the same phone number to multiple subscription groups in the same workspace or connect multiple phone numbers to a subscription group.

**Note:**


Meta separates the phone number (WhatsApp account) from templates, billing, and webhooks (Messaging account). For an overview, see [WhatsApp accounts and Messaging accounts](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_accounts_and_messaging_accounts).



## Multiple WhatsApp connections 

Having multiple WhatsApp connections is useful if you want to send WhatsApp messages to users in a Braze workspace that has multiple brands. Each connection operates separately in WhatsApp and has its own Messaging account for templates, billing, and related settings.

WhatsApp accounts that are nested within the same Meta Business Manager also share user access permission management and catalogs (not yet supported on Braze).

![Diagram of the Braze and WhatsApp ecosystem, showing how workspaces and WhatsApp connections relate: you can connect one subscription group to one phone number, multiple Messaging accounts to one workspace, and one workspace to multiple Meta Business Portfolios.](https://www.braze.com/docs/assets/img/whatsapp/whatsapp_braze_ecosystem.png?c48a73269371621db9598eb8dd726651) 

### Adding a WhatsApp connection

You can add up to 10 WhatsApp connections per workspace. The WhatsApp accounts can be nested in different Meta Business Managers. To add a connection:

1. Go to **Technology Partners** > **WhatsApp** and select **Add WhatsApp Business Account**. 

![WhatsApp Messaging Integration section with options to add a business account or add a subscription group and number.](https://www.braze.com/docs/assets/img/whatsapp/multiple_wabas.png?432027085b74a6da96800d095f97bb7e)

{: start="2"}
2. Go through the sign-up workflow. For a detailed step-by-step walkthrough, refer to [WhatsApp embedded signup](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/embedded_signup).

**Important:**


Any phone number you connect must meet [Meta's phone number requirements](https://developers.facebook.com/docs/whatsapp/cloud-api/phone-numbers).



## Multiple subscription groups and phone numbers

You can add multiple [subscription groups](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/subscription_groups) under the same Messaging account. Each subscription group is tied to one sending phone number, and each phone number appears as a separate WhatsApp chat to users.

Phone numbers on the same Messaging account can differ in display name, status, and quality rating. Shared scope varies:

- **Message templates:** Shared by every phone number on the same Messaging account. Not shared across Messaging accounts or providers.
- **Messaging limits:** Shared at the business portfolio level across providers on a number.
- **Throughput:** Shared at the phone-number level across providers on that number.

### Adding a subscription group and phone number

You can add up to 20 subscription groups (and sending phone numbers) per Messaging account. To add a subscription group and phone number:

1. Go to **Technology Partners** > **WhatsApp** and select **Add Subscription Group and Number**.

![WhatsApp Messaging Integration section with options to add a business account or add a subscription group and number.](https://www.braze.com/docs/assets/img/whatsapp/multiple_wabas.png?432027085b74a6da96800d095f97bb7e)

{: start="2"}
2. Go through the sign-up workflow. <br><br> When Meta asks you to select your WhatsApp account, select your existing WhatsApp account and add a new phone number. The number must meet Meta's phone number requirements.

### Removing a subscription group and phone number 

1. Go **Audience** > **Subscriptions** and archive the subscription group.
2. Go to your Meta Business manager and delete the phone number.
