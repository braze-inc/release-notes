# Deliverability Center

> The Deliverability Center provides more insight into your email performance by supporting the use of [Gmail Postmaster Tools](https://www.gmail.com/postmaster/) to track data on emails sent and gather data about your sending domain.

Email deliverability is the core of campaign success. Using the Deliverability Center in the Braze dashboard, you can view your domains by **IP Reputation** or **Delivery Errors** to discover and troubleshoot any potential issues with email deliverability.

## Prerequisites

| Requirements | Description |
| --- | --- |
| "View Usage Data" or "View Dashboard Reports" [permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) | Open the Deliverability Center and view deliverability data |
| "Edit Technology Partners" [permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) | Connect or disconnect Google Postmaster |
| Google Postmaster Tools account | A Google Postmaster Tools account for the domains you want to monitor. Set this up before you [integrate Google Postmaster](#integrating-google-postmaster). Sending domains under [verified domains](#google-postmaster-data-for-verified-domains) don't need one. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Deliverability Center prerequisites" }

## Google Postmaster data for verified domains

If you use [verified domains](https://www.braze.com/docs/user_guide/channels/email/email_setup/setting_up_ips_and_domains/verified_domains), Braze registers each sending domain under your verified domains with Google Postmaster Tools when the sending domain becomes active. Braze publishes the verification record in the delegated zone and syncs the domain's Gmail data to the Deliverability Center daily. You don't need a Google Postmaster Tools account or a Google Postmaster connection for these domains.

- Data appears in the Deliverability Center of each workspace that the sending domain is assigned to.
- Google reports data for a domain only after it receives enough Gmail traffic. A new sending domain can take a day or more to show data, and a low-volume domain may show none.
- Data for these domains appears whether or not the workspace also connects its own Google Postmaster account.

To also see a sending domain in your own Google Postmaster Tools account, add the domain there and contact [Braze Support](https://www.braze.com/docs/user_guide/administer/personal/braze_support) with the verification record that Google gives you. Braze manages DNS for the delegated zone, so you can't add the record in your own DNS.

## Set up your Google Postmaster account

Before connecting to the Deliverability Center, you'll need to set up a Google Postmaster Tools account. You can use a work or personal Gmail account to set up your Google Postmaster. 

1. Go to the [Google Postmaster Tools dashboard](https://postmaster.google.com/managedomains?pli=1).
2. At the bottom of the page, select <i class="fas fa-plus-circle"></i> **Add domain**.
3. Enter your root (parent) domain to authenticate your email. Be sure the TXT record is tied to this root (parent) domain, **not** the subdomain you're using through Braze. Verifying the root (parent) domain lets you add subdomains in Postmaster Tools. You may still need to verify each sending subdomain before Braze can show its metrics. For example, by verifying `braze.com`, you can later add `demo.braze.com` as a separate subdomain in Postmaster Tools to see subdomain-level metrics.
4. Google generates a TXT record that can be added directly to your domain's DNS. This is generally owned by whoever manages your DNS. For information and guidance on how to update your specific DNS, check out [Verify your domain (host-specific steps)](https://support.google.com/a/topic/1409901).
5. Select **Next**. <br>![An example domain "demo.braze.com" to authenticate an email.](https://www.braze.com/docs/assets/img_archive/domain_authentication.png?7a58b0775114c0107276d811cfa25c47)
6. After the TXT record is added to the DNS, return to the Google Postmaster Tools dashboard and select **Verify**. This step confirms you own the domain, so you can access Gmail deliverability metrics in your Postmaster account. <br>![A prompt to verify ownership of the domain "demo.braze.com".](https://www.braze.com/docs/assets/img_archive/domain_verification.png?99352981da9513df6dcf6052688c3ea1)
7. After verifying the root (parent) domain, add your sending subdomains to Google Postmaster.

### Verify sending subdomains

The Deliverability Center only shows domains that exactly match your Braze sending domains and that your connected Google account has verified access to in Postmaster Tools. Add and verify each sending subdomain, not only the root domain.

**Note:**


Google Postmaster Tools may require you to verify each subdomain separately before its data is available to Braze.



If your subdomains show as "Unverified" after you add them, select **Verify** next to each subdomain in Google Postmaster Tools.

If Google requests a new verification record, use either TXT or CNAME verification. If your subdomain already has a CNAME record for email sending, DNS doesn't allow other records on a name that has a CNAME. Use CNAME verification on a child label instead. Google provides a record such as:

```
LABEL.mail.example.com CNAME gv-VERIFICATION_STRING.dv.googlehosted.com
```

Replace `LABEL` with the label Google assigns for the verification record. Replace `VERIFICATION_STRING` with the unique string Google assigns for your domain. This record doesn't conflict with the existing CNAME at `mail.example.com`.

If you use [verified domains](https://www.braze.com/docs/user_guide/channels/email/email_setup/setting_up_ips_and_domains/verified_domains), Braze manages DNS for the delegated zone, including your sending subdomains, and shows their Gmail data without this setup. For details, see [Google Postmaster data for verified domains](#google-postmaster-data-for-verified-domains).

## Integrate Google Postmaster {#integrating-google-postmaster}

Before setting up your Deliverability Center, check that your domains have been [added to the Gmail Postmaster Tools](https://support.google.com/mail/answer/9981691?hl=en).

How you integrate depends on whether you've connected Google Postmaster to Braze before:

- **New connection:** If you've never connected Google Postmaster to Braze, follow [Connect Google Postmaster](#connect-google-postmaster).
- **Existing v1 connection:** If you connected Google Postmaster to Braze before Postmaster Tools v2, follow [Migrate from Postmaster Tools v1](#migrate-from-postmaster-tools-v1) by November 30, 2026.

### Connect Google Postmaster

1. Go to **Analytics** > **Email Performance**.
2. Select the **Deliverability Center** tab. <br>![A Deliverability Center with Google Postmaster unconnected.](https://www.braze.com/docs/assets/img_archive/deliverability_center1.png?029403b4fd3b22923056edc2f31d0f8b)
3. Select **Connect with Google Postmaster**. 
4. Select your Google account, review the permissions, and then select **Allow**. Braze requests the following access:

| Permission | What Braze uses it for |
| --- | --- |
| View email traffic metrics for your Postmaster Tools domains (`postmaster.traffic.readonly`) | Reading domain statistics and compliance status, such as authentication, encryption, user-reported spam, and delivery errors. |
| View the domains you have registered with Postmaster Tools (`postmaster.domain`) | Reading the list of your registered domains so Braze can show them in the Deliverability Center. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Google Postmaster permissions" }

**Note:**


Google's consent screen may describe the domain permission as also allowing apps to add, remove, or verify domains. Braze uses it only to read your list of registered domains.



Your verified domains display in the Deliverability Center. 

![Two verified domains for Google Postmaster with a medium and low reputation.](https://www.braze.com/docs/assets/img_archive/deliverability_center2.png?e17db90d8f5d62e9e50334257df43d2b)

You can also access Google Postmaster in the Braze dashboard by going to **Partner Integrations** > **Technology Partners** > **Google Postmaster**. After integrating, Braze pulls reputation and error data for the last 30 days. The data may not be immediately available and could take several minutes to populate.

### Migrate from Postmaster Tools v1

**Important:**


All users with an existing Google Postmaster connection must migrate to v2 by November 30, 2026, to avoid the risk of gaps in data.



Google is deprecating the old Postmaster Tools (v1) and has released a next-generation version (v2) with a modern user interface and new dashboards, including a Compliance dashboard to help monitor adherence to Gmail's sender guidelines. For more information, refer to [Google's announcement about the new Postmaster Tools](https://support.google.com/mail/answer/16594218?hl=en).

To migrate, reconnect with the new v2 permissions:

1. Go to **Partner Integrations** > **Technology Partners** and open **Google Postmaster**.
2. Select **Change Account**.
3. Sign in with any Google account that can access your domains in Postmaster Tools, review the permissions, and then select **Allow**. Google's v2 consent screen requests two permissions rather than the single permission v1 required, so you may see a different prompt than before. For details, refer to the permissions table in [Connect Google Postmaster](#connect-google-postmaster).

After you reconnect, you gain access to the new dashboards and data.

Braze lists the stored Google account under **Connected User**, even when the page shows a disconnected banner, and sends the reconnect reminder to the dashboard user who originally set up the connection.

### Invalid or expired authorization

If you receive an alert that Google Postmaster Tools authorization credentials are invalid, email sending from Braze is **not** affected. Only the connection between Braze and Google Postmaster breaks, which stops Gmail reputation and error data from syncing to the Deliverability Center until you reconnect.

To restore the integration, go to **Partner Integrations** > **Technology Partners**, open **Google Postmaster**, and select **Change Account**. Sign in with any Google account that can access your domains in Postmaster Tools, and then select **Allow**.

Select **Disconnect** only if you want to remove the connection and clear the stored Google account. After disconnecting, you can set up the connection again by following the steps in [Connect Google Postmaster](#connect-google-postmaster).

### Metrics and definitions

The following metrics and definitions apply to Google Postmaster Tools.

**Important:**


Google deprecated the Postmaster Tools v1 API in September 2026 and discontinued *IP Reputation* and *Domain Reputation*. The v2 API does not include these metrics. If you have historical data from before that deprecation, it remains visible in the Deliverability Center. Braze no longer collects new data for these metrics.

To monitor email health with Gmail, use *Authentication* (SPF, DKIM, DMARC), *Encryption* (TLS), *User-Reported Spam*, *Delivery Errors*, and *Compliance*.



#### IP reputation 

To help understand the ratings for IP reputation, refer to this table:

| Reputation Rating | Definition |
| ----- | ---------- |
| High | Has a good track record of generating low spam complaints (such as users clicking the "spam" button). |
| Medium/Fair | Known to generate positive engagement but occasionally receives spam complaints. Most of the emails from this domain are sent to the inbox, except when spam complaints increase. |
| Low | Known to receive elevated rates of spam complaints regularly. Emails from this sender are likely to be filtered to the spam folder. |
| Bad | Has a history of receiving elevated rates of spam complaints. Emails from this domain are almost always rejected at connection time or filtered to the spam folder. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="IP reputation" }

**Important:**


The spam complaint data shown in Braze is based on feedback loop (FBL) reports from email providers who share them, such as Microsoft, Yahoo, and Comcast. When users at these providers report mail as spam, those complaints are sent back to Braze.

However, Gmail and iCloud do not operate traditional feedback loops and do not report spam complaints back to Braze. This means:

- Spam complaints from Gmail users are not included in Braze metrics or available in Snowflake or Currents data.

- You can view Gmail spam data only as aggregate percentages in [Gmail Postmaster Tools](https://www.gmail.com/postmaster/), not as individual addresses.

- If you see high spam rates in Gmail Postmaster Tools, those numbers do not match your Braze spam complaint metrics because Gmail doesn't share that data with senders.



#### Domain reputation 

Use the following table to help monitor and understand your domain reputation ratings to help avoid being filtered into a spam folder.

| Reputation Rating | Definition |
| ----- | ---------- |
| High | Has a good track record of very low spam complaints. Complies with Gmail’s sender guidelines. Emails are rarely filtered into the spam folder. Has a good track record of a very low spam rate. Complies with [Gmail's sender guidelines](https://developers.google.com/gmail/markup/registering-with-google). |
| Medium/Fair | Known to generate positive engagement, but has occasionally received a low volume of spam complaints. Most of the emails from this domain reach the inbox (except when there is a notable increase in spam levels). |
| Low | Known to receive spam complaints regularly. Emails from this sender are likely to be filtered to the spam folder. |
| Bad | Has a history of receiving elevated rates of spam complaints. Emails from this domain are almost always rejected at connection time or filtered to the spam folder. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Domain reputation" }

#### Authentication

Use the authentication dashboard to review the percentage of emails that have passed Sender Policy Framework (SPF), DomainKeys Identified Mail (DKIM), and Domain-based Message Authentication, Reporting and Conformance (DMARC).

| Graph Type | Definition |
| ----- | ---------- |
| SPF | Shows the percentage of emails that passed SPF versus all emails from the domain that attempted SPF. This excludes any spoofed mail. |
| DKIM | Shows the percentage of emails that passed DKIM versus all emails from the domain that attempted DKIM. |
| DMARC | Shows the percentage of emails that passed DMARC alignment versus all emails received from the domain that passed either SPF or DKIM. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Authentication" }

#### Encryption

Refer to this table to understand what percentage of your inbound and outbound traffic is encrypted.

| Term | Definition |
| ----- | ---------- |
| TLS Inbound | Shows the percentage of incoming mail (to Gmail) that passed TLS versus all mail received from that domain. |
| TLS Outbound | Shows the percentage of outgoing mail (from Gmail) accepted over TLS versus all mail sent to that domain. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Encryption" }

For more ideas on improving deliverability, read [Deliverability pitfalls and spam traps](https://www.braze.com/docs/user_guide/channels/email/email_setup/deliverability_pitfalls_and_spam_traps). Be sure to reference our [Email best practices](https://www.braze.com/docs/user_guide/channels/email/best_practices) for things you should check for before sending an email campaign.

## Set up Microsoft Smart Network Data Services (SNDS) {#set-up-microsoft-smart-network-data-services-snds}

If Microsoft is your main mailbox provider, you can view Microsoft SNDS data in the Deliverability Center. This includes dedicated sending IPs for workspaces that use Amazon SES, SendGrid, or SparkPost. Use this data to monitor IP health and understand how Microsoft inbox providers are rating your sending.

Microsoft SNDS is a free Microsoft service that reports how Microsoft inbox providers evaluate mail sent from your dedicated sending IPs. SNDS data is based on email actually delivered to Microsoft mailbox providers such as Outlook, Hotmail, and Live. It includes IP-level data on spam complaints and sending volume.

**Important:**


If you don't see your data in the Deliverability Center, contact [Braze Support](https://www.braze.com/docs/user_guide/administer/personal/braze_support) with a list of your IP addresses.



![An example of results from Microsoft SNDS, including sample IPs, recipients, RCPT commands, data commands, filter result, and complaint rate.](https://www.braze.com/docs/assets/img_archive/deliverability_center_msnds.png?a1e1ffcbaba60280a7997a425fa520d1)

### Metrics and definitions

The following metrics apply to Microsoft SNDS.

#### Recipients

This metric refers to the number of recipients on messages transmitted by the IP.

#### DATA commands

This metric tracks the number of DATA commands sent by the IP. DATA commands are part of the SMTP protocol used to send mail.

#### Filter results

Refer to this table to understand the filter results 

| Result | Definition |
| ----- | ---------- |
| Green | Judged to be spam by Microsoft’s spam filter up to 10% of the given time frame. |
| Yellow | Judged to be spam by Microsoft’s spam filter between 10% and 90% of the given time frame. |
| Red | Judged to be spam by Microsoft’s spam filter more than 90% of the given time frame.| 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Filter results" }

#### Complaint rate

This is the fraction of the time that a message received from the IP is complained about by a Hotmail or Windows Live user during the activity period. Users have the option of reporting almost all messages as junk via the web user interface. 

To calculate the complaint rate, divide the number of complaints by the number of message recipients.  

| Result | Definition |
| ----- | ---------- |
| Less than 0.3% | The ideal complaint rate. |
| More than 0.3% | Review your sign-up process, and ensure your unsubscribe link is working. Also, consider whether the mail could be better personalized to your audience. |
| More than 100% | Note that SNDS displays complaints for the day they were reported, not retroactively against the day the complained-about mail was delivered. | 
{: .reset-td-br-1 .reset-td-br-2 aria-label="Complaint rate" }

#### Spam trap hits and trap message period

**Important:**


Microsoft no longer includes spam trap hit counts or trap message period data in SNDS reports. For more information, see [Microsoft's SNDS announcement](https://substrate.office.com/ip-domain-management-snds/snds).



Spam trap hits were the number of messages sent to "trap accounts," which are accounts maintained by Outlook.com that don't solicit any mail.

The trap message period start and end columns showed when the first and last messages sent to trap accounts were received from the IP during the activity period.

**Tip:**


If you're looking for records related to one of your verified domains in Braze, note that the Deliverability Center lists your data from Google Postmaster or Microsoft SNDS, meaning it's likely that either platform doesn't have any data to share with Braze. Alternatively, try maintaining consistent email delivery, as this can lead to a higher reputation. 



## Spam complaints and feedback loops

An email feedback loop (FBL) allows email senders to receive reports when recipients mark messages as spam. However, Gmail and iCloud do not offer traditional feedback loops, which means Braze (through SparkPost or SendGrid) does not receive spam complaint data from these providers. 

Because spam complaint data is not available from Gmail and iCloud, it's important to use other tools to monitor your email health and reputation with these major providers:

- Use [Google Postmaster Tools](https://www.gmail.com/postmaster/) to monitor *Authentication* (SPF, DKIM, DMARC), *Encryption* (TLS), *User-Reported Spam*, *Delivery Errors*, and *Compliance*. You can integrate Google Postmaster with Braze as described in [Integrate Google Postmaster](#integrating-google-postmaster). Google removed *IP Reputation* and *Domain Reputation* in September 2026.
- Apple does not provide a public Postmaster tool equivalent to Google's. Focus on maintaining strong engagement metrics and following email best practices.

To maintain good deliverability with all providers, implement a [sunset policy](https://www.braze.com/docs/user_guide/channels/email/best_practices/sunset_policies) to automatically stop sending to unengaged users. This helps prevent your emails from being marked as spam and protects your sender reputation.
