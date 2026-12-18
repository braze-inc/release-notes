# Message Activity Log {#dev-console-troubleshooting}

> The **Message Activity Log** gives you the opportunity to see any messages (especially error messages) associated with your campaigns and sends.

You can see API campaign transactions, troubleshoot details on failed messages, and gather insight on how to improve notification delivery or solve existing technical issues.

To access the log, go to **Settings** > **Setup and Testing** > **Message Activity Log**.

![Message Activity Log](https://www.braze.com/docs/assets/img_archive/message_activity_log.png?6577302323ab3f2df3196a973320b8d3)

**Tip:**


In addition to this article, we also recommend checking out our [Quality Assurance and Debugging Tools](https://learning.braze.com/quality-assurance-and-debugging-tools-in-the-dashboard/) Braze Learning course, which covers how to use the Message Activity Log to conduct your own troubleshooting and debugging.



You can filter by the following content logged in the **Message Activity Log**:

- Push notification errors
- Mail errors
- API message records
- REST API connected audience errors
- User aliasing errors
- A/B testing errors
- SMS/MMS errors
- WhatsApp errors
- Live Activity errors
- **Bad User Triggers**
- Braze Agents [daily invocation limit](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#monitor-your-agent) errors
- Braze Agents unavailable [model](https://www.braze.com/docs/user_guide/brazeai/agents/reference#models) errors

**Bad User Triggers** are logged when an API-triggered campaign or Canvas names a recipient Braze can't find. For a single-recipient email campaign, or a single-recipient Canvas, Braze retries the lookup, so this entry can appear even when a later retry finds the profile and the message is sent. To check whether the message was sent, see [Failures](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures).

These messages can come from our own system, your apps or platforms, or our third-party partners. This can result in an infinite number of messages that can appear in this log.

## Events in Messaging Observability

The following events are reported in [Messaging Observability](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability) instead of the **Message Activity Log**. To troubleshoot these events for a campaign or Canvas, open Messaging Observability and filter the **Event log** by event or user ID.

| Event | Where to find it in Messaging Observability |
| --- | --- |
| Liquid `abort_message` calls and other aborted messages | [Liquid abort](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures) failure, or the matching [suppression](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#suppressions) for other abort reasons |
| Webhook errors | [Webhook failed](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures) failure |
| Connected Content errors | [Connected Content failed](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures) failure |
| SMS rejection, SMS delivery failure, and WhatsApp failure errors | [Failures](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures) |
| Missing or invalid push credentials | [Push credentials invalid](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability#failures) failure |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Events in Messaging Observability" }

## Understanding log messages

To determine what your messages mean, pay attention to the wording of each message and the columns that correspond with it, as it can help you troubleshoot using context clues.

### API campaign payloads

The Message Activity Log records different information depending on the type of API campaign. The [`/messages/send` endpoint](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages/) logs the message body (messages) in API message records, while the [`/campaigns/trigger/send` endpoint](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns) does not log the request payload or `api_trigger_properties` in the Message Activity Log.

### Common messages

There are some common message types you might see, and some might even provide troubleshooting links to help you diagnose and fix issues.

The following messages listed are for example purposes and may not exactly match what is displayed in your log's **Message** column.

| Message Type | Potential Message | Description |
|---|---|---|
| Soft Bounce | The email address same@example.com soft bounced. | The email address was valid and the email message reached the recipient's mail server, but was rejected for a "temporary" issue. <br><br>Common soft bounce reasons include: {::nomarkdown} <ul> <li> The mailbox was full (the user is over their quota) </li> <li> The server was down </li> <li> The message was too large for the recipient’s inbox </li>  </ul> {:/} If an email has received a soft bounce, we usually retry within a 72 hour period, but the number of retry attempts varies from receiver to receiver. |
| Hard Bounce | The email account that you tried to reach does not exist. Try double-checking the recipient's email address for typos or unnecessary spaces. | Your message never reached this person's inbox because there was no inbox to reach. If you want to dig further in, messages like this can sometimes have links in the **View Details** column that allow you to view the intended recipient's profile.|
| Block | Spam message is rejected because of anti-spam policy. | Your message got categorized as spam. This mail error is logged for a user if we’ve received an event from the ESP indicating the email was dropped. It might just be for that intended recipient, but if you're seeing this message a lot, you might want to re-evaluate your send habits or the content of your message. Also, think back—did you [warm up your IP](https://www.braze.com/docs/user_guide/channels/email/email_setup/ip_warming)? If not, contact Braze for advice on getting this going.|
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Common messages" }

### Why isn't my message listed here?

The messages in the Message Activity Log can come from a variety of sources: Braze, your apps or platforms, or our third-party partners. This means there is an infinite number of messages that could possibly appear in this log—as you can imagine, we can't list them all!

Some events, such as Liquid aborts, webhook failures, and Connected Content failures, are reported in Messaging Observability instead. For the full list, see [Events in Messaging Observability](#events-in-messaging-observability).

For example, some potential "Block" messages, in addition to the one listed in the preceding table, could be:

- Unfortunately, messages from [_IP_ADDRESS_] weren't sent. Please contact your Internet Service provider since part of their network is on our block list.
- Message rejected due to local policy.
- The message was blocked by the receiver as spam.
- Service unavailable, Client host [_IP_ADDRESS_] blocked using Spamhaus.

## Storage retention period

Errors from the last 60 hours are available in the Message Activity Logs. Logs that are more than 60 hours old are cleaned and no longer accessible.

### Number of error logs stored

The number of saved logs is influenced by several conditions. For example, if a scheduled campaign is sent to thousands of users, we would potentially see a sample of the errors in the Message Activity Log instead of all errors. The following is an overview of conditions affecting how many logs are saved:
- Up to 20 error logs of the same error type are saved for the same campaign or Canvas step within one fixed clock hour for the following error types:
    - A/B Testing errors
- Up to 20 push notification error logs of the same error type are saved for the same campaign or Canvas step and app combination for the following error types:
    - Invalid Push Token
    - Token Errors
    - Quota Exceeded
    - Retries Timed Out
    - Invalid Payload
    - Unexpected Error
- Up to 20 **Bad User Triggers** logs are saved for the same campaign or Canvas within one fixed clock hour.
- Up to 100 error logs of the same error type are saved for the same app within one fixed clock hour for the following error types:
    - Live Activity error (No push credential)
    - Live Activity error (Invalid push credential)
    - Other Live Activity errors
    - APNS Feedback Removed Token errors
- Up to 100 error logs of the same error type are saved for the same campaign or Canvas step within one fixed clock hour for the following error types:
    - Email Soft Bounce errors
    - Email Hard Bounce errors
    - Email Block errors
- Up to 100 user aliasing error logs are saved for the same workspace within one fixed clock hour.

## Test sends

The **Message Activity Log** shows test logs for these messaging channels:

- SMS
- WhatsApp
- LINE
- KakaoTalk
- Webhook

Test send logs are not available for the following channels: email, Content Cards, in-app messages, and push.

Test send logs are prefixed with "[TEST SEND]", but it's not guaranteed that all test send logs have the prefix.
