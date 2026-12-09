# Self-serve custom domains

> This page covers how to set up your own custom domains in the Braze dashboard. Custom domains allow you to use a branded shortened link that reflects your brand's identity instead of a generic shortened link or a Braze-managed domain—improving user trust and campaign engagement with SMS links.

With self-serve custom domains, you can configure and manage your own custom domains for SMS, RCS, and WhatsApp—directly from your Braze dashboard. You can easily add, monitor, and manage up to 10 custom domains in one place.

## Benefits of self-serve custom domains

- **Streamlined setup:** Configure your domains on the **Company Settings** page, reducing setup time.
- **Enhanced transparency:** Receive real-time updates on your domain’s setup status through banners in the dashboard.
- **Proactive notifications:** Get immediate alerts when your custom domain is connected or if any configuration errors occur.

## Domain requirements

- Domains must be procured, owned, and managed by you. This can be done through a domain registrar, such as GoDaddy, Amazon Route 53, or Cloudflare.
- The domain used for this feature must be:
  - Unique (different from your website domain)
  - Can't be used to host any web content
    - You can also use unique subdomains. For example, the domain `braze.com` could have subdomains of `sms.braze.com` or `whatsapp.braze.com`.

## Delegate your custom domain

We require you to delegate your custom domain to Braze so that we can facilitate proper routing and infrastructure compatibility with our link shortening and click tracking services. When you delegate your domain to Braze, we automatically handle the certificate renewal to prevent a lapse in service.

**Important:**


You have 45&nbsp;days from starting setup to add the DNS records from Braze to your DNS provider. During that window, Braze refreshes Cloudflare validation so pending setup stays valid. If DNS isn't verified by the deadline, the domain becomes **Expired**. Restart setup from the **SMS/RCS and Messaging Apps Domains** page to generate new records.




## Add a custom domain

