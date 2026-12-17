# Multiple WhatsApp accounts and phone numbers

> You can add multiple Messaging account connections and subscription groups (and phone numbers) to each workspace. <br><br>Each subscription group is connected to one unique phone number within a workspace, so you can't connect the same phone number to multiple subscription groups in the same workspace or connect multiple phone numbers to a subscription group.

**Note:**


Meta separates the phone number (WhatsApp account) from templates, billing, and webhooks (Messaging account). For Meta's account model, see [WhatsApp accounts and Messaging accounts](https://developers.facebook.com/documentation/business-messaging/whatsapp/whatsapp-business-accounts). For how that maps in Braze, see [WhatsApp accounts and Messaging accounts](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/whatsapp_accounts_and_messaging_accounts).



## Multiple Messaging account connections 

Having multiple Messaging account connections is useful if you want to send WhatsApp messages to users in a Braze workspace that has multiple brands. In Braze, each connection maps to a Messaging account (templates, billing, and webhooks). Each sending phone number is a WhatsApp account that Meta associates with that Messaging account.

Connections nested within the same Meta business portfolio also share user access permission management. Product catalogs live on the WhatsApp account (not yet supported on Braze).

### Adding a Messaging account connection

You can add up to 10 Messaging account connections per workspace. The connections can be nested in different Meta business portfolios. To add a connection:

1. Go to **Technology Partners** > **WhatsApp** and select **Add WhatsApp Business Account**. 

![WhatsApp Messaging Integration section with options to add a business account or add a subscription group and number.](https://www.braze.com/docs/assets/img/whatsapp/multiple_wabas.png?432027085b74a6da96800d095f97bb7e){: width="1796" height="678"}

{: start="2"}
2. Go through the sign-up workflow. Embedded Signup creates a WhatsApp account for the phone number and a Messaging account for Braze. For a detailed step-by-step walkthrough, refer to [WhatsApp embedded signup](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/embedded_signup).

**Important:**


Any phone number you connect must meet [Meta's phone number requirements](https://developers.facebook.com/docs/whatsapp/cloud-api/phone-numbers).



## Multiple subscription groups and phone numbers

You can add multiple [subscription groups](https://www.braze.com/docs/user_guide/channels/whatsapp/whatsapp_setup/subscription_groups) under the same Messaging account connection. Each subscription group is tied to one sending phone number (a WhatsApp account), and each phone number appears as a separate WhatsApp chat to users.

Phone numbers associated with the same Messaging account can differ in display name, status, and quality rating. Shared scope varies:

- **Message templates:** Shared by every phone number on the same Messaging account. Not shared across Messaging accounts or providers.
- **Messaging limits:** Shared at the business portfolio level across providers on a number.
- **Throughput:** Shared at the phone-number level across providers on that number.

### Adding a subscription group and phone number

You can add up to 20 subscription groups (and sending phone numbers) per Messaging account. To add a subscription group and phone number:

1. Go to **Technology Partners** > **WhatsApp** and select **Add Subscription Group and Number**.

![WhatsApp Messaging Integration section with options to add a business account or add a subscription group and number.](https://www.braze.com/docs/assets/img/whatsapp/multiple_wabas.png?432027085b74a6da96800d095f97bb7e){: width="1796" height="678"}

{: start="2"}
2. Go through the sign-up workflow. <br><br> Select the Messaging account for this Braze connection, then add a new phone number. Meta creates a WhatsApp account for that number. The number must meet Meta's phone number requirements.

### Removing a subscription group and phone number 

1. Go **Audience** > **Subscriptions** and archive the subscription group.
2. Go to your Meta Business manager and delete the phone number.
