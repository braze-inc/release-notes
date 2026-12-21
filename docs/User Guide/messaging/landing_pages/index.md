# About landing pages

> Braze landing pages are standalone web pages that can drive your user acquisition and engagement strategy.

Use landing pages to grow your audience, capture user data, promote special offers, and support multichannel campaigns. For a reference of landing page drag-and-drop blocks, see [Editor blocks (landing pages)](https://www.braze.com/docs/user_guide/messaging/design_and_edit/editor_blocks?sdktab=landing%20pages).

**Note:**


Landing page and custom domain availability depends on your Braze package. Contact your account manager or customer success manager to get started.



<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



## Prerequisites

Before you can access, create, and publish landing pages, you either need administrator [permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#list-of-permissions) or all the following permissions:

- View Landing Pages
- Edit Landing Page Drafts
- Publish Landing Pages

If your workspace uses the [approval workflow for landing pages](#approval-workflow), users who approve or deny landing pages also need the "Approve Landing Pages" permission.



## Approval workflow

To add a review checkpoint before a landing page goes live, turn on the approval workflow for landing pages in **Settings** > **Approval Workflow**. When it's on, a user with the "Approve Landing Pages" permission must approve each saved draft before anyone can publish or update the page. For more information, see [Approvals](https://www.braze.com/docs/user_guide/messaging/governance/approvals).

## Plan tiers

The number of published landing pages, custom domains, and features you can use depends on your plan type: free or pro (incremental).

| Feature                                                                                                   | Free tier     | Pro tier (incremental)     |
| :---------------------------------------------------------------------------------------------------------------- | :--------------- | ----------------- |
| Published landing pages                                                                 | Five per company | 20 additional |
| Custom domains          | One per company | Five additional |
| [Liquid personalization](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages) | Not available | Available |
| Prefilled form fields | Not available | Available |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Plan tiers" }

## Rate limits

Braze applies a rate limit of 500 requests per three seconds (approximately 167 requests per second) per workspace for uncached landing pages. This limit helps maintain system performance and reliability during high-traffic periods.

Cached landing page views don't count toward this limit. For how caching affects traffic, see [Can landing pages handle high-traffic scenarios?](#can-landing-pages-handle-high-traffic-scenarios).

## Adding Google Tag Manager to a landing page

To add Google Tag Manager to your landing pages, add a **Custom Code** block to your landing page in the drag-and-drop editor, then insert the Tag Manager code into the block. Make sure to add a data layer before the Tag Manager code, such as in this example:

```
<script>
window.dataLayer = window.dataLayer || [];
</script>
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-XXXXXX');</script>
<!-- End Google Tag Manager -->
```

For details on implementing Google Tag Manager, see [Google's documentation](https://developers.google.com/tag-platform/tag-manager/datalayer#installation).

## Frequently asked questions

### What's the maximum size for landing pages?

The landing page body size can be up to 500 KB.

### Can landing pages handle high-traffic scenarios? {#can-landing-pages-handle-high-traffic-scenarios}

Yes. Non-personalized landing pages handle high-traffic scenarios effectively. When a landing page is first requested, Braze caches it through Cloudflare. Subsequent requests for the same link are served from cache, which helps during high-traffic periods. This cache lasts 24 hours, and cached page views don't count toward [rate limits](#rate-limits).

Personalized landing pages use a shorter Cloudflare cache and generate more uncached requests to Braze. Those uncached requests are subject to the per-workspace rate limit described in [Rate limits](#rate-limits).

For size limits and other performance guidance for personalized pages, see [Personalization considerations](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages#personalization-considerations).

### Are there any technical requirements to publish a landing page?

No, there aren't any technical requirements.

### Is there an HTML editor for landing pages?

Yes. Use the **Custom Code** block in the drag-and-drop editor to add or edit HTML, CSS, or JavaScript—for example, tracking pixels, third-party scripts, or custom CSS such as a `max-width` for wide browsers. To interface with the Braze SDK from your custom code, see [JavaScript bridge for landing pages](https://www.braze.com/docs/user_guide/messaging/landing_pages/javascript_bridge). To connect a custom form element to a form, see [Create custom form blocks](https://www.braze.com/docs/user_guide/messaging/landing_pages/custom_form_blocks) (also supported on drag-and-drop in-app messages and Banners).

### Can I use iframes on landing pages?

Yes. Add a **Custom Code** block in the drag-and-drop editor and include an iframe element with the URL of the content you want to embed.

If the embedded website restricts framing through `frame-ancestors` in its Content Security Policy (CSP) or `X-Frame-Options`, the page may not load in the iframe. Braze can't override those settings—the embedded site must be configured to allow your landing page domain.

### Can I add tracking pixels to landing pages?

Yes. Add a **Custom Code** block in the drag-and-drop editor and paste the tracking pixel HTML from your ad or analytics provider (often a 1×1 image or a script tag). For Google Tag Manager installs, see [Adding Google Tag Manager to a landing page](#adding-google-tag-manager-to-a-landing-page).

### Can I create a webhook inside a landing page?

No, but the **Submitted a Landing Page form** event can act as a trigger for Canvases or webhook campaigns:

- **Canvas:** Use the **Submitted a Landing Page form** event as a Canvas entry trigger and add a webhook step.
- **Campaign:** Use the **Submitted a Landing Page form** event to trigger based on form submission. 

When the page isn't sent through a Braze channel (such as through a website or ad), a new user profile may be created on submission—even if that person already exists in Braze. To handle this, set up a Canvas triggered by **Submitted a Landing Page form** and add a Braze-to-Braze webhook step that calls the [`/users/merge`](https://www.braze.com/docs/api/endpoints/user_data/post_users_merge) endpoint to merge the new profile into the existing one.

When you use the `landing_page_url` Liquid tag to share the page, form submissions are automatically tied to the existing user profile. You can then reference the user attributes submitted on the landing page through Liquid for subsequent templating.

### Why is the Publish Landing Page button disabled?

The **Publish Landing Page** button is disabled in the following situations:

- Your account is on a free trial. Publishing is unavailable during free trials. Contact your account manager or customer success manager to get started.
- Your workspace has reached its published landing page limit. See [Plan tiers](#plan-tiers) for the limit for your plan.
- You don't have the "Publish Landing Pages" [permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#list-of-permissions).
- Required page fields—including the page name and URL path—are incomplete.
- Your page has blocking errors in the drag-and-drop editor.

If the editor is in read-only mode, you may have only the "View Landing Pages" permission but not "Edit Landing Page Drafts". Ask your Braze admin for help.

### Why do I see an "Added App" security event when I open Landing Pages?

When you first go to **Messaging** > **Landing Pages** in a workspace, Braze automatically creates a hidden app to support landing page functionality. That also creates an "Added App" security event in your [security event report](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#security-event-report) for the developer who first opened the page. The app is created once per workspace and remains hidden from the dashboard.
