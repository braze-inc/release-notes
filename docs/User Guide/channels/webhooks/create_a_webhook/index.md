# Create a webhook campaign

> Creating a webhook campaign or including a webhook in a multichannel campaign allows you to trigger non-app actions by providing other systems and applications with real-time information. 

You can use webhooks to send information to systems, such as Salesforce or Marketo, or to your backend systems. For example, you might want to credit your customers' accounts with a promotion after they've performed a custom event a certain number of times.

**Tip:**


To learn more about what webhooks are and how you can use them in Braze, check out [Webhooks](https://www.braze.com/docs/user_guide/channels/webhooks) before proceeding.



## Step 1: Choose where to build your message

Not sure whether your message should be sent using a campaign or a Canvas? Campaigns are better for single, targeted messaging campaigns, while Canvases are better for multi-step user journeys.




**Steps:**

1. Go to **Messaging** > **Campaigns** and select **Create Campaign**.
2. Select **Webhook**, or, for campaigns targeting multiple channels, select **Multichannel**.
3. Name your campaign something clear and meaningful.
4. (Optional) Add a description to describe how this campaign will be used.
5. Add [teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) and [tags](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/tags) as needed.
   * Tags make your campaigns easier to find and build reports out of. For example, when using the [Report Builder](https://www.braze.com/docs/user_guide/analytics/reports/report_builder), you can filter by particular tags.
6. Add and name as many variants as you need for your campaign. You can choose different webhook templates for each of your added variants. For more on this topic, refer to [Multivariate and A/B testing](https://www.braze.com/docs/user_guide/messaging/ab_testing).

**Tip:**


If all of the messages in your campaign are going to be similar or have the same content, compose your message before adding additional variants. You can then choose **Copy from Variant** from the **Add Variant** dropdown.






**Steps:**

1. [Create your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas) using the Canvas composer.
2. After you've set up your Canvas, add a step in the Canvas builder. Name your step something clear and meaningful.
3. Choose a [step schedule](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/delivery_and_entry_types) and specify a delay as needed.
4. Filter your audience for this step as necessary. You can further refine the recipients of this step by specifying segments and adding additional filters. Audience options will be checked after the delay at the time messages are sent.
5. Choose your [advancement behavior](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/cloning_canvases).
6. Choose any other messaging channels which you would like to pair with your message.





## Step 2: Build your webhook

You can choose to create a new webhook, use an existing template, or use one of our existing templates. Then, build your webhook in the **Compose** tab of the editor.

The **Compose** tab consists of the following fields:

- Languages
- Webhook URL
- HTTP method
- Request body

![The "Compose" tab with an example webhook template.](https://www.braze.com/docs/assets/img_archive/webhook_compose.png?50ea81f106ae80aeeab8889296098081)

### Languages {#internationalization}

You can send one webhook to users across multiple markets using [multi-language messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages). Translation is supported in the request body and the webhook URL.

To localize a webhook:

1. [Create the locales](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/multi_language_settings) you want to support in your workspace.
2. In the **Compose** tab, wrap only text you want translated with translation tags. For example, `{% translation greeting %}Hello!{% endtranslation %}`.
3. Select **Manage languages**, choose your locales, then add translations by uploading a CSV or using the [translations API](https://www.braze.com/docs/api/endpoints/translations).
4. Select **Multi-Language User** from the **Preview as User** dropdown to preview each locale before sending.

**Important:**


Wrap only human-readable values in translation tags. Never JSON keys, brackets, commas, or other structure. Translators may alter or remove special characters, which can produce a malformed request body that your endpoint rejects.



For a request body built with **JSON key-value pairs**, tag the value only:


```json
{
  "message_body": "{% translation order_ready %}Your order just arrived!{% endtranslation %}"
}
```


#### Localize the URL

If your endpoint differs by market, you can wrap part of the URL in translation tags. Keep the protocol (`https://`) outside the tags and don't include query parameters inside them. For details, see [Localize URLs](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages#localize-urls).

#### Webhook templates

Webhook templates support saved translations, so you can localize a template once and reuse it across campaigns and Canvas steps. You need the **Edit Webhook Templates** permission to add locales and translations to a template. See [Webhook templates](https://www.braze.com/docs/user_guide/messaging/templates/webhook_templates).

### Webhook URL

The webhook URL, or HTTP URL, specifies your endpoint. The endpoint is the place where you'll be sending the information that you're capturing in the webhook. 

If you'd like to send information to a vendor, the vendor should provide this URL in their API documentation. If you're sending information to your own systems, check with your development or engineering team to confirm you're using the correct URL. 

Braze only allows URLs that communicate over standard ports `80` (HTTP) and `443` (HTTPS).

#### Using Liquid

You can personalize your webhook URLs using [Liquid](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid). At times, certain endpoints may require you to identify a user or provide user-specific information as part of your URL. When using Liquid, make sure to include a [default value](https://www.braze.com/docs/developer_guide/analytics/setting_user_ids?tab=web) for each piece of user-specific information that you use in your URL.

### HTTP method

The HTTP method you should use varies depending on the endpoint to which you are sending information. In most cases, you'll use POST.

| HTTP method | Description |
| ----------- | ----------- |
| POST | Writes new information on the receiving server. This is the most common method used when sending data. |
| GET | Retrieves existing information, as opposed to writing new information. By definition, a GET request does not support a request body. |
| PUT | Updates information on the endpoint, replacing any existing information with what's in the request body. |
| DELETE | Deletes the resource in the HTTP URL. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="HTTP method" }

### Request body

The request body is the information that will be sent to the URL that you specified. You can  create the body of your webhook request with JSON key-value pairs or raw text.

#### JSON key-value pairs

JSON key-value pairs allow you to easily write a request for an endpoint that expects a JSON format. You can only use this with an endpoint that expects a JSON request. For example, if your key is `message_body`, the corresponding value might be `Your order just arrived!`. After you've entered your key-value pair, the composer will configure your request in JSON syntax, and a preview of your JSON request will automatically populate.

![Request body set to JSON key-value pairs.](https://www.braze.com/docs/assets/img/webhook_json_1.png?becf0ae2980f8d192ffab479cc8e4120)

You can personalize your key-value pairs using Liquid, such as including any user attribute, [custom attribute](https://www.braze.com/docs/developer_guide/analytics/setting_user_attributes?sdktab=swift), or [event property](https://www.braze.com/docs/user_guide/data/activation/events/custom_events) in your request. For example, you can include a customer's first name and email in your request. Be sure to include a [default value](https://www.braze.com/docs/developer_guide/analytics/setting_user_ids?tab=web) for each attribute.

#### Raw text

The raw text option gives you the flexibility to write a request for an endpoint that expects a body of any format. For example, you might use this to write a request for an endpoint that expects your request to be in XML format. 

Both [personalization](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid) and [translation tags](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages) are supported in raw text. Include personalization Liquid inside a translation tag. For more information, see [Liquid in translation tags](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages#liquid-in-translation-tags).

If your raw text body is JSON, Braze inserts the Liquid output as written. Add the [`json_escape` filter](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/advanced_filters#json-escape-or-string-escape-filter) to any Liquid tag inside a JSON string so that quotes, backslashes, and line breaks in the value don't make the JSON invalid. Keep the quotes around the tag, because `json_escape` doesn't add them.


```json
{
  "message": "{{event_properties.${message} | json_escape}}"
}
```


![An example of a request body with raw text using Liquid.](https://www.braze.com/docs/assets/img_archive/webhook_rawtext.png?bf17237fbbf1ba70de38934d6c262d4f)

If you set the `Content-Type` [request header](#request-headers-optional) to `application/x-www-form-url-encoded`, the request body must be formatted as a URL-encoded string. For example:


```
to={{custom_attribute.${example}}}&text=Your+order+just+arrived
```


![Request body with URL-encoded string.](https://www.braze.com/docs/assets/img_archive/webhook_rawtext_URL-encoded.png?046771a87fd7d2bb85315dceab3e81f8)

## Step 3: Configure additional settings

### Use a saved credential (optional)

Use a saved credential to authenticate a webhook without entering its password or token in the message. You can reuse basic authentication and token authentication credentials from **Settings** > **Credential Management** across webhook campaigns, Canvas steps, and webhook templates.

Credentials belong to one workspace. Create a credential in each workspace where you need it, including separate development, staging, and production workspaces.

To select an existing credential, you need "Manage App Group" or the relevant editing permission: "Edit Campaigns", "Edit Canvases", or "Edit Webhook Templates". To create, edit, or delete credentials, you need the "Manage App Group" permission. Ask your workspace administrator to grant it if needed.

1. In the **Compose** tab, enter an HTTPS webhook URL with a fixed hostname, such as `https://api.example.com/events`. You can use Liquid in the path or query parameters, but the hostname must be static to select a credential.
2. In **Credential**, select a saved credential. The list shows credentials whose allowed domain matches the URL's hostname, including credentials that allow a parent domain.
3. If you have permission to create credentials, select **Add credential** from the selector to create one. Select **Basic authentication** or **Token authentication**, enter a unique credential name and the authentication details, and select **Add credential**. The allowed domain is filled in from the webhook's hostname and can't be changed in this form.
4. Confirm the selected credential before saving or sending a test webhook.

If your hostname comes from Liquid or a Content Block, keep authentication in [Request headers](#request-headers-optional). To use a saved credential, change the URL to a fixed hostname and keep dynamic values in the path or query parameters.

Both credential types require an allowed domain for webhook use. A basic authentication credential without a domain can still be used for Connected Content, but it isn't available in the webhook selector. Check the **Available in** column on the **Credential Management** page to confirm whether a credential supports webhooks. For setup and domain examples, see [Authentication types](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call#authentication-types).

**Warning:**


A credential's allowed domain includes all of its subdomains. Use the most specific hostname your organization controls. A shared parent domain can allow another organization's subdomain to receive your credential. See [Choose an allowed domain](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call#choose-an-allowed-domain).



Braze applies the saved authentication when sending the request. Basic authentication supplies the `Authorization` header. Token authentication supplies the headers saved in the credential. If you manually enter a header with the same name, the saved credential's value takes precedence. Header names are case-insensitive.

If you change the URL so the selected credential no longer matches, the composer clears the selection. Select a matching credential again before saving. Braze also validates the credential and the rendered destination URL at send time. An invalid credential or disallowed destination prevents the webhook from being sent.

To update or remove a saved credential, see [Manage saved credentials](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call#manage-saved-credentials).

### Preview saved credentials

The webhook preview shows the rendered URL, body, and manually entered request headers. It omits the selected credential reference and the authentication headers supplied by that credential, rather than showing masked values. Braze applies the saved credential when sending a test or live webhook.

In the composer, users without "Manage App Group" or the relevant editing permission see **Hidden** in the disabled **Credential** selector when a credential is selected. They can't view or change the selection.

### Masked credentials

If you can view a webhook campaign, Canvas, or webhook template but can't edit it, credential values appear as `*************`. Braze masks:

- Values of request headers, request body keys, and URL query parameters whose names identify a credential, such as `Authorization`, `api_key`, `access_token`, `client_secret`, or `password`
- The username and password in a URL, such as `https://user:password@example.com`
- The secret path in Slack, Discord, Microsoft Teams, and Zapier webhook URLs

Header names, body keys, and other values stay visible. Users who can edit the campaign, Canvas, or template see the original values. Editing requires "Edit Campaigns" for campaigns, "Edit Canvases" for Canvases, or "Edit Webhook Templates" for webhook templates.

If you save a webhook that still contains the mask, Braze rejects the save and asks you to re-enter the value.

To keep a secret out of the composer, use a [saved credential](#use-a-saved-credential-optional).

### Request headers (optional)

Certain endpoints may require that you include headers in your request. In the **Compose** section of the composer, you can add as many headers as needed.

![Request header examples for "Authorization" key and "Content-type" key.](https://www.braze.com/docs/assets/img_archive/webhook_request_headers_example.png?4715c97a5b7a3437fa7555e4f8ec8298)

Common request headers are [`Content-Type`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) specifications (which describe what type of data to expect in the body, such as XML or JSON) and [`Authorization`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) headers that contain your credentials with your vendor or system.

**Note:**


HTTP header names are case-insensitive per [RFC 7230, section 3.2 ("Each header field consists of a case-insensitive field name")](https://datatracker.ietf.org/doc/html/rfc7230#section-3.2). If your receiving endpoint or any intermediate services (such as CDNs) transform header casing, this won't affect header processing—`Content-Type`, `content-type`, and `CONTENT-TYPE` are all treated identically.

 

Content type specifications must use the key `Content-Type`. Common values are `application/json` or `application/x-www-form-urlencoded`.

Authorization headers must use the key `Authorization`. Common values are  `Bearer {{YOUR_TOKEN}}` or `Basic {{YOUR_TOKEN}}`  where `YOUR_TOKEN` is the credentials provided by your vendor or system. Users who can't edit the webhook see the token masked. For more information, see [Masked credentials](#masked-credentials).

## Step 4: Test send your message

Before making your campaign go live, Braze recommends that you test the webhook to make sure the request is formatted properly. If you selected a saved credential, the test send uses it to authenticate the request.

To do so, switch to the **Test** tab and send a test webhook. You can test the webhook as a random user, a specific user (by entering their email address of external user ID), or a customized user with attributes of your choosing.  

To send a test webhook, you need the "Edit Campaigns" permission (or "Edit Canvases" for a Canvas step) in the workspace or for at least one team. Without the permission, **Send Test** is unavailable. Ask a user who has the permission to send the test.

After sending the test webhook, a dialog will appear with the response message. If the webhook request is unsuccessful, refer to the error message for assistance in troubleshooting your webhook. The following example details the response of a webhook with an invalid webhook URL.

```http
404 Not Found

{
  "error": {
    "message": "Unrecognized request URL. Please see https://lob.com/docs or email us at support@lob.com.",
    "status_code": 404
  }
}

```

For more information, see [Send test messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages?tab=webhook).

## Step 5: Build the remainder of your campaign or Canvas




Next, build the remainder of your campaign. See the following sections for further details on how to best use our tools to build webhooks.

### Choose delivery schedule or trigger

Webhooks can be delivered based on a scheduled time, an action, or based on an API trigger. For more, refer to [Scheduling your campaign](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign).

For action-based delivery, you can also set the campaign's duration and [Quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours).

This step is also where you can specify delivery controls, such as allowing users to become [re-eligible](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility#turning-on-re-eligibility) to receive the campaign, or enabling [frequency capping](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/frequency_capping#about-frequency-capping) rules.

### Choose users to target

Next, you must [target users](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/target_users) by choosing segments or filters to narrow down your audience. In this step, you select the larger audience from your segments, and narrow that segment further with our filters, if you choose. You automatically receive a preview of what that approximate segment population looks like. Keep in mind that exact segment membership is always calculated before the message is sent.

**Important:**


Your message will only be sent to users who already match the conditions you set in the **Target Audience** step. After that, they still need to meet the trigger you define in the **Schedule Delivery** step. Think of the target audience as a waiting room—only people already inside can move forward when the next action happens. 



### Choose conversion events

Braze allows you to track how often users perform specific actions, [conversion events](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/conversion_events), after receiving a campaign. You have the option of allowing up to a 30-day window during which a conversion will be counted if the user takes the specified action.





If you haven't done so already, complete the remaining sections of your Canvas step. For details about building the rest of your Canvas, including multivariate testing and [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#optimize-canvas-variants-with-brazeai), see [Build your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#step-2-build-your-canvas).




## Step 6: Review and deploy

After you've finished building the last of your campaign or Canvas, review its details, test it, then send it!

## Things to know

### Errors, retry logic, and timeouts

Webhooks rely on Braze servers making requests to an external endpoint, and errors can occasionally occur. The most common errors include syntax errors, expired API keys, rate limits, and unexpected server-side issues. Before sending a webhook campaign:

- Test your webhook for syntax errors
- Ensure personalized variables have default values

If your webhook fails to send, an error message gets logged to the [Message Activity Log](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/message_activity_log), and includes details like the error timestamp, app name, and details about the error.

![Webhook error with the message "An active access token must be used to query information about the current user".](https://www.braze.com/docs/assets/img_archive/webhook-error.png?27ca392cc5bec5126e9ab4375324438e)

If the error message is not clear enough regarding the source of the error, you should check the documentation of the API endpoint you're using. These typically provide an explanation of the error codes the endpoint uses as well as what they're typically caused by.

#### Response codes and retry logic

When the webhook request is sent, the receiving server will return a response code indicating what happened with the request. The following table summarizes the different responses the server may send, how they impact campaign analytics, and whether, in the case of errors, Braze will try to redeliver the campaign:

| Response code | Marked as received? | Retries? |
|---------------|-----------|----------|
| `20x` (success)  | Yes |   N/A  |
| `30x` (redirection)  | No | No |
| `408` (request timeout)  | No | Yes |
| `429` (rate limited)  | No | Yes |
| `Other 4XX` (client error)  | No | No |
| `5XX` (server error)   | No | Yes |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Response codes and retry logic" }

**Note:**


Braze retries the retriable status codes in this section for up to five total attempts (the initial request plus four retries), with increasing delay between attempts. If Braze can't reach your endpoint, retries can continue for up to 24 hours.

Each webhook request is allowed 120 seconds before it times out.



`Retry-After` and rate-limit response headers can affect how long Braze waits before a **retriable** attempt (for example, after `408`, `429`, or `5XX`). They do not make non-retriable responses, such as `401`, eligible for retry.

<!-- support-analyzer-phase2:webhook_delivery_failures -->
**Note:**


If webhook sends appear to be missing from analytics, open the [Message Activity Log](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/message_activity_log) for the campaign or Canvas step. Braze retries only certain responses (for example `408`, `429`, and `5XX`)—most other `4XX` client errors, including `401 Unauthorized`, are **not** retried. For the full response table, see [Response codes and retry logic](#response-codes-and-retry-logic).




#### 403 Forbidden and IP allowlisting

`403 Forbidden` responses means your endpoint received the request but refused it. Common causes include invalid or missing authentication, insufficient API permissions, and network rules (such as a firewall or web application firewall) that block Braze's outbound IP addresses.

If webhook requests consistently return `403` and your authentication headers are correct, allowlist the Braze IPs for your cluster on the server that receives the webhook. See [IP allowlisting](#ip-allowlisting). Connected Content requests use the same outbound IPs; see [Connected Content IP allowlisting](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call#connected-content-ip-allowlisting).

For other `4XX` troubleshooting steps, refer to [Troubleshoot webhook and Connected Content requests](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/troubleshooting_webhooks_and_connected_content#4xx-errors).

#### Authentication and Connected Content credentials

Select a credential in the webhook composer to authenticate the outbound request. On this page, see [Use a saved credential](#use-a-saved-credential-optional).

The Liquid options `:basic_auth` and `:auth_credentials` authenticate only the `{% connected_content %}` call in which they appear. They don't select a credential for the primary webhook request. To fetch a token or secret at send time, you can place a `{% connected_content %}` tag in a header or body field so Liquid resolves it before the webhook is sent.

#### Saved webhook templates and campaign usage

Braze does not provide a built-in report that lists every campaign or Canvas step that references a given **saved webhook template**. To audit usage, review webhook steps that use the same URL and HTTP method, or contact [Braze Support](https://www.braze.com/docs/support_contact).

#### Troubleshooting and additional error details

For detailed explanations, troubleshooting steps, and guidance on resolving specific webhook errors, refer to [Troubleshoot webhook and Connected Content requests](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/troubleshooting_webhooks_and_connected_content). You'll also find more explanations on how our unhealthy host detection system works and how Braze provides error notifications through automated emails and additional logging in Braze Currents.

### IP allowlisting {#ip-allowlisting}

When a webhook is sent from Braze, the Braze servers make network requests to our customers or third-party servers. With IP allowlisting, you can verify that webhook requests are coming from Braze, adding a layer of security.

Braze will send webhooks from the following IPs. The listed IPs are automatically and dynamically added to any API keys that have been opted-in for allowlisting.

**Important:**


If you're making a Braze-to-Braze webhook and using allowlisting, you should allowlist all the following IPs, including `127.0.0.1`.

















<!--The following section is the list of IPs for IP allowlisting-->




### Delete users

To delete an individual user or a segment of users, go to **Audience** > **Manage Audience** > **Delete Users**. The dashboard supports bulk segment deletion (up to 25 million profiles), includes a 7-day cancellation window, and doesn't consume shared REST API rate limits. For steps, limits, and permissions, see [Delete users](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles/delete_users).

For programmatic deletion in smaller batches, use the [`/users/delete` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_delete) instead of a webhook campaign.

### Names in a webhook campaign {#webhook-names}

Webhook campaigns and webhook templates don't have a **Display Name** field. The names you set when you build a webhook are:

| Name | Where you set it |
|---|---|
| Campaign name | When you [create the campaign](#step-1-choose-where-to-build-your-message). |
| Variant name | When you add a variant to the campaign. |
| Template name | In the **Template name** field when you [create a webhook template](https://www.braze.com/docs/user_guide/messaging/templates/webhook_templates#step-3-fill-out-template-details). |
| Credential name | When you [add a saved credential](#use-a-saved-credential-optional). |
{: aria-label="Names you can set in a webhook campaign"}

These names help you find and organize your webhook content in Braze. The request Braze sends is defined by the URL, HTTP method, request headers, and request body that you configure.

If you're looking for the name a person set in their WhatsApp profile, see [Inbound profile name](https://www.braze.com/docs/user_guide/channels/whatsapp/message_processing/messaging_users#inbound-profile-name). Braze receives it from Meta's inbound messaging webhook and exposes it as a Liquid attribute.
