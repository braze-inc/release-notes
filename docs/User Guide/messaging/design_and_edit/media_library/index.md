# Media library

> The media library allows you to manage your assets in a single, centralized location. 

## Prerequisites

| Requirements | Description |
|---|---|
| "View Media Library Assets" permission | View media library assets |
| "Edit Media Library Assets" permission | Create and update media library assets |
| "Delete Media Library Assets" permission | Remove media library assets from the UI. Deleted assets remain hosted by Braze to prevent breaking messages that reference them. To permanently delete an asset, contact Braze Support. |
| "Replace Media Library Assets" permission | Replace the file of an existing media library asset while keeping its URL and asset ID stable |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Media library permissions" }

For more information, see [User permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions).

## Media library versus CDN

Using the media library instead of a Content Delivery Network (CDN) provides better caching and performance for in-app messages. All media library assets found in an in-app message are pre-cached for faster display and are available for offline display. Additionally, the media library is integrated with Braze composers, allowing you to select or tag images instead of copying and pasting image URLs.

## Accessing the media library

Within the media library, you can see the asset type, size, dimensions, URL, the date it was added to the library, and other information. To access your Braze media library, go to **Content** > **Media Library**. Here, you can:

* Upload multiple images at one time
* Upload Virtual Contact Files (.vcf)
* Upload video files for use in WhatsApp messages
* Upload a folder with your images (up to 50 images)
* [Generate an image using AI](#generate-ai) and store it in the media library
* Crop an existing image to create the right ratio for your messages
* Replace the file of an existing asset while keeping its URL stable
* Add tags or teams to help further organize your images
* Search by tags or teams in the media library grid
* Drag and drop images or folders to be uploaded
* Delete images

![Media Library page that includes an "Upload To Library" section to drag and drop or upload files. There is also a list of uploaded content in the media library.](https://www.braze.com/docs/assets/img_archive/media_library_main.png?eb9d5379880c1d61cd710cf22ce8e95d)

Later, when drafting a message in Braze, you can pull in your images from the media library.

![Two common ways of accessing the media library depending on the message composer. One shows the email Drag and Drop Editor with the title "Images and GIFs" and a button to "Add from Media Library". The other shows the standard editors, such as push and in-app messages, with the title "Media" and a button to "Add Image".](https://www.braze.com/docs/assets/img_archive/media_library_composers.png?6204659bd07602d8efc780b1bba88307){: style="border:none"}

**Tip:**

 For more help with the media library, check out our [Media library FAQ](https://www.braze.com/docs/user_guide/messaging/design_and_edit/media_library/faq). 


## Supported file types {#supported-file-types}

You can upload the following file types to the media library:

| Asset type | File extensions | Maximum file size |
|---|---|---|
| Images | `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, `.ico` | 5&nbsp;MB |
| Videos (for WhatsApp messages) | `.mp4` | 16&nbsp;MB |
| Fonts | `.ttf`, `.otf`, `.woff`, `.woff2` | 5&nbsp;MB |
| Code | `.js`, `.css` | 5&nbsp;MB |
| Documents | `.pdf`, `.doc`, `.docx`, `.ppt`, `.pptx`, `.xls`, `.xlsx` | 5&nbsp;MB |
| Contact cards | `.vcf` | 5&nbsp;MB |
| ZIP archives | `.zip` | 50&nbsp;MB for the archive, and 5&nbsp;MB for each file inside it |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Supported media library file types and size limits" }

Files with other extensions, including audio files, can't be uploaded to the media library. Some channels have their own media requirements. For example, see [WhatsApp media specifications](https://www.braze.com/docs/user_guide/channels/whatsapp/create_a_whatsapp_message/message_and_image_formats#media-specifications).

## ZIP file uploads {#zip-file-uploads}

When you upload a ZIP file to the media library, all files must be in the root of the ZIP folder—do not include subdirectories.

This applies to every file in the archive—including font files (`.ttf`, `.woff`, `.otf`, `.woff2`), HTML, CSS, JavaScript, and images. Place each file in the root of the ZIP alongside the others.

Alternatively, upload assets individually to the media library without zipping them.

## Replace a file

You can replace the file of an existing asset in the media library while keeping its URL and asset ID stable. Because the URL doesn't change, any message or campaign that references that asset—including already-sent emails—automatically reflects the updated file. This is useful when you want to update a shared asset (such as a logo) in one place rather than updating every campaign individually.

To replace an asset, you need the "Replace Media Library Assets" permission. If you don't see **Replace file** after you select an asset, ask a workspace admin to grant that permission. "Edit Media Library Assets" alone does not show the button.

1. Go to **Content** > **Media Library**.
2. Select the asset you want to replace.
3. Select **Replace file**.
4. Upload the replacement file.

![Media library edit modal showing the Replace file, Crop image, and Delete buttons for an asset.](https://www.braze.com/docs/assets/img_archive/media_library_replace_file.png?f89ead56ea0078ba7ba211829b8bb40f){: style="max-width:60%;border:none"}

### Requirements and limitations

- The replacement file must have the same file extension as the original. For example, you can't replace a `.png` asset with a `.jpg` file.
- Video assets cannot be replaced.
- After replacement, the updated file may take some time to display for all consumers due to CDN caching.

### Channels with processed image copies

Some channels create an optimized copy of the image when the message is set up, resulting in a separate URL. This applies whether the image was added from the media library or through an external URL (for example, from an S3 bucket). Replacing the original media library asset does not update what consumers see for messages created using those channels, including Content Cards, push notifications, and banners.

Traditional in-app messages (modal, slideup, and fullscreen) also follow this behavior. However, HTML in-app messages and drag-and-drop in-app messages do not. For those types, Braze does not cache the image, so changing or removing the original image URL breaks the image in live campaigns.

You can also replace an asset programmatically using the [`PUT /media_library/replace_file`](https://www.braze.com/docs/api/endpoints/media_library/manage_assets/replace_file) endpoint. That endpoint requires `asset_id`. For more information, see [Retrieve an asset ID](https://www.braze.com/docs/api/endpoints/media_library/manage_assets/replace_file#retrieve-an-asset-id).

## Image specifications

For supported image file types and the maximum file size, see [Supported file types](#supported-file-types). For recommended image sizes and specifications by messaging channel, see [Image specifications](https://www.braze.com/docs/user_guide/messaging/design_and_edit/media_library/image_specifications).

**Important:**


GIFs with very elongated shapes (for example, 3000 x 2 pixels) or 300 or more frames may fail to upload, even if the total file size is small.



## Generating images with BrazeAI<sup>TM</sup> {#generate-ai}

You can generate images for your own media library using [OpenAI's image generation models](https://developers.openai.com/api/docs/guides/image-generation). OpenAI is a Braze third-party provider. This lets you create realistic images and art from a description in natural language. Uploading a reference image to guide generation isn't supported. Each request generates four variations of your prompt, and your company can generate images 10 times per day. This total applies to all users in your company.

**Important:**


Before using this feature, review [how your data is used and sent to OpenAI](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities#data-privacy-and-security).



If you don't see **Generate with Operator** on the **Media Library** page, confirm you have "Edit Media Library Assets" permission. If the option is still missing, contact your Braze account team to confirm your workspace has access to BrazeAI image generation. If generation fails, review the [OpenAI content policy](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities#data-privacy-and-security).
