# Manage company users

> Learn how to manage users in your company account, including adding, suspending, and deleting users.

## Adding company users

You can add company users if you are a company admin (the **This user is an admin** setting) or if you have the workspace-level or team-level "Edit Dashboard Users" permission. Limited users with the "Edit Dashboard Users" permission can create and edit other limited users, but they can't create or manage company admin accounts. For more information, see [Limited users](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#limited-users).

To add a new user:

1. Go to **Settings** > **Company Settings** > **User Management** > **Company Users**.
2. Select **+ Add New User**.
3. Enter their information as prompted, including their email, department, and [user role](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#creating-a-role).
4. For users who aren't company admins, select the company-level and workspace-level [permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#edit-a-users-permissions) you want this user to have.

![Workspace-level permissions with a section for custom permissions fields.](https://www.braze.com/docs/assets/img/add_new_user_3.png?ca794c4308af6328b8641cce774f92fb)

### Invitation and activation

After you add a user, Braze sends them a welcome (activation) email from `@alerts.braze.com` asking them to confirm their email and sign in. Until they confirm, the account stays unconfirmed. On their **Company Users** profile, **Last sign in** shows **Never** until they sign in for the first time—including users who confirmed the email but haven't signed in yet. For more information, see [Access your account](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account).

If the user doesn't receive the email or the invitation expires:

- Ask them to check spam or junk folders.
- Confirm the email address on their **Company Users** profile is correct.
- Confirm with your IT team that mail from `@alerts.braze.com` isn't blocked, and that `+` aliases are allowed if you used one.
- Open the user in **Company Users** and select **Resend invitation**. You need the "Edit Dashboard Users" permission. The button appears only while the account is still unconfirmed and isn't suspended. If the invitation link expired, **Company Users** can also show **Invitation expired** next to **Last sign in**.

If the user still can't activate, delete and re-add them with the same details so Braze sends a new welcome email—see [Troubleshooting as a new user](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account#troubleshooting-as-a-new-user).

### Email address requirements

Every email address used in an [instance](https://www.braze.com/docs/user_guide/administer/personal/sdk_endpoints) must be unique. This means that if you try to add an email address that's already associated with a user who had or still has access to a company workspace in that instance, you'll see an error message. 

If your team uses Gmail and you're experiencing issues adding an email address, you can create an alias by adding a plus sign (+) like "+1" or "+test" to the email address. For example, `contractor@braze.com` can have an alias of `contractor+1@braze.com`. Emails to `contractor+1@braze.com` are still delivered to `contractor@braze.com`, but the alias is recognized as a unique email address.

To use one account across multiple companies without aliases, see [Use multi-company developers](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account#use-multi-company-developers). If you use SSO, review [Considerations for Single Sign-On (SSO)](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account#considerations-for-single-sign-on-sso) before registering with multiple email addresses.

### Can I change my Braze account's email address?

For security reasons, users cannot change the email address associated with their Braze account. If a user wants to update their email address, a company admin should [create a new account](#adding-company-users) for them with their preferred email address.

### Dashboard user limits

Braze does not enforce a general seat or headcount limit on dashboard users for a company. You can add users as needed, as long as each email address meets the [email address requirements](#email-address-requirements).

## Exporting company users

Company admins can download a roster of dashboard users and their permissions from **Company Users**. Select **Export users**—Braze emails a CSV to your address. The export includes company, workspace, and team permission rows, two-factor authentication status, and last sign-in time. There is no in-dashboard filter that exports only one team or permission set; open the CSV and filter it. For steps, see [Exporting user permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#exporting-user-permissions).

## Assigning user access and responsibilities



## Suspending company users

Suspending a user puts their account into an inactive state, where the user can no longer log in, but the data associated with their account is preserved. Only company admins can suspend or unsuspend company users. Note that suspended users may still receive notifications from Braze.

To suspend a user, go to **Settings** > **Company Settings** > **User Management** > **Company Users**, find their username, and select <i class="fa-solid fa-user-lock"></i> **Suspend**.

![Option to suspend a user.](https://www.braze.com/docs/assets/img_archive/suspend_user.png?177147332d932ebf7464e7e24eacddc4)

Company admins can also suspend a user by selecting their name from the list and selecting **Suspend user** in the footer.

![Suspend a user when editing the user details.](https://www.braze.com/docs/assets/img_archive/suspend_user2.png?51bdddb2503dfe3f7c885873dc39f50b){: style="max-width:70%;"}

### Automatic suspension for dormant accounts

If your company turns on [Suspend dormant accounts](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#dormant-accounts) in **Security Settings**, Braze also suspends dashboard users who haven't signed in for 180 days. Those users receive warning emails before suspension and a notice after they're suspended. **Company Users** shows the suspension reason for dormant accounts. To restore access, an admin must unsuspend the user from **Company Users**; the company contact is emailed when the account is reactivated. Signing in before the suspension date keeps the account active.

## Deleting company users

To delete a user, go to **Settings** > **Company Settings** > **User Management** > **Company Users**, find the user's name, and select <i class="fa fa-trash-can"></i> **Delete user**. 

To delete company users, you must be a company admin or have the company-level [Delete dashboard users](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#company-permissions) permission. Only company admins can delete other company admins. Company admins and other users can't delete their own accounts. For how delete differs from "Edit Dashboard Users", see [Nuances of user permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions#nuances-of-user-permissions). 

![Delete a user.](https://www.braze.com/docs/assets/img_archive/delete_user_new.png?10587eba02bc4a23186fb2015567bc24)

After a user is deleted, Braze does not keep any of the following account data:

- Any attributes that the user had
- Email address
- Phone number
- External user ID
- Gender
- Country
- Language
- Other similar data

Braze keeps the following account data:

- Custom attributes or test data associated with their account
- Campaigns or Canvases they created (but the user's name won't appear in them, such as appearing in the **Last edited by** column)

### Impact of deleting a dashboard user

Deleting a dashboard user does not significantly affect the assets they created within the dashboard, such as campaigns, segments, and Canvases. However, the **Created By** field for these assets displays a "null" value instead of the email address of the deleted user.

If a new dashboard user is subsequently created with the same email address as the deleted user, Braze does not re-associate the assets created by the deleted user with the new user. The new dashboard user starts with a clean slate and is not credited as the creator of any existing assets in the dashboard.

## Troubleshooting

### Reset a user's two-factor authentication (2FA)

You can't turn off two-factor authentication for a single dashboard user. Enforcement is set at the company level in [Security Settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#two-factor-authentication-2fa). For an individual user, a company admin can only **Reset** their 2FA so they set it up again on the next sign-in.

If a user can't sign in because of 2FA issues, a company admin can reset 2FA from **Settings** > **User Management** by selecting the user and choosing **Reset** under **Two Factor Authentication**. Braze Support can't reset 2FA on a user's behalf. For full steps and what happens after a reset, see [Two-factor authentication (2FA) issues](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account#two-factor-authentication-2fa-issues).

### "Unable to perform action" when adding a user

If adding a dashboard user fails with an "Unable to perform action" (or similar) error:

- Remove leading or trailing spaces and hidden characters from the email address.
- Confirm the address is a valid email format for your organization. Some special characters are rejected.
- The same email cannot be used for two dashboard users in the same [cluster](https://www.braze.com/docs/user_guide/administer/personal/accessing_your_account). If the address is already registered in another workspace on that cluster, use a distinct address or an alias such as `user+1@company.com`.

### "Email is already taken" when trying to add a user

If you try to add a new user and receive an error saying the email is already taken, but can't find them in your user list, that user most likely exists within a different instance of the same Braze dashboard cluster.

To create this new user, you can do either of the following:

1. Delete the user from the other instance before you can create them in the new one, or
2. Create the user with a different email string (such as `testing+01@braze.com`) or another email alias. 

If you don't receive the message activation in your inbox when using `testing+01@braze.com`, confirm with your IT team that you can accept messages from that kind of email address. Some administrators filter messages sent to email addresses with a `+`.

## Next steps

After adding users, manage their access:

<ul class="guide_tiles"><li><a href="/docs/user_guide/administer/global/user_management/permissions"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Permissions</span><span class="guide_tile_description">Configure what each user can do in the dashboard.</span></span></div></a></li><li><a href="/docs/user_guide/administer/global/user_management/teams"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Teams</span><span class="guide_tile_description">Organize users into groups with shared access to specific dashboard objects.</span></span></div></a></li></ul>
