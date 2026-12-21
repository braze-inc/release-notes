# Content Blocks

> Content Blocks allow you to manage reusable, cross-channel content in a single, centralized location. Use them to create a consistent look and feel across your campaigns, distribute the same offer codes through different channels, or build pre-defined assets for consistent messaging at scale. You can also create and manage your Content Blocks [using the API](https://www.braze.com/docs/api/endpoints/templates).

## Create a Content Block

There are two types of Content Blocks: drag-and-drop and HTML. Each type corresponds to its editor.






**Important:**


Each drag-and-drop Content Block is limited to one row. However, you can use drag-and-drop editor blocks to build and customize the Content Block to suit your email messaging.











### Content Block specifications

| Content Block attribute | Specifications |
|---|---|
| Name | Required field with a maximum of 100 characters. Content Block names can contain only letters (A-Z), numbers (0-9), dashes (`-`), and underscores (`_`). Spaces and other special characters are not allowed and are automatically converted (for example, spaces are replaced with underscores). Names cannot be changed after the Content Block is saved, and you cannot reuse the name of a previous Content Block, even if archived. |
| Description | (optional) Maximum of 250 characters. Describe the Content Block so that other Braze users know what it's for and where it's used. |
| Content Size | Maximum of 50 KB. |
| Maximum per workspace | 1,000,000 Content Blocks. Free trial workspaces are limited to 8. |
| Placement | Content Blocks cannot be used within an email footer, but you can [create a Content Block that includes a footer](#email-footers) for use in your emails. |
| Creation | HTML editor or drag-and-drop editor. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Content Block specifications" }

**Tip:**


When creating Content Blocks, it can be beneficial to visualize HTML and Liquid by adding line breaks. If these line breaks are left in during sending, you risk having extraneous spaces that can affect how the block will render. To avoid this, use the **Capture** tag on your block along with the **&#124; strip** filter. 

```
{% capture your_variable %}
{{content_blocks.${your_content_block}}}
{% endcapture %}{{your_variable | strip}}
```




## Use Content Blocks

After creating your Content Block, you can insert it in your messages using the editor or Liquid.

### Using the drag-and-drop editor {#using-the-editor}

To add a Content Block in the drag-and-drop editor:

1. Go to the **Rows** tab in the editor and select **Content Blocks**. 
2. Drag and drop your Content Block into the email editor. 
3. (Optional) Adjust the width of your Content Block by selecting the button in the navigation menu. The default width is 100% when not specified in your email global style settings; otherwise, the global settings will be honored. <br><br>![A double-sided arrow with an option to edit the width.](https://www.braze.com/docs/assets/img_archive/content_block_width_updated.png?14e436ba0d3a6292dd5ef7e526dc2cde){: style="max-width:30%;" }<br><br>


**Note:**


Launching a later edit does not update a Content Block added from the **Rows** tab. Drag the Content Block in again to replace it with the launched version. See [When Content Block edits apply](#when-content-block-edits-apply).



Misalignment in the drag-and-drop editor can occur when multiple Content Blocks are added to a single row block. Try using separate row blocks to maintain alignment across your content at the row level.

### Using Liquid

To insert a Content Block using Liquid:

1. Copy the **Content Block Liquid Tag** from the **Content Block Details** section.
2. Insert the Content Block Liquid tag into the message. You can also begin typing the Liquid and have the tag auto-populate.

In the drag-and-drop editor, you can also add a Content Block via the **Personalization** panel:

1. Go to your email campaign and select **Edit Email Body**. 
2. Click <i class="fas fa-plus"></i> **Personalization**.
3. Select **Content Blocks** in the **Personalization Type** dropdown.
4. Select the name of your Content Block in the **Attribute** field.
5. Copy and paste the Liquid snippet into a text editor block. <br>![The Add Personalization tab with options.](https://www.braze.com/docs/assets/img_archive/dnd_content_block_personalization.png?ee7ffe262a7dc0ce636e0de65424bddd){: style="max-width:30%;"}

**Important:**


A Content Block added with a Liquid tag uses the latest launched version the next time the message sends. For more information, see [When Content Block edits apply](#when-content-block-edits-apply).



#### The `id` filter {#content-block-liquid-id}

In an email, a Content Block tag can end with an `id` filter, such as `| id: 'cb1'`. The filter labels each place the Content Block appears. You don't need to edit it.


```liquid
{{content_blocks.${footer} | id: 'cb1'}}
```


The name inside `${}` identifies the Content Block. The `id` identifies this insertion of it and keeps link tracking separate for each insertion.

- **When it's added:** The `id` is added when you save the email. The tag you copy from **Content Block Details** doesn't include one.
- **Other channels:** Push, SMS, in-app messages, and other non-email messages don't get an `id`. The tag stays as you entered it.
- **Multiple insertions:** Each insertion gets its own `id`. For example, if the same Content Block appears twice, one tag might use `cb1` and the other `cb2`.
- **Edited or removed values:** If you change, remove, or duplicate an `id`, a new one replaces it the next time you save.

## Preview Content Blocks

After adding a Content Block in an active campaign or Canvas, you can preview it from the Content Blocks Library by hovering over the Content Block and selecting the <i class="fa fa-eye preview-icon"></i> **Preview** icon. 

This preview includes information about the Content Block such as who created it, tags, creation date, last edited date, description, editor type, the inclusion count, and an actual preview of the Content Block. Under **Inclusions**, select **View Details** to open the list of messages, Canvas steps, templates, and Content Blocks that include this block with a Liquid tag.

**Note:**


When auditing where a Content Block is used, review each linked message or step individually to confirm its status.



## Nest Content Blocks

Content Blocks can be nested, but only once. You can nest Content Block A into Content Block B, but you can't then nest Content Block B into Content Block C.

**Warning:**


Nothing prevents you from nesting a third level of Content Block, but you do not see the content expand in nests beyond the second. The content and the Liquid snippet are removed from the message.



Links inside a nested Content Block count toward the total link count of the parent message. If you use a single Content Block with many conditional links, such as country-specific URLs for localization, the parent message can accumulate a large number of links, which can slow down or prevent saving a Canvas. For large-scale localization, [multi-language messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/locales_in_messages/) are a better fit than conditional links in a single Content Block.

If a nested Content Block isn't rendering as expected, confirm it is nested only one level deep, then see [Things to know](#things-to-know) for other rendering causes. Select **Preview message as user** to confirm the nested blocks resolve before you send. For steps, see [Preview personalization](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/preview_personalization/).

## Update and copy Content Blocks

### When Content Block edits apply {#when-content-block-edits-apply}

Launching a Content Block publishes the edit to every message, Canvas step, template, and Content Block on its **Inclusions** list. An entry appears on that list when it includes the Content Block with a Liquid tag. Those entries use the launched version the next time they send, including scheduled campaigns and Canvas message steps that have not sent yet. A message that has already been sent keeps the content from that send. An edit saved as a draft is not included in sends.

To see the **Inclusions** list for a Content Block:

1. Go to **Content** > **Content Block**.
2. In the **Inclusion count** column, select the number for the Content Block. The number is a link only when the Content Block has at least one inclusion.

You can also select the Content Block's name, scroll to the **Inclusion** section, and select **View Details**.

To publish an edit, select **Launch Content Block**.

| How the Content Block was added | Effect of launching an edit |
| --- | --- |
| Content Block Liquid tag | The message appears on the **Inclusions** list and uses the launched version the next time it sends. To stop a message from receiving future edits, replace its Content Block Liquid tag with a copy of the block's content. |
| **Rows** tab in the drag-and-drop editor | The message keeps the version that was dragged in and does not appear on the **Inclusions** list. Drag the Content Block in again to replace it with the launched version. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Effect of launching a Content Block edit" }

To save a separate copy of this Content Block, select **More** > **Duplicate**. The duplicate is saved as a draft and does not appear on this Content Block's **Inclusions** list. Messages that use the original Content Block continue to use that block. Liquid tags inside the duplicate appear on those Content Blocks' **Inclusions** lists.

Duplicating a message keeps each Content Block the way it was added. Liquid tags stay linked, and a block added from the **Rows** tab stays a copy. For steps, see [Duplicate campaigns and Canvases](https://www.braze.com/docs/user_guide/messaging/governance/duplicating).

![A Content Block that reads "Welcome to our newsletter".](https://www.braze.com/docs/assets/img/copy-content-block.png?e8fcd5b10dd32d2fcca20385f3bfaae1)

### Track changes to Content Blocks

Each Content Block records when it was created and last edited, so you can check whether it changed recently:

- **Dashboard:** The [Content Block preview](#preview-content-blocks) shows who created the Content Block, the date it was created, and the date and time it was last edited.
- **API:** The [`/content_blocks/info`](https://www.braze.com/docs/api/endpoints/templates/content_blocks_templates/get_see_email_content_blocks_information) and [`/content_blocks/list`](https://www.braze.com/docs/api/endpoints/templates/content_blocks_templates/get_list_email_content_blocks) endpoints return the `created_at` and `last_edited` timestamps for each Content Block.

These are the only edit details available for Content Blocks. Earlier versions can't be viewed or restored, so we recommend saving a copy before you make significant changes. To save a copy, select **More** > **Duplicate**. The duplicate is saved as a draft and doesn't affect messages that use the original Content Block.

## Use email footers in Content Blocks {#email-footers}

Content Blocks cannot be used within an email footer, but you can create a Content Block that includes footer content for use in your emails. To do so:

1. Go to **Settings** > **Email Preferences** > **Custom Footer** and create the footer.
2. Add the footer to a Content Block in the **Content Blocks Library**.
3. Add that Content Block to your email templates or messages.

## Things to know {#things-to-know}

- Using HTML Content Blocks in drag-and-drop emails or drag-and-drop Content Blocks in HTML emails may result in unexpected rendering issues. This is because the drag-and-drop editor generates HTML and CSS that dynamically render the content, whereas the HTML editor is more static.
- If you insert a drag-and-drop Content Block using Liquid, Braze doesn't include styles from the block's HTML `<head>`. Responsive styles, such as mobile-specific CSS, may not render as expected. If the block relies on responsive CSS, add that CSS to the message or template that includes the Content Block.
- Canvas entry properties are only supported in Canvases. If you reference a Content Block with Canvas entry properties in a campaign, it does not populate. Braze evaluates `{{context.${variable_name}}}` in a Content Block only when the Canvas has that variable. In a campaign, the reference stays empty.
- If a message with multiple Content Blocks isn't rendering as expected, such as when Liquid tags or HTML appear as visible text instead of being processed, an unclosed tag or other error in one of the Content Blocks is often the cause. To identify the source:
    1. Remove the Content Blocks from the affected message one at a time.
    2. Check whether the message renders correctly after each removal.
    3. The last Content Block you remove before the issue disappears is the one causing the problem.
- `<code>` HTML tags render in monospace font in most email clients by default, regardless of any font styling set on the Content Block. Avoid wrapping text in `<code>` tags unless you want that monospace appearance.
- When you insert a Content Block with Liquid into a custom HTML email template, CSS rules in the parent template can override styles defined inside the Content Block. To learn more, see [Content Blocks in custom HTML templates](https://www.braze.com/docs/user_guide/channels/email/html_editor/css_inline/#content-blocks-in-custom-html-templates).

## Archive Content Blocks

![Expanded Settings dropdown menu that shows three options: Archive, Duplicate, and Copy to workspace.](https://www.braze.com/docs/assets/img/template_archive_cog.png?51b0a55f5dba6c7dd81b27e2590ec453){: style="max-width:20%;float:right;margin-left:15px;" }

Once you have finished using a Content Block, you can archive it from the **Templates** page. Archived Content Blocks are read-only, so unarchive the Content Block before editing. Content Blocks cannot be archived if they're used in any messages.

### Best practices

- When your block is only used in a few emails, we recommend archiving the outdated block and updating your live messages with a newer block that has not been archived.
- When your block only has a typo or needs a minor change, we do not recommend archiving the block. Instead, update the block and get sending!
- When your block is used in more messages than you can reasonably manage with the first suggestion in this list, we recommend removing all content from the block. This prevents the inclusion of outdated information in any messages.
- If you accidentally archive a Content Block, you can unarchive it.

![Saved Content Blocks panel where the settings dropdown menu for "Test_32" is expanded to show three options: Unarchive, Duplicate, and Copy to workspace](https://www.braze.com/docs/assets/img/unarchive-content-block.png?3fee5dd3783a4183d9b5c44d0b12bdbc)
