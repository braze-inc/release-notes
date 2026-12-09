# Personalize action and media URLs with Liquid

> Personalize link destinations and content for each user who receives your message by adding Liquid variables to the URLs for buttons, links, images, and videos.

## Deep link to in-app content

**Tip:**


**For developers:** For integration instructions, see [Android deep linking](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking?sdktab=android) or [Swift deep linking](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking?sdktab=swift). For help choosing an iOS link type, see the [iOS deep linking guide](https://www.braze.com/docs/developer_guide/push_notifications/ios_deep_linking_guide). To diagnose issues, see [Deep linking troubleshooting](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking_troubleshooting).



### What is deep linking?

Deep linking is a way of launching a native app and providing additional information telling it to do a specific action or show specific content.

There are three parts to this:

1. Identify which app to launch.
2. Instruct the app on which action to perform.
3. Provide the action with any additional data it needs.

Deep links are custom URIs that link to a specific part of the app and contain all three of these parts. The key is defining a custom scheme. `http:` is the scheme with which almost everyone is familiar but schemes can begin with any word. A scheme must start with a letter, but can then contain letters, numbers, plus-signs, minus-signs or dots. Practically speaking, there is no central registry to prevent conflicts, so it is a best practice to include your domain name in the scheme. For example, `twitter://` is the iOS URI to launch the mobile app for X, formerly Twitter.

Everything after the colon within a deep link is free-form text. It's up to you to define its structure and interpretation; however, a common convention is to model it after `http:` URLs, including a leading `//` and query parameters (for example, `?foo=1&bar=2`). For the previous example, `twitter://user?screen_name=[id]` would be used to launch a specific profile in the app.

**Important:**


For apps built with wrapper frameworks (for example, Flutter or Cordova), Braze does not provide wrapper-specific deep linking support. You must configure deep links at the native iOS and Android layers. For Cordova, see [Deep linking in push notifications](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking?sdktab=cordova).



### Link types by channel

Use this matrix to confirm which link types each Braze channel supports. For iOS setup details, see the [iOS deep linking guide](https://www.braze.com/docs/developer_guide/push_notifications/ios_deep_linking_guide). To diagnose a link that doesn't open, see [Deep linking troubleshooting](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking_troubleshooting).

| Link type | Mobile push | In-app messages | Content Cards | Email |
| --- | --- | --- | --- | --- |
| Custom scheme (for example, `myapp://products/123`) | Yes — **Deeplink into application** | Yes — **Deeplink into application** on buttons or message body | Yes — **Deep Link Into App** | No — most email clients strip non-`http`/`https` schemes. Use a universal link or App Link instead. |
| Universal link (iOS) or App Link (Android) (`https://…`) | Yes — **Deeplink into application** with the full `https://` URL. On iOS, set `forwardUniversalLinks = true` in the Braze SDK. | Yes — same iOS `forwardUniversalLinks` requirement | Yes — same iOS `forwardUniversalLinks` requirement | Yes — preferred for email deep links |
| Open web URL (`http://` or `https://`) | Yes — **Open web URL** (optionally inside the app) | Yes — **Open web URL** | Yes — **Redirect to Web URL** | Yes — standard email links |
| System URI (`mailto:`, `tel:`, `sms:`) | Yes — enter in the deep link URL field | Yes — enter in the deep link URL field or as an `href` in custom HTML | Yes — enter in the deep link URL field | Yes as a normal `href`, but Braze click tracking only rewrites `http://` and `https://` links |
| Device OS settings (for example, system update screens) | No dedicated Braze on-click option | No dedicated Braze on-click option | No dedicated Braze on-click option | Not applicable |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 .reset-td-br-5 aria-label="Link types by channel"}

**Note:**


Mobile push composers offer **Open app**, **Open web URL**, and **Deeplink into application**. In-app message and Content Card composers offer **Open web URL** and **Deeplink into application** (or **Deep Link Into App**) alongside their own default options, such as **Close message** or **None**. Web push offers **Open site** and **Open web URL** instead of a deep link action. Opening a device OS settings screen isn't a built-in on-click behavior. Some platforms expose private or restricted URI schemes for settings, but those schemes aren't supported or guaranteed by Braze and often fail OS policy checks.



### System URI schemes

Standard URI schemes handled natively by iOS and Android (such as `tel:`, `mailto:`, and `sms:`) can be entered directly in the deep link URL field without requiring a custom deep link integration in your app.

| Scheme | Example | Action |
| ------ | ------- | ------ |
| `tel:` | `tel:+18005555555` | Opens phone dialer |
| `mailto:` | `mailto:support@example.com` | Opens email compose |
| `sms:` | `sms:+18005555555` | Opens SMS compose |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="System URI schemes"}

