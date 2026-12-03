# [![Braze Learning course](https://www.braze.com/docs/assets/img/bl_icon3.png?5f6465f63e399dec15d7020b6f4d2452)](https://learning.braze.com/the-braze-support-portal/){: style="float:right;width:120px;border:0;" class="noimgborder"}Braze Support

> Learn how to contact Braze Support, check for known issues before you submit a case, write an effective support case, and manage Braze Support Portal access for your company.

## Contact Braze Support

How you submit a case depends on whether you're a designated support contact. Designated support contacts are users your company has given access to the Braze Support Portal, where they can file cases and view all support cases for your company.

Contact Braze Support in one of the following ways:

- **BrazeAI Operator<sup>TM</sup>:** Go to **Support** > **Get help with Operator** to start a conversation. Operator uses your conversation and the current screen to troubleshoot your issue.
- **Support Portal:** If you're a designated support contact, go to [support.braze.com](https://support.braze.com) to file cases and view all support cases for your company.
- **Web form:** If you aren't a designated support contact, use the web form. To open it, go to **Support** > **Get help with Operator** and select the **File a support ticket** link in Operator's greeting. If Operator isn't available for your company, go to **Support** > **Get help** instead. The form starts with a **Need help?** page that suggests related articles as you describe your issue, then shows the support case form. You don't need to try Operator before you use the web form.

### File a case with Operator

If Operator can't resolve your issue, select <i class="fa-regular fa-circle-question"></i> **File a support ticket** on Operator's response, or ask Operator to file a case. Operator drafts the case from your conversation. Review the subject, description, and priority, then select **Submit**. Operator files the case directly with Braze Support, so you don't need to use the Support Portal or the web form. If you don't see this option, use the Support Portal or the web form instead.

For more information, see [File support tickets with BrazeAI Operator](https://www.braze.com/docs/user_guide/brazeai/operator/support_tickets).

## Before you submit a case

### Check Braze system status

Before you file a case about an outage or delay, check whether Braze has already reported an incident:

- In the dashboard, open the **Support** menu. The status indicator at the top of the menu shows the current system status. For more information, select **View details**.
- Go to the [Braze status page](https://braze.statuspage.io/) to see active incidents and scheduled maintenance.

### Troubleshoot dashboard load issues

If the Braze dashboard isn't loading correctly, try the following before you contact Support:

1. [Check Braze system status](#check-braze-system-status) for an active incident.
2. Open the dashboard in a different browser or an incognito or private window.
3. [Clear your browser cache and cookies](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account#clearing-your-browser-cache-and-cookies).
4. Disable ad blockers and browser extensions, then reload the dashboard.
5. If you use a VPN, disconnect and try again.

If your browser developer console shows `ERR_BLOCKED_BY_CLIENT`, an extension or ad blocker is blocking dashboard resources. Disable the blocker for your Braze dashboard URL and reload the page.

## Best practices for submitting a support case

To help Support resolve your case faster, do the following when you submit it:

- Include specifics such as the workspace, the URL of the affected campaign or segment, and any relevant external IDs.
- Share a sample of affected users instead of the entire segment.
- Describe what you expected to happen and what actually happened.
- Attach screenshots that show the problem.
- Select the severity level that matches the impact of the issue.

**Important:**


Select "Critical" only when your production instance is down and all work in Braze has stopped.



## After you submit a case

Whether you use the Support Portal or the web form, you receive a confirmation email after your case is created. If you don't see the email:

1. Check your spam or junk folder.
2. If you used the web form, check whether a browser extension or privacy setting blocked the submission. The web form shows "Thanks for your submission!" even if the submission didn't go through.
3. If you're a designated support contact, check the **My Org's** views in the Support Portal to see whether the case was created.
4. If you still can't confirm that your case was created, contact your Braze account manager or email [support@braze.com](mailto:support@braze.com) before you submit the case again.

## Support Portal access

Only designated support contacts can access the Support Portal.

### Check your Support Portal access

Your Braze dashboard login doesn't give you access to the Support Portal. To use the portal, all of the following must be true:

1. The Support Portal is enabled for your company. If it isn't, contact your Braze account manager.
2. A user with the "Edit Dashboard Users" permission has set you as a designated support contact. For steps, see [Add designated support contacts](#add-designated-support-contacts).
3. You've set a password for the portal. After you're set as a designated support contact, the Support Portal sends you a welcome email with a link to set your password.

If you're unsure whether you're a designated support contact, ask a user at your company who has the "Edit Dashboard Users" permission, or contact your Braze account manager.

If you get an error such as `Check your entry` when you log in to the Support Portal, make sure you've set a portal password by using the link in your welcome email. If you've already set a password or could log in before, use the web form to file a support case.

### Add designated support contacts

Designated support contacts can access all support cases for your company, regardless of who submitted them. There's no limit on how many designated support contacts your company can have.

To set a designated support contact, you need the "Edit Dashboard Users" permission, and the user must have confirmed their Braze account. The designated support contact option doesn't appear for unconfirmed users.

1. Go to **Settings** > **User Management** and search for the user by name or email address.
2. Select the user's name or hover over their row, then select **Edit** from the menu. The **Edit user** page opens.
3. Select **Set this user as a Designated Support Contact for Braze Support Portal**.

If you get an error that your company isn't enabled for designated support contacts, contact your Braze account manager.

### View cases from your company

If you're a designated support contact, use the **My Org's** filter views in the Support Portal to view all cases submitted by users in your company. These views include cases from every submission channel: Operator, the web form, email, and the portal.
