# Track users through a form

> Learn how to track users who submit a form through your landing page by adding a landing page Liquid tag to your messages. This Liquid tag is supported across all Braze messaging channels, including email, SMS, in-app messages, and more. To learn more about tracking data, see [About landing page tracking data](https://www.braze.com/docs/user_guide/messaging/landing_pages/about_tracking_data).

## Prerequisites

Before you start, you'll need to create a [landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages/create_landing_pages) and a [campaign](https://www.braze.com/docs/user_guide/messaging/campaigns/creating_campaign).

## How it works

You can add a `{% landing_page_url %}` Liquid tag to any of your single or multi-channel messages in Braze. When a user visits that landing page and submits the form, Braze automatically links that data to their existing profile, rather than create a new profile for that user. In the following example, the landing page Liquid tag is used to link customers to a survey:


```html
<a href="{% landing_page_url customer-survey %}" class="button">Take the Survey!</a>
```


**Tip:**


You can also use landing pages for lead generation by embedding the page URL into your external channels. After you create a landing page, go to **Landing Page Details** to get the unique URL for your landing page.



## Use landing page Liquid tags {#using-landing-page-liquid-tags}

### Step 1: Verify the page URL {#page-url}

Braze will use your landing page's URL to generate its unique Liquid tag. If you want to change the current page URL, go to **Messaging** > **Landing Pages**, then open your landing page. Under **page URL**, you can enter a new page URL.

**Warning:**


If you change the page URL after sending your message, any user that attempts to visit your landing page using the old URL will be sent to a `404` page.



![An example page URL for a landing page in Braze.](https://www.braze.com/docs/assets/img/landing_pages/url-handle-example.png?3d237978c302edadb944e7904bca1d7e){: style="max-width:80%;"}

### Step 2: Generate the Liquid tag

Go to **Messaging** > **Campaigns**, then choose a campaign. In your message editor, select **Personalization**.

![The 'Add personalization' button in the drag-and-drop editor.](https://www.braze.com/docs/assets/img/landing_pages/select-personalization.png?687ef47612c64974d0402d6fe62d7512){: style="max-width:75%;"}

Braze will automatically generate a Liquid tag using your [landing page URL](#page-url). Refer to the following table to generate your tag:

|**Personalization type**| Choose **Landing Page**.|
|**Landing page**|Choose the landing page [you previously created](#prerequisites).|
{: .reset-td-br-1 .reset-td-br-2 aria-label="Step 2: Generate the Liquid tag" }

To add the Liquid tag to your message, you can either select **Insert**, or copy the snippet to your clipboard and add it manually.

![An auto-generated Liquid tag for the selected landing page.](https://www.braze.com/docs/assets/img/landing_pages/get-snippet.png?73c523b0a304bb01f84d81d80c512a5b){: style="max-width:40%;"}

Your snippet will be similar to the following:


```ruby
{% landing_page_url custom-url-handle %}
```


### Step 3: Finalize and send your message

Embed the Liquid snippet into your message, then finalize the rest of your message. For example:


```html
<a href=" {% landing_page_url customer-survey %}" class="button">Take the Survey!</a>
```


When you're ready, you can send the message to start tracking users through your landing page.

### Use landing page URLs in Content Cards

Content Cards have a [2&nbsp;KB payload limit](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card#content-card-size-limitations) that applies to the entire card after Liquid is rendered. When you include a `{% landing_page_url %}` Liquid tag, Braze counts the landing page tracking token as a fixed 32&nbsp;bytes toward that limit—not the full length of the token. The rest of the URL and the card's title, body, and other fields still count toward the limit as usual.

## Form data and Currents {#form-data-and-currents}

When someone submits a standard (non-survey) landing page form:

1. Mapped field values are written to the user profile as standard or custom attributes, including subscription updates for email, phone, or **Manage Subscriptions** blocks.
2. Braze logs a Landing Page Form Submission event, `users.messages.landingpage.FormSubmission`, for Currents and other engagement exports.

That form submission event records that a form was submitted (landing page identifiers, time, and user IDs). It doesn't include individual field values as event properties. To use answers in segmentation or messaging, rely on the attributes written to the profile, or log a custom event with properties from a [custom form block](https://www.braze.com/docs/user_guide/messaging/landing_pages/custom_form_blocks) or [JavaScript bridge](https://www.braze.com/docs/user_guide/messaging/landing_pages/javascript_bridge) call.

Landing page surveys write survey response events instead of form submission events. For the difference, see [Landing page surveys](https://www.braze.com/docs/user_guide/messaging/landing_pages/create_landing_pages/surveys) and the [Currents event glossary](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events/#landing-page-form-submission-events).

### Identified and anonymous submissions

- Visiting through a `{% landing_page_url %}` Liquid tag initializes the Braze web SDK for that known user so form submission updates their existing profile.
- Opening the public URL without that Liquid tag (for example, from an external channel) keeps the visit anonymous until form submission. Submit can create a new Braze profile. Braze doesn't automatically merge that profile with an existing user who shares the same email or phone. For more information, see [Merging duplicate user profiles](https://www.braze.com/docs/user_guide/messaging/landing_pages/about_tracking_data#merging-duplicate-user-profiles).
- Currents Landing Page Form Submission, Landing Page Click, and Landing Page Impression payloads always include the Braze `user_id`. `external_user_id` is optional and is present only when that Braze user has an external ID. A missing `external_user_id` usually means the profile is still anonymous (no external ID assigned), not that the event failed.

For when `brazeBridge` calls take effect on the page, see [Bridge availability](https://www.braze.com/docs/user_guide/messaging/landing_pages/javascript_bridge#bridge-availability).
