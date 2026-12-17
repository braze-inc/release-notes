# Canva

> [Canva](https://www.canva.com/) is a graphic design platform and tool that allows you to create visual content for social media posts, presentations, videos, and more. The Braze app in Canva also supports exporting **Email** designs as Braze email templates, in addition to sending static designs to your media library.

## About the integration

The Braze and Canva integration supports two export paths:

| Export type | What it does |
| --- | --- |
| **Image or design to Media Library** | Sends your design as an asset to the Braze media library. |
| **Email design to Braze** | Publishes a Canva **Email** document as a Braze email template, including subject line metadata. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="About the integration" }

## Integrate Braze with Canva

### Step 1: Install the Braze App in Canva

You can find the Braze App in the [Canva Apps Marketplace](https://www.canva.com/your-apps/AAG1cO7kIyc).

After installing the app, it's available within a design, under the **Apps** menu.

![Braze app in the Canva Apps menu.](https://www.braze.com/docs/assets/img/canva_integration/braze-canva-app.png?0e8aaa20db92bbf2fc7cafbc2c562db5){: width="1326" height="1494" style="max-width:50%;height:auto;"}

### Step 2: Authorize your Braze account



















The first time you use the Braze app—whether you open it from the **Apps** menu (media library export) or from the **Share** menu (email export)—select **Connect** to start authorization. This lets Canva list the Braze workspaces you can access and create media library assets on your behalf.

For **email** exports, Canva may ask you to sign in again and approve additional access, including permission to **create email templates**. Accept those permissions to finish publishing email designs to Braze.

![Connect button and authorization flow for linking Canva to Braze.](https://www.braze.com/docs/assets/img/canva_integration/canva-connect-panel.jpg?5ab5db3aba76c5557c553369929fa017){: width="1935" height="1288"}

## Export images to the media library

Use this flow for standard Canva designs when you want a file in the Braze media library.

The following videos show how to send designs from Canva to your Braze media library.

Video: Open the Braze app in Canva and start a media library export.

<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



Video: Choose a Braze workspace and complete the export to the media library.
<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



1. From the **Apps** menu in your design, open the Braze app. If you aren't connected yet, select **Connect** and complete the steps in [Authorize your Braze account](#step-2-authorize-your-braze-account).
2. Choose your destination workspace, optionally enter a filename, and select **Start Export**.

![Canva export screen with destination workspace and Start Export button.](https://www.braze.com/docs/assets/img/canva_integration/canva-upload-screen.jpg?24468c2d54594f87cd660012f4d3bc6d){: width="1946" height="1321"}

{: start="3"}
3. When your export completes, your new asset is available in the **Media Library**, with a source of "Canva".

![Exported Canva asset in the Braze media library.](https://www.braze.com/docs/assets/img/canva_integration/media-library-source.jpg?f352ba24afbd83c26d7c534ae97999aa){: width="2110" height="1143"}

## Export email designs as Braze templates

Use this flow when your Canva file is an **Email** design type. It publishes HTML to Braze as a template (similar metadata to the image flow, but you start from **Share** instead of **Apps**).

1. In Canva, create or open an **Email** design. Build a new message or use a Canva email template.
2. Click **Share** in the editor action bar and select **Braze**. If Braze isn't listed, open **See more**, scroll to **More options** to find Braze.

![More ways to publish in Canva with Braze under More options.](https://www.braze.com/docs/assets/img/canva_integration/canva-share-more-options-braze.png?9682e403fc05551d023fd1dc1d4f1607){: width="1024" height="676"}

{: start="3"}
3. If you're prompted to connect or sign in again, select **Connect** in the Braze panel (or complete the browser sign-in flow) so Canva can create templates in your workspace.

![Braze sidebar in Canva prompting Connect for email export.](https://www.braze.com/docs/assets/img/canva_integration/canva-email-connect-sidebar.png?04f79ad8a663b89a387e646461422e47){: width="1024" height="670"}

{: start="4"}
4. In the Braze panel, select which **Email** page to publish (if the design has multiple pages), choose your **Braze workspace**, enter a **Template name** and **Subject line**, then select **Publish now**. Canva shows progress while your design publishes.

![Braze panel in Canva with workspace, template name, subject line, and Publish now.](https://www.braze.com/docs/assets/img/canva_integration/canva-email-publish-fields.png?4f747b43662dd331ff944bc1640b547f){: width="1024" height="669"}

{: start="5"}
5. When publishing finishes, a success message appears. Select **Check it out** to open the email template in Braze.

![Success message after publishing a Canva email design to Braze, with Check it out.](https://www.braze.com/docs/assets/img/canva_integration/canva-email-publish-success.png?b46de7720475a1d7d9bddd62536b6431){: width="1024" height="671"}

{: start="6"}
6. In Braze, finish any required email settings—such as **From** address, preheader, and an unsubscribe link—before you use the template in a campaign or Canvas.

![Email template in Braze opened from Canva, with sending info and preview.](https://www.braze.com/docs/assets/img/canva_integration/braze-email-template-from-canva.png?fc9ab3ae4929094ac90e9d38b7f43358){: width="1024" height="656"}