These work for mobile push on-click behaviors, in-app message button or body actions (including custom HTML `href` values), and Content Card deep links. No additional SDK configuration or app code changes are needed.

### Deep link into application

When composing mobile push notifications, in-app messages, Banners, or Content Cards, select **Deeplink into application** to open a specific screen or action in your app. In some composers, this option appears as **Deep Link Into App**.

Before you use this option, work with your developers to define the URI format and configure your app to open it. Custom schemes, such as `myapp://`, open the installed app directly. Universal links (iOS) and App Links (Android) use `https://` URLs that can open the app when installed and fall back to a web page when the app is not installed.

Braze doesn't include a deep link or UTM URL builder in the push composer. Enter the full URI in the on-click URL field. For a universal link or App Link that includes UTM parameters, build the `https://` URL in [Google's campaign URL builder](https://ga-dev-tools.google/ga4/campaign-url-builder/), then select **Deeplink into application** and paste the full HTTPS URL into the URL field. Prefer **Deeplink into application** over **Open web URL** when you want the OS to route to a native screen—**Open web URL** can also open an in-app web view. On iOS, Braze opens that universal link as a native route only when `configuration.forwardUniversalLinks = true` in your Braze SDK configuration. For setup, see the [iOS deep linking guide](https://www.braze.com/docs/developer_guide/push_notifications/ios_deep_linking_guide).

To set this on-click behavior:

1. In your campaign or Canvas composer, locate **On-click behavior**:
   - For mobile push notifications and Content Cards, go to the **Compose** tab.
   - For in-app messages, go to the **Compose** tab. In the drag-and-drop editor, select a button or image block and open its properties panel.
2. Select **Deeplink into application** or **Deep Link Into App**.
3. Enter the link in the URL field—for example, `myapp://products/12345` for a custom scheme or `https://example.com/products/12345` for a universal link or App Link. Don't add a `deeplink:` prefix; Braze and the SDKs expect the scheme your app registers (`myapp://`) or a standard `https://` universal link or App Link.
4. Send a test message to a physical device. A successful test opens the app and routes to the intended screen or action. For a universal link or App Link, also test a device without the app installed to confirm the expected web fallback.

**Note:**


For email buttons and links, use a universal link or App Link (`https://…`). A `deeplink:` prefix isn't required or recognized. Custom schemes usually fail in email clients such as Gmail. For setup, see [Universal links and App Links](https://www.braze.com/docs/user_guide/channels/email/customize/universal_links_and_app_links).



### UTM tags and campaign attribution

#### What is a UTM tag?

[UTM (Urchin Traffic Manager) tags](https://support.google.com/analytics/answer/10917952?sjid=14344007686729081565-NC#zippy=%2Cin-this-article) allow you to include campaign attribution details directly within links. UTM tags are used by Google Analytics to collect campaign attribution data, and can be used to track the following properties:

- `utm_source`: The identifier for the source of the traffic (for example,`my_app`)
- `utm_medium`: The campaign medium (for example,`newsfeed`)
- `utm_campaign`: The identifier for the campaign (for example,`spring_2016_campaign`)
- `utm_term`: Identifier for a paid search term that brought the user to your app or website (for example,`pizza`)
- `utm_content`: An identifier for the specific link or content that the user clicked on (for example,`toplink` or `android_iam_button2`)

UTM tags can be embedded into both regular HTTP (web) links and deep links and tracked using Google Analytics.

##### UTM tag calculations

Braze reports _Total Clicks_ for all links in a campaign or Canvas step, which can include links that don't have UTM tags. This means you may see a different (often lower) result in your Google Analytics campaign tracking links compared to the _Total Clicks_ displayed in your campaign performance or Report Builder.

#### Using UTM tags with Braze

If you want to use UTM tags with regular HTTP (web) links (for example, to do campaign attribution for your email campaigns) and your organization already uses Google Analytics, you can use [Google's URL builder](https://ga-dev-tools.google/ga4/campaign-url-builder/) to generate UTM links. These links can be readily embedded into Braze campaign copy just like any other link.

To use UTM tags in deep links to your app, your app must have the relevant [Google Analytics SDK](https://developers.google.com/analytics/devguides/collection/) integrated and correctly configured to handle deep links. Check with your developers if you're unsure about this.

After the Analytics SDK is integrated and configured, UTM tags can be used with deep links in Braze campaigns. To set up UTM tags for your campaign, include the necessary UTM tags in the destination URL or deep links. The following examples show how to use UTM tags in push notifications and in-app messages.

##### Attribute push opens and in-app message clicks with UTM tags




To include UTM tags in your deep links for push notifications, set the on-click behavior of the push message to be a deep link, then write the deep link address and include the desired UTM tags in the following fashion:

```
myapp://products/20-gift-card?utm_source=my_app&utm_medium=push&utm_campaign=spring2016giftcards&utm_content=ios_deeplink
```

![Screenshot related to attribute push opens and in-app message clicks with utm tags.](https://www.braze.com/docs/assets/img_archive/push_utm_tags.png?092a5d2d2d1ed2d537ea01f92b3c5dd4)




To include UTM tags in the deep links in your in-app messages, use the following:

```
myapp://products/20-gift-card?utm_source=my_app&utm_medium=iam&utm_campaign=spring2021giftcards&utm_content=web_link
```

![Screenshot related to attribute push opens and in-app message clicks with utm tags.](https://www.braze.com/docs/assets/img_archive/iam_utm_tags.png?b3664cc88b293b450edd67679ce65224)




## Use Liquid personalization in URLs

You can dynamically construct your URL directly within the Braze composer, allowing you to add dynamic UTM parameters to your URLs or send users unique links (such as directing users to their abandoned cart or to a specific product that is back in stock).

### Create a URL with supported Liquid personalization tags

URLs can be dynamically generated through the use of any [supported Liquid personalization tags](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags).


```liquid
https://example.com/?campaign_utm={{campaign.${api_id}}}&user_attribute={{custom_attribute.${attribute1}}}
```


We also support the shortening of custom-defined Liquid variables, such as in the following examples:

### Create a URL using Liquid variables


```liquid
{% assign url_var = {{event_properties.${url_slug}}} %}
https://example.com/{{url_var}}
```


### Shorten URLs rendered by Liquid variables

**Supported channels:** KakaoTalk, LINE, SMS, RCS, WhatsApp

We shorten URLs that are rendered by Liquid, even those included in API-trigger properties. For example, if `{{api_trigger_properties.${url_value}}}` represents a valid URL, we shorten and track that URL before sending the message.

### Shorten URLs in `/messages/send` endpoint

Link shortening is also turned on for API-only messages through the [`/messages/send` endpoint](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages). For a full list of request parameters, see [request parameters](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages#endpoint-reference).

| Parameter | Required | Data type | Description |
| --------- | ---------| --------- | ----------- |
|`link_shortening_enabled`| Yes | Boolean | Set `link_shortening_enabled` to `true` to turn on link shortening. To use tracking, a `campaign_id` and `message_variation_id` must be present.|
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="Shorten URLs in /messages/send endpoint" }
