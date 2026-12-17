# Approvals for campaigns, Canvases, and landing pages

> Use approvals to add a final checkpoint to your campaigns, Canvases, and landing pages before launch. With this workflow, you can verify and approve the content in all required sections of your message, or the saved draft of a landing page, before it goes live.

## How it works

You can review the details of your Campaign or Canvas in the final step of editing. 

For both Canvases and Campaigns, you must save all changes before approving, even if they're your own changes. A user with the appropriate permissions must approve each section of the summary before the message can launch. The default status for each section is **Pending Approval**.



To launch a Campaign, you must approve these components:

- **Messages:** This is the Campaign message.
- **Delivery:** This is the delivery type and determines when users receive the Campaign.
- **Target Audience:** This determines who will receive the Campaign.
- **Conversion Events:** This is the metric you're tracking for engagement and reporting purposes.



To launch a Canvas, you must approve these key components:

- **Conversion Events:** This is the metric you're tracking for engagement and reporting purposes.
- **Entry Schedule:** This includes the type of entry schedule and when users enter the Canvas.
- **Target Audience:** This determines who will enter this Canvas.
- **Send Settings:** These are the sending options for all steps in the Canvas. 
- **Build Canvas:** This is the Canvas user journey.



Landing pages use a single approval step instead of per-section approvals. After you save a landing page draft, a user with the "Approve Landing Pages" permission approves or denies the saved draft from the **Landing page approval** menu in the landing page composer. 

**Publish Landing Page** (or **Update**, for a page that's already published) stays unavailable until the saved draft is approved.



## Turning on the approval workflow

By default, the approval workflow setting is off for Campaigns and Canvases. To turn on this feature, go to **Settings** > **Approval Workflow** and select the applicable toggle:

- **Use approval workflow for all campaigns in** *`YOUR_WORKSPACE_NAME`*
- **Use approval workflow for all Canvases in** *`YOUR_WORKSPACE_NAME`*
- **Use approval workflow for all landing pages in** *`YOUR_WORKSPACE_NAME`*

**Important:**


Campaign approval is not supported for [API campaigns](https://www.braze.com/docs/api/api_campaigns) and [Transactional Email campaigns](https://www.braze.com/docs/user_guide/channels/transactional_email/create_a_transactional_email).



## Setting user permissions

After you turn on the approval workflow, you must set user permissions so your company users can approve or deny Campaigns, Canvases, and landing pages. The campaign and Canvas permissions can also be applied to workspaces or [Teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) or added to a [permission set](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#create-a-permission-set). The landing page permission is a workspace-level permission that can be applied to workspaces or added to a permission set.



You must have the ["Approve and Deny Campaigns" permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions). This permission controls who can update the approval status of a campaign. With this permission, you can do the following:

- Self-approve the Campaign
- Approve and launch the Campaign
- Approve but not launch the Campaign (a different user with the "Send Campaigns, Canvases" permission can launch the Campaign)
- Neither approve nor launch the Campaign

After approval statuses are set on the **Summary** step, any subsequent changes made to the Campaign reset all approval statuses when saved. This applies to any changes made either in a draft Campaign or a post-launch campaign. For example, if you only make changes to the Target Audience, the **Summary** step reverts approval statuses for all sections back to the default state, **Pending Approval**.




You must have the ["Approve and Deny Canvases" permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions). This permission controls who can update the approval status of a Canvas. With this permission, you can do the following:

- Self-approve the Canvas
- Approve and launch the Canvas
- Approve but not launch the Canvas (a different user with the "Send Campaigns, Canvases" permission can launch the Canvas)
- Neither approve nor launch the Canvas

After approval statuses are set on the **Summary** step, any subsequent changes made to the Canvas reset all approval statuses when saved. This applies to any changes made either in a draft Canvas or a post-launch Canvas. For example, if you only make changes to the target audience, the **Summary** step reverts approval statuses for all sections back to the default state, **Pending Approval**.

**Note:**


**Approval status and saving**

- When you click **Approve** for a section on the **Summary** step, that approval is saved immediately.
- The **Save** button saves changes to the Canvas content and settings, not the approval status.

To avoid losing approvals:

1. Make any Canvas edits you need, then click **Save**.
2. After the Canvas finishes saving, approve the relevant sections on the **Summary** step.
3. Click **Save** again only if you make additional Canvas changes after approval. If you change the Canvas and save, all approval statuses reset to **Pending Approval**.





You must have the ["Approve Landing Pages" permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions). This permission controls who can approve or deny a landing page. To publish or update an approved landing page, you also need the "Publish Landing Pages" permission. 

With the "Approve Landing Pages" permission, you can do the following:

- Self-approve a landing page
- Approve a landing page so a user with the "Publish Landing Pages" permission can publish it
- Deny a landing page

To approve or deny a landing page, do the following:

1. Save the landing page as a draft. You can't approve unsaved changes, and the page can't have any blocking errors.
2. In the landing page composer, open the **Landing page approval** menu and select **Approve** or **Deny**. The menu shows the current status and who made the decision.

Keep the following in mind:

- Approval applies to the saved draft. If anyone saves further changes to the landing page, the approval status resets to **Pending approval** and the draft must be approved again.
- Publishing uses up the approval. To update a page that's already published, save your changes as a draft, get the draft approved, then select **Update**.
- The **Landing page approval** menu isn't shown while you're viewing the live version of a published page. Save changes to the page first, then approve them.



**Important:**


To edit a live Campaign, you need the "Approve and Deny Campaigns" permission. A user must approve their changes because a draft version of Campaigns is not yet available. This is not the case for Canvases as a user can make changes and save as a draft, and another user can approve and launch the Canvas. Landing pages work the same way as Canvases: one user can save changes to a published page as a draft, and another user can approve and publish them.


