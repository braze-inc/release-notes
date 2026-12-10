# Create an in-app message with drag-and-drop

> The drag-and-drop editor is the recommended way to create most in-app messages. Build modal and fullscreen messages with the same core layouts as the traditional editor, plus more customization through rows, Content Blocks, templates, and multi-page flows. For editor building blocks, refer to [Editor blocks](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks?sdktab=in-app%20messages).


<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



If you want to use your existing custom HTML templates or templates created by a third party, they must be recreated in the drag-and-drop editor.

Not sure whether your in-app message should be sent using a campaign or a [Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/canvas_by_channel/in-app_messages_in_canvas)? Campaigns are better for single, targeted messages, while Canvases are better for multi-step user journeys. After you've selected where to build your message, follow these steps to create a drag-and-drop in-app message.

## Prerequisites

### SDK requirements

| Minimum SDK version                                                          | Recommended SDK version                                                       |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| {::nomarkdown}<div id='sdk-versions'><a href='/docs/developer_guide/changelogs/?sdktab=swift#swift_500-early-access' class='sdk-versions--chip ios-sdk' target='_blank'><i class='fa-brands fa-apple'></i> &nbsp; Swift: 5.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=web#web_250' class='sdk-versions--chip web-sdk' target='_blank'><i class='fa-solid fa-desktop'></i> &nbsp; Web: 2.5.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=android#android_800' class='sdk-versions--chip android-sdk' target='_blank'><i class='fa-brands fa-android'></i> &nbsp; Android: 8.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a></div>{:/} | {::nomarkdown}<div id='sdk-versions'><a href='/docs/developer_guide/changelogs/?sdktab=swift#swift_650' class='sdk-versions--chip ios-sdk' target='_blank'><i class='fa-brands fa-apple'></i> &nbsp; Swift: 6.5.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=web#web_481' class='sdk-versions--chip web-sdk' target='_blank'><i class='fa-solid fa-desktop'></i> &nbsp; Web: 4.8.1+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=android#android_2600' class='sdk-versions--chip android-sdk' target='_blank'><i class='fa-brands fa-android'></i> &nbsp; Android: 26.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a></div>{:/} |
{: .reset-td-br-1 .reset-td-br-2 aria-label="SDK requirements" }

**More information on minimum SDKs**



Messages created using the drag-and-drop editor can only be sent to users on the minimum SDK versions (see the table in the previous section). If a user hasn't updated their application (that is, they're on an older SDK version), they don't receive the in-app message.

To take advantage of all features available in the drag-and-drop editor, update your SDKs to the recommended SDK versions. This allows you to take advantage of the following additional features:

- Text links that do not dismiss the message
- Button action to request push primer

The following outlines the individual minimum SDK requirements for these features:

| Text links*                                                         | Request push primer                                                           |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| {::nomarkdown}<div id='sdk-versions'><a href='/docs/developer_guide/changelogs/?sdktab=swift#swift_620' class='sdk-versions--chip ios-sdk' target='_blank'><i class='fa-brands fa-apple'></i> &nbsp; Swift: 6.2.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=android#android_2600' class='sdk-versions--chip android-sdk' target='_blank'><i class='fa-brands fa-android'></i> &nbsp; Android: 26.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a></div>{:/} | {::nomarkdown}<div id='sdk-versions'><a href='/docs/developer_guide/changelogs/?sdktab=swift#swift_650' class='sdk-versions--chip ios-sdk' target='_blank'><i class='fa-brands fa-apple'></i> &nbsp; Swift: 6.5.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=web#web_481' class='sdk-versions--chip web-sdk' target='_blank'><i class='fa-solid fa-desktop'></i> &nbsp; Web: 4.8.1+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=android#android_2600' class='sdk-versions--chip android-sdk' target='_blank'><i class='fa-brands fa-android'></i> &nbsp; Android: 26.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a></div>{:/} |
{: .reset-td-br-1 .reset-td-br-2 aria-label="SDK requirements" }

*If you include a link in your in-app message that redirects to a URL and the end user is not on the minimum SDK versions specified, selecting the link will close the message and the user will not be able to return to the message to submit the form.




### Additional prerequisites

