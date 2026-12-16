# Create a Banner

> Learn how to create Banners when you build campaigns and Canvases in Braze. For more general information, see [About Banners](https://www.braze.com/docs/user_guide/channels/banners).

## Prerequisites

Before you can launch your Banner, your development team must [set up placements in your app or website](https://www.braze.com/docs/developer_guide/banners/placements). You can still draft your Banner campaign in the meantime, but you are not able to launch the campaign until the placements are configured.

**Note:**


For web placements, you can also use [Web Targeting](https://www.braze.com/docs/user_guide/channels/banners/web_targeting) to choose where a Banner appears on your website without writing insertion code for each placement.



## Create a Banner message

### Step 1: Create placements in Braze

If you haven't already, you'll need to create Banner placements in Braze that are used to define the locations in your app or site that can display Banners. To create a placement, go to **Settings** > **Banner Placements**, then select **Create Placement**.

![Banner Placements section to create placement IDs.](https://www.braze.com/docs/assets/img/banners/create_placement.png?98a42014b57988954fcac2c2d94f82da)

Give your placement a name and assign a **Placement ID**. Be sure you consult other teams before assigning an ID, as it'll be used throughout the card's lifecycle and shouldn't be changed later. For more information, see [Placement IDs].

![Placement details that designate a Banner will display in the left sidebar for spring sale promotion campaigns.](https://www.braze.com/docs/assets/img/banners/placement_details_example.png?e94e5b7365737e3a8d7ae38e01121c6c)


After you create a placement, you can [preview which Banner a specific user receives on it](#preview-a-placement-as-a-user).

### Step 2: Choose where to build your message

Not sure whether your message should be sent using a campaign or a Canvas? Campaigns are better for single, targeted messaging campaigns, while Canvases are better for multi-step user journeys.




1. Go to **Messaging** > **Campaigns** and select **Create Campaign**.
2. Select **Banner**.
3. Name your campaign something clear and meaningful.
4. Add [teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) and [tags](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/tags) as needed. Tags make your campaigns easier to find and build reports out of. For example, when using the Report Builder, you can filter by the relevant tags.
5. Select the placement you previously created to associate it with your campaign.
6. Add variants as needed. You can choose a different message type and layout for each one. For more information on variants, refer to [Multivariate and A/B testing](https://www.braze.com/docs/user_guide/messaging/ab_testing).
7. Choose a start date and time for your Banner campaign. By default, Banners last indefinitely. You can change this by selecting **End Time** and specifying an end date and time.

**Tip:**


If all of the messages in your campaign are going to be similar or have the same content, compose your message before adding additional variants. You can then select **Copy from Variant** from the **Add Variant** dropdown.






1. [Create your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas) using the Canvas composer.
2. After setting up your Canvas, add a Message step in the Canvas builder. Name your step something clear and meaningful.
3. Select **Banner** as your messaging channel.
4. Select a placement for the Banner. Your app or website must already [request that placement](https://www.braze.com/docs/developer_guide/banners/placements) (or use [Web Targeting](https://www.braze.com/docs/user_guide/channels/banners/web_targeting) for web). Without a matching placement refresh, the Banner never appears.
5. Set the priority. The [Banner priority](https://www.braze.com/docs/user_guide/channels/banners#priority) determines the order in which Banners are displayed if they share the same placement.
6. Set an expiration for the Banner. This can be after a duration of time after the step is available or at a specific date and time. The maximum expiration duration is 31 days after the step becomes available to the user.

If Canvas quiet hours delay the step, a duration expiration starts when the Banner becomes available, after quiet hours end. For more information, see [Banner steps in Canvas](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours/workspace_quiet_hours#banner-steps-in-canvas).

When a user reaches the Banner Message step, Braze opens that user's availability window for the Banner. The Banner can show on the next Banner refresh for that placement while all of the following are true:

- The Canvas is active and the Message step is enabled
- The user's availability window has not expired
- The user has not exited the Canvas because of [exit criteria](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/exit_criteria)
- The user has not dismissed the Banner for that Canvas entry (unless they re-enter the Canvas and become eligible again)

Users still advance through the Message step like other Canvas channels. The Banner itself stays available until the expiration you set, exit criteria remove the user, the step or Canvas stops, or the user dismisses it.

For troubleshooting and lifecycle details, see [Banner FAQ](https://www.braze.com/docs/user_guide/channels/banners/faq#canvas-banner-steps).




### Step 3: Compose a Banner {#compose-a-banner}

Next, choose how you want to start building:

- **Drag-and-drop editor:** Start with a blank Banner and build visually with blocks and rows.
- **HTML editor:** Start with a blank Banner and work directly in HTML.
- **Templates:** Open the template library and select a design from **Braze Templates** or **Your Templates**. Templates open in the drag-and-drop editor for customization.

![Options to choose the drag-and-drop editor, HTML editor, or Templates for your Banner.](https://www.braze.com/docs/assets/img/banners/choose_banner_editing_experience.png?73240e8c9bbdd30b96fb50e308364588)

#### Step 3.1: Style the Banner




You can drag and drop blocks and rows into the canvas area to start building your message. For a reference of Banner editor blocks and links to shared property details, see [Editor blocks (Banners)](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks/?sdktab=banners).







































To customize your message's background properties, border settings, and more, select **Styles**. If you only want to customize the style for a specific block or row, select it to make changes.

![Style panel of the Banner composer.](https://www.braze.com/docs/assets/img/banners/banner_card_styles.png?e616f6e22dd189004c9c10f134f5142d)




The HTML editor is best for teams that already maintain their own HTML templates or want full control over markup and styling. You can write or paste custom HTML directly into the editor. Liquid personalization tags are fully supported, so you can reference user attributes, custom attributes, catalog items, and more.

**Tip:**


Need help building your Banner HTML? Select **Ask Operator** in the HTML editor and describe the Banner you want. [BrazeAI Operator™](https://www.braze.com/docs/user_guide/brazeai/operator/) generates HTML you can review and insert into the editor. For more information, see [Generate messages](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/#generate-messages).



For click and dismissal tracking in your custom HTML, you must call JavaScript bridge methods explicitly. For the full reference, see [Custom code and JavaScript bridge for Banners](https://www.braze.com/docs/user_guide/channels/banners/custom_code/).




**Note:**


To target users in different languages within a single Banner campaign, see [Multi-language messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages).



#### Step 3.2: Define on-click behavior (optional)




When a user clicks a link in the Banner, you can choose to navigate them deeper into your app or redirect them to another webpage. Additionally, you can choose to [log a custom attribute or event](https://www.braze.com/docs/developer_guide/analytics/), which updates your user's profile with custom data when they click the Banner. For more granular click tracking, assign a custom identifier to each interactive element using the **Identifier for Reporting** field in its properties panel.

**Important:**


{::nomarkdown}
On-click behavior can be overridden if a specific element (such as a button, link, or image, of the Banner) has its own on-click behavior. For example, given the following on-click behaviors:

<ul><li>A Banner has an on-click behavior that redirects to a website's homepage.</li><li>An image in the Banner has an on-click behavior that redirects to a website's product page.</li></ul>If a user clicks the image, they are redirected to the product page. However, clicking the surrounding area in the Banner redirects them to the homepage.
{:/}






In the HTML editor, click tracking is not automatic. You must call `brazeBridge.logClick()` from within your HTML for each clickable element you want to track. For example:

```html
<a href="https://example.com" onclick="brazeBridge.logClick()">Shop now</a>
```

For the full JavaScript bridge reference, see [Custom code and JavaScript bridge for Banners](https://www.braze.com/docs/user_guide/channels/banners/custom_code/#javascript-bridge).




#### Step 3.3: Configure dismissal behavior (optional) {#dismiss-behavior}

**Important:**


Banner dismissals require the following minimum SDK versions. Older SDK versions do not render Banners with dismissal enabled.
<div id='sdk-versions'><a href='/docs/developer_guide/changelogs/?sdktab=swift#swift_1410' class='sdk-versions--chip ios-sdk' target='_blank'><i class='fa-brands fa-apple'></i> &nbsp; Swift: 14.1.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=web#web_671' class='sdk-versions--chip web-sdk' target='_blank'><i class='fa-solid fa-desktop'></i> &nbsp; Web: 6.7.1+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=android#android_4210' class='sdk-versions--chip android-sdk' target='_blank'><i class='fa-brands fa-android'></i> &nbsp; Android: 42.1.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=flutter#flutter_2000' class='sdk-versions--chip flutter-sdk' target='_blank'>Flutter: 20.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a><a href='/docs/developer_guide/changelogs/?sdktab=react%20native#reactnative_2200' class='sdk-versions--chip reactnative-sdk' target='_blank'>React Native: 22.0.0+ &nbsp;<i class='fa-solid fa-arrow-up-right-from-square'></i></a></div>






Select the **Banner can be dismissed** checkbox in the **Dismiss behavior** section to allow users to dismiss the Banner. This is useful when you want to promote a limited-time offer to a broad audience but still let uninterested users hide the message.

When dismissal is turned on, you can customize the dismiss button in the **Dismiss behavior** section:

| Setting | Description |
|---------|-------------|
| **Button size** | The size of the dismiss button displayed on the Banner. |
| **Button color** | The color of the dismiss button. |
| **ARIA label** | The accessible label for the dismiss button, used by screen readers. Defaults to "Close" if left blank. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Dismiss button settings" }

When a user dismisses a Banner, it doesn't appear again for that user, even if they still qualify for the campaign's targeting criteria.




In the HTML editor, dismissal is handled in your HTML using `brazeBridge.closeMessage()`. Pair it with `brazeBridge.logClick()` to also track the dismiss action as a click event. For example:

```html
<a href="#" onclick="brazeBridge.logClick(); brazeBridge.closeMessage();">&#x2715; Close</a>
```

When a user dismisses a Banner this way, it doesn't appear again for that user, even if they still qualify for the campaign's targeting criteria.

For the full JavaScript bridge reference, see [Custom code and JavaScript bridge for Banners](https://www.braze.com/docs/user_guide/channels/banners/custom_code/#javascript-bridge).




#### Step 3.4: Add custom properties (optional) {#custom-properties}

You can add custom properties to a Banner to attach structured metadata, such as strings or JSON objects. These properties don’t affect how the Banner is displayed but can be [accessed through the Braze SDK](https://www.braze.com/docs/developer_guide/banners/placements) to modify your app’s behavior or appearance. For example, you could:

- Send metadata for your third-party analytics or integrations.
- Use metadata such as a `timestamp` or JSON object to trigger conditional logic.
- Control the behavior of a Banner based on included metadata like `ratio` or `format`.


Custom properties work the same way in both the drag-and-drop editor and the HTML editor. To add a custom property, select **Settings** > **Properties** > **Add property**.

![The properties page showing the option to add the first custom property to a Banner campaign.](https://www.braze.com/docs/assets/img/banners/add_property.png?8b36823cad72205eb171a61e7d768401)

For each property you'd like to add, fill out the following:

| Field | Description | Example |
|-------|-------------|---------|
| Property type | The data type for the property. Supported types include string, boolean, number, timestamp, image URL, and JSON object. | String |
| Property key | The unique identifier for the property. This key is used in the SDK to access the property. | `color` |
| Value | The value assigned to the property. Must match the selected property type. | `#FF0000` |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Step 3.4: Add custom properties (optional) #custom-properties" }

When you're finished, select **Done**.

![The properties page with a string property with a key of color and value of #FF0000.](https://www.braze.com/docs/assets/img/banners/example_property.png?3d34210d84b04028eabc38d2099f6802)

**Note:**


The full custom properties payload has a maximum length of 10,000 characters. That limit applies to the combined JSON for all properties on the Banner (keys, types, and values), measured before Liquid is templated. If you exceed the limit, Braze blocks the save and shows that properties can't be longer than 10,000 characters total.



#### Step 3.5: Personalize with Connected Content (optional)





**Important:**


 is currently in early access. Contact your Braze account manager if you're interested in participating in the early access.





Because Banners render inline during a session refresh, Connected Content in this channel works differently than in other channels:

- Only GET requests are supported.
- All placements in a single refresh (up to 20 by default) share a default rendering budget of approximately two seconds. If a call fails or times out, the Connected Content result for that placement is treated as null. If the tag uses `:retry`, a failed call returns no Banner for that placement instead. If rendering runs past the budget, that placement and every placement after it in the refresh return no Banner. Banners don't retry.

For best results:

- Keep your endpoints fast and [cache responses](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/caching_responses/) whenever possible.
- Limit the number of unique Connected Content URLs across the placements that render together.
- Avoid chaining calls where one Connected Content response determines the URL for the next. Each additional call adds to the shared budget.
- Use Liquid guard statements or the [`default` filter](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/setting_default_values/) to handle null results and avoid blank Banners.

### Step 4: Build the remainder of your campaign or Canvas




#### Set Banner priority (optional)

[Banner priority](https://www.braze.com/docs/user_guide/channels/banners#priority) determines the order in which Banners are displayed if they share the same placement. To manually set the priority:

1. Select **Set exact priority**.
2. Drag and drop the campaigns to order them with the correct priority.
3. Select **Apply Sort**.

**Tip:**


If you have multiple Banner campaigns using the same placement ID, we recommend using the drag-and-drop priority sorter to define the exact priority.



#### Configure re-eligibility (optional) {#re-eligibility}

By default, users who dismiss a Banner are never re-eligible for that campaign. To let dismissed users see the Banner again, go to the **Delivery Controls** step and select **Allow users to become re-eligible to receive campaign**. When enabled, set a cooldown window in minutes, hours, days, or weeks.

The countdown starts from when the user dismisses the Banner. After the window expires, the user is automatically re-eligible—no campaign restart required. Re-eligibility is tracked per user per campaign.

#### Choose your audience

1. In **Target Audiences**, choose segments or filters to narrow your audience. You automatically receive a preview of the approximate segment population. Exact segment membership is calculated before the message is sent.

**Important:**


Your message will only be sent to users who already match the conditions you set in the **Target Audience** step. After that, they still need to meet the trigger you define in the **Schedule Delivery** step. Think of the target audience as a waiting room—only people already inside can move forward when the next action happens. 



{:start="2"}
2. In **Assign Conversions**, track how often users perform specific actions after receiving a campaign by defining conversion events with up to a 30-day window to count the action as a conversion.

#### Choose conversion events

Braze allows you to track [conversion events](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/conversion_events), how often users perform specific actions, after receiving a campaign. You have the option of allowing up to a 30-day window during which a conversion is counted if the user takes the specified action.





If you haven't done so already, complete the remaining sections of your Canvas component. For details about building the rest of your Canvas, including multivariate testing and [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#optimize-canvas-variants-with-brazeai), see [Build your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#step-2-build-your-canvas).

To control re-eligibility for Canvas Banner steps, use the Canvas re-entry settings. For more information, see [Re-eligibility for campaigns and Canvas](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility).




### Step 5: Test your message (optional)

**Tip:**


For questions about display, placement, and update timing, see the [Banner FAQ](https://www.braze.com/docs/user_guide/channels/banners/faq).



You can test your Banner in two ways: preview it or send a test message from the composer, or preview a placement as a specific user to see which Banner they receive.

#### Preview or send a test message

 **Preview** to you preview your Banner or send a test message.

![Preview tab of the Banner composer.](https://www.braze.com/docs/assets/img/banners/select_preview.png?898229d959020b86215b0604a136dfae){: style="max-width:50%;"}

Keep in mind, your preview may not be identical to the final render on a user's device due to differences across hardware.

To send a test message, add either a content test group or one or more individual users as **Test Recipients**, then select **Send Test**. You'll be able to view your test message on the device for up to 5 minutes. You can then select **Copy preview link** to generate and copy a shareable preview link that shows what the banner will look like for a random user. The link will last for seven days before it needs to be regenerated.

![Preview tab of the Banner composer.](https://www.braze.com/docs/assets/img/banners/preview_banner.png?d8aab458e372815d934bd3cd9c3f3f43)

While reviewing your test Banner, verify the following:

- Is your Banner campaign assigned to a placement?
- Do the images and media show up and act as expected on your targeted device types and screen sizes?
- Do your links and buttons direct the user to where they should go?
- Does the Liquid function as expected? Have you accounted for a default attribute value in the event that the Liquid returns no information?
- Is your copy clear, concise, and correct?

For more information, see [Send test messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages).


#### Preview a placement as a user {#preview-a-placement-as-a-user}

After you create a placement, you can preview the Banner a specific user receives on that placement. The preview reflects Banners that are live. A Banner that hasn't launched yet appears under **Not running**, so use this after launch to check or troubleshoot which Banner a user gets.

To preview a placement as a user:

1. Go to **Settings** > **Banner Placements** and select an existing placement to edit.
2. Go to the **Preview this placement as a user** section. This section appears only if you have permission to search users.
3. Search for a user by external user ID. If you have the "View PII" permission, you can also search by email or phone number.
4. Select the app that the request comes from in the **Requesting app** dropdown.

The preview shows the Banner that user receives on this placement right now, including their variant and how the Banner renders. This is a read-only preview. Nothing is sent or logged.

The preview lists the other Banners on the placement and why each one didn't win, grouped by reason:

| Reason | What it means |
|---|---|
| Outranked | The user qualified, but a higher-priority Banner won. |
| Not in audience | The user isn't in the Banner's target audience or, for a Canvas Banner, hasn't reached its Canvas step. |
| Not running | The Banner is in draft, stopped, hasn't started yet, has ended, or is outside its schedule in the user's time zone. |
| Other app | The Banner is configured for a different app. |
| Dismissed | The user has already dismissed this Banner. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Reasons other Banners didn't show to the user" }

If no Banner qualifies for the user, the heading changes to **Why no Banner qualified**. The Outranked group appears only when a Banner wins. The preview also covers these cases:

- If the user is in the control group, the preview shows that they receive no Banner.
- If a Banner can't render for the user, the preview shows the reason it failed.
- If the app's platform doesn't support Banners, the preview shows that the user receives no Banner.
- If you don't have permission to view a Banner, the preview counts it but doesn't list it.

### Step 6: Review and deploy

After you've finished building your campaign or Canvas, review its details, [test it](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages), then send it when you're ready.