1. In Braze, go to **Company Settings** > **SMS/RCS and Messaging Apps Domains**.
!["SMS/RCS and Messaging Apps Domains" page with several domains listed.](https://www.braze.com/docs/assets/img/main_page.png?633343c437c73b174a84d8f95ba802cf)

{: start="2"}
2. Select **Add Domain** to begin a new custom domain setup.
3. Enter the custom domain you've purchased into our in-app input, which uses our existing validation logic for proper formatting, then select **Next** and **Submit**.

!["Add Domain" button on the "SMS/RCS and Messaging Apps Domains" page.](https://www.braze.com/docs/assets/img/custom_domain_button.png?f42c35c4b94c3cb2af69f16b72de0e6a){: style="max-width:70%;"}

{: start="4"}
4. Have your technical team (such as engineering or IT) add the DNS records shown in Braze to your domain's DNS configuration. New custom domains use A and AAAA records. Your team must add these records within 45 days.
  - If you need additional time to update your DNS records, you can restart the process and generate a new set of DNS records for your domain.

Braze polls your DNS configuration roughly every 30 minutes to check for updates.

!["DNS record" section with 3 steps to complete to finish setting up your domain.](https://www.braze.com/docs/assets/img/dns_record.png?59f7e4282cec284d0b29951a054735b9)

**Note:**


Your domain progress is saved automatically. If you need to exit mid-flow, you can resume later by selecting the pending domain entry on the **SMS/RCS and Messaging Apps Domains** page.



### Ongoing management and usage

After your domain is verified, your custom domains appear in the table on the **SMS/RCS and Messaging Apps Domains** page with status indicators. You can immediately use connected domains across multiple subscription groups, workspaces, and across SMS, RCS, and WhatsApp channels.

![List of custom domains and statuses.](https://www.braze.com/docs/assets/img/custom_domain_statuses.png?d8b2e50e2c5af7aa7c0533d46112a0c8){: style="max-width:60%;"}

Live monitoring alerts you in the Braze dashboard if any of your active domains have an issue, so that your custom links remain usable. If you encounter any issues, refer to the in-app error details or contact Braze [Support](https://www.braze.com/docs/user_guide/administer/personal/braze_support) for assistance.

## DNS records for custom domains

When you add a custom domain, Braze shows the DNS records to add with your DNS provider. These records tell browsers and devices where to send clicks on your shortened links. Add the records exactly as they appear in Braze.

New custom domains use A and AAAA records. Older custom domains that still use a CNAME record continue to work. If your domain is eligible for migration, its page in Braze shows a migration panel. For steps, see [Migrate a CNAME custom domain](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/custom_domains/migrate_cname).

| Records | Points to | Used for |
| --- | --- | --- |
| A and AAAA | An IPv4 address (A) and an IPv6 address (AAAA) | New custom domains (default) and migrated domains |
| CNAME | Another domain name | Older custom domains that haven't migrated yet |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="DNS record types for custom domains" }

With A and AAAA records, your domain points directly to the Braze link infrastructure instead of to a domain name shared with other customers, so an issue with a shared domain doesn't affect your links.

## Assign custom domains to subscription groups

After they're configured, custom domains can be assigned to one or multiple SMS, RCS, and WhatsApp subscription groups.

1. Go to **Audience** > **Subscription Group Management**.
2. Find and select your subscription group in the list.
3. Under **Subscription Group Details**, select a domain in the **Link Shortening Domain** dropdown. The dropdown organizes domains into two groups:
   - **Custom domains** (tagged as "Recommended"): Your configured custom domains
   - **Braze domains:** Braze-managed short domains (`brz.ai`, `brz.is`, `brz.sh`, `brz.so`)

Campaigns sent with link shortening turned on use the assigned domain associated with your SMS, RCS, or WhatsApp subscription group.

## Delete a custom domain

You can delete Cloudflare-based custom domains, including those that use A and AAAA or CNAME records. Legacy Fastly-based custom domains can't be deleted.

You can only delete a domain if no subscription groups are using it as their **Link Shortening Domain**.

1. Reassign any subscription group that uses the domain as its **Link Shortening Domain**.
2. Go to **Company Settings** > **SMS/RCS and Messaging Apps Domains**.
3. Select the domain you want to delete.
4. Select **Delete domain**. In the confirmation modal, select **Delete domain** again.

**Important:**


All links that use the domain stop working, including links in messages you've already sent. Update or archive any active messages that use it first.



## Frequently asked questions

### Can delegated domains be shared across multiple subscription groups?

Yes. A single domain can be used with multiple subscription groups. To do so, select the domain for each subscription group that it should be associated with.

### Can delegated domains be shared across multiple workspaces?

Yes. Domains can be associated with subscription groups in multiple workspaces, assuming the workspaces are contained within the same company.

### How many custom domains can I add?

You can add up to 10 custom domains per dashboard. Braze may configure a higher limit for your company on request.

Domains in **Pending** or **Error** status count toward this limit. Delete them or resolve the error on the **SMS/RCS and Messaging Apps Domains** page. For steps, see [Delete a custom domain](#delete-a-custom-domain).

### What happens if I don’t update my DNS records within 45 days?

You have 45&nbsp;days from starting setup to add the DNS records from Braze to your DNS provider. During that window, Braze refreshes Cloudflare validation so pending setup stays valid. If DNS isn't verified by the deadline, the domain becomes **Expired**. Restart setup from the **SMS/RCS and Messaging Apps Domains** page to generate new records.


### Am I notified if there is an error during the DNS update process?

Yes. If there’s an error, you’ll receive a banner in the Braze dashboard detailing the issue along with steps to resolve it. 

### Can I use a custom domain across multiple channels?

Yes. After a custom domain is verified, it can be used in all SMS, RCS, and WhatsApp subscription groups across all workspaces within a dashboard.

### Do I need to migrate my existing custom domains?

If your domain was set up with a CNAME record, migrate it to A and AAAA records when the migration panel appears on the domain page. New domains already use A and AAAA records and don't need this migration. For steps, see [Migrate a CNAME custom domain](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/custom_domains/migrate_cname).

### What if I have questions or need further support?

For more detailed guidance on setting up and managing custom domains, including troubleshooting steps and technical requirements, [contact Support](https://www.braze.com/docs/user_guide/administer/personal/braze_support).