- For the web SDK, the initialization option [`allowUserSuppliedJavascript`](https://js.appboycdn.com/web-sdk/latest/doc/modules/braze.html#initializationoptions) must be set to `true`. The `enableHtmlInAppMessages` option will also allow these messages to function, but is deprecated and should be updated to `allowUserSuppliedJavascript`.
- If you're using Google Tag Manager, you must enable "Allow HTML In-App Messages" in the GTM configuration.

## Step 1: Create an in-app message

Create a new in-app message or Canvas step, then select **Drag-And-Drop Editor** as your editing experience.

## Step 2: Select your template

After selecting the drag-and-drop editor as your editing experience, you can choose to:

- Start with a blank modal template
- Use a Braze drag-and-drop in-app message template
- Select a saved drag-and-drop in-app message template

Select **Build message** to begin designing your in-app message in the drag-and-drop editor.

![The Braze Templates section where you can choose a basic, background image, phone number capture, or blank template.](https://www.braze.com/docs/assets/img_archive/dnd_iam_select_template.png?bb85b2fa622901a22d4a7c694aeb2f66)

You can also access all templates from the **Templates** section of the dashboard.

## Step 3: Add additional pages (optional) {#multi-page}

Adding pages to your in-app message lets you guide users through a sequential flow, like an onboarding flow or welcome journey. You can manage pages from the **Pages** section of the **Build** tab.

![An in-app message for a healthcare company that is composed of three pages.](https://www.braze.com/docs/assets/img_archive/dnd_iam_mockup.png?3ac17af762a4804c94f1b197c5ee2320)




In-app messages start with one page by default. To add a new page:

1. Select **+ Add page**.
2. Select from the list of custom or Braze-provided templates.
3. Name the page something meaningful. This will help you when connecting pages together.

**Tip:**


You can add up to 10 pages per in-app message.



To duplicate an existing page:

1. Hover over the page in the list and select <i class="fas fa-ellipsis-vertical"></i> **More options**.
2. Select **Duplicate**.
3. Name the page something meaningful. This will help you when connecting pages together.




To delete or rename a page:

1. Hover over the page in the list and select <i class="fas fa-ellipsis-vertical"></i> **More options**.
2. Select **Rename** or **Delete**.




### Step 3a: Connect pages together

Multi-page in-app messages are sequential, which means users interact with the message by tapping or clicking to move to the next page in the flow.

To connect pages together:

1. Select your starting page.
2. Select a button or image element in the canvas.
3. Set **On-click behavior** to **Go to page**.
4. Select the page you want to link to from the starting page.
5. Continue until all pages are linked.

![A user is editing the primary action button to go to Page 2 of the in-app message.](https://www.braze.com/docs/assets/img_archive/dnd_iam_multipage.gif?c90db9008736c19cabb2f8f580455823)

If a page is not linked to any other page, the message can't be launched.

**Note:**


Users can select the close X button to exit the message at any time. This button can't be removed.



## Step 4: Build and design your in-app message

Here's where your message gets to strut down the runway, dressed in your brand's signature style. Using a combination of editor blocks and style settings, you can customize and design your in-app message.

- For a list of available editor blocks and their properties, refer to [Editor blocks](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks?sdktab=in-app%20messages).
- To connect a custom form element to a form so it validates and submits with capture blocks, use `registerFormInput` in a **Custom Code** block. For more information, see [Create custom form blocks](https://www.braze.com/docs/user_guide/messaging/landing_pages/custom_form_blocks).
- For help customizing the look and feel of your message, check out [Style settings](https://www.braze.com/docs/user_guide/channels/in_app_messages/customize/style_settings).
- For best practices creating right-to-left messages, refer to [Creating right-to-left messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/right_to_left_messages).

## Step 5: Add key-value pairs (optional)

You can add [key-value pairs](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/key_value_pairs) to send extra custom data to user devices along with the message. Braze delivers the pairs in the message payload, so your app can read them and act on them. For example, your app can use key-value pairs to apply custom styling or layout logic, route the message to a specific part of the app, or pass metadata to your own analytics.

1. In the message composer, select the **Settings** tab.
2. Select the **Key-value pairs** tab, then select **Add new pair**.
3. Enter a key and value for each pair. To add another pair, select **Add new pair** again.

For an example of reading key-value pairs in your app, see [Customizing message styling using key-value pairs](https://www.braze.com/docs/developer_guide/in_app_messages/tutorials/customizing_message_styling).

## Step 6: Test your in-app message

The **Preview & Test** section allows you to preview your in-app messages across different devices and send a test message to your device. Here, you can ensure that the details are aligned across all your platforms for your drag-and-drop in-app message campaign. 

It's important to always test your in-app messages before sending your campaigns to help you visualize what your final message will look like from your user's perspective.

### Preview message as a user

**Warning:**


To send a test to either Content Test Groups or individual users, push must be enabled on your test devices before sending.



You can preview messages from the **Preview & Test** tab, as though you were a user. You can select a specific user, a random user, or create a custom user:

- **Random User:** Braze will randomly select a user from the database and preview the in-app message based on their attributes or event information.
- **Select User:** You can select a specific user based on their email address or `external_id`. The in-app message will preview based on that user's attributes and event information.
- **Custom User:** You can customize a user. Braze will offer inputs for all available attributes and events. Enter any information you would like to see in the preview email.

### Test checklist

Consider the following questions as you test your in-app message:

- Have you tested the message on different devices?
- Do the images and media show up and act as expected?
- Does the Liquid function as expected? Have you accounted for a default attribute value in the event that the Liquid returns no information?
- Is your copy clear, concise, and correct?
- Do your buttons direct the user where they should go?

## Frequently asked questions

### Why are body clicks not appearing on my analytics page?

Body clicks are not automatically collected for in-app messages created with the drag-and-drop editor. To log a body click, add a **Custom code** block and call `brazeBridge.logClick()` from a click event handler on the message body—leave the parentheses empty, without a button ID such as `'0'` or `'1'`. Wait for the `ab.BridgeReady` event before calling `brazeBridge` methods.

For more information, see [Click tracking](https://www.braze.com/docs/user_guide/channels/in_app_messages/reporting#click-tracking) and the SDK changelogs for [iOS](https://www.braze.com/docs/developer_guide/changelogs?sdktab=swift) and [Android](https://www.braze.com/docs/developer_guide/changelogs?sdktab=android).

### Can I segment based on button clicks?

Yes, you can segment based on button clicks for up to two buttons in your message. Set the **Identifier for Reporting** for your buttons to `0` and `1`, which correspond to the segmentation filters **Clicked in-app message button 1** and **Clicked in-app message button 2**, and to the _Button 1 Clicks_ or _Button 2 Clicks_ metrics in campaign, Canvas, and Report Builder analytics. For the full mapping (including close control and dismiss behavior, and custom HTML), see [Click tracking](https://www.braze.com/docs/user_guide/channels/in_app_messages/reporting#click-tracking).

![The "Identifier for Reporting" field with a value of "0".](https://www.braze.com/docs/assets/img/identifier_for_reporting.png?51d06e8db1256c6168c5a1fde8e828ac){: style="max-width:50%;"}

### Can I customize my in-app message using custom HTML or JavaScript or transfer existing HTML messages into the editor?

You can't directly transfer existing HTML messages into the editor, but you can insert raw HTML, CSS, and JavaScript into a **Custom code** block. You can use **Custom code** blocks to embed third-party videos and advanced Liquid, such as Connected Content or conditional statements. For `brazeBridge` JavaScript methods and click tracking examples, see [Custom HTML in-app messages](https://www.braze.com/docs/user_guide/channels/in_app_messages/message_types/custom_html/).

### Why might the drag-and-drop editor's composer view look different from the final message?

The drag-and-drop editor renders your message inside a composer and applies preview-only styles and defaults so you can build and review the layout. Those treatments help you see structure and placeholder content while you edit; they aren't included in the message your users receive.

Common examples of editor-only behavior include:

- The editor wraps **Custom code** blocks in a `bz-html-code-block` container with a default `min-height` of `40px`, so empty or short blocks stay visible while you edit
- Images that are blank or contain Liquid displaying a placeholder in the editor
- Checkbox groups and radio buttons that preselect the first option so you can preview the active state

If something looks different only in the editor, it is usually preview behavior. When troubleshooting the delivered message, review the styles and markup in your message blocks—not the editor-only frame or preview defaults.

### How can I create a slideup in-app message?

Currently the editor is limited to modal and fullscreen messages only. You can switch between display types in the **Message container** section of the **Message styles** panel.

### Can I save my in-app message as a template after I build it within my campaign or Canvas?

Yes. For any in-app message you want to reuse in a future campaign or Canvas step, you can save it as a custom template using the **Save as template** button, available after you exit the editor. Before you can save it as a template, you must first launch the campaign OR save it as a draft.

![A preview of an in-app message for a product tour.](https://www.braze.com/docs/assets/img_archive/dnd_iam_save_as_template.png?48ffd0f60a9a8e2677bc579ef0dbd41e)

You can also create and save in-app message templates by navigating to **Content** > **In-App Message**.

### Why is my Liquid syntax appearing as plain text in my paginated in-app message?

If you're seeing Liquid syntax appear as plain text when testing a paginated in-app message (instead of the personalized content), there may be a Liquid syntax error on one of the pages. If there's a syntax error on one page, it affects the rendering of Liquid on all pages in the message—the pages are not independent.

To troubleshoot:

1. Check every page in your message for Liquid syntax errors. A broken preview on one page doesn't mean the error is on that page—because pages aren't independent, the syntax error can be anywhere in the message.
2. Verify that all Liquid tags are properly closed and formatted correctly.
