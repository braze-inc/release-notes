# API-triggered and action-based campaigns

> When setting up campaigns, it's a good practice to test your messages before launching. This reference article covers creating a test user segment for inspecting API requests, payloads, and deliverability logs.

## Step 1: Create a test user segment

The only way to test the triggering of a campaign with the API or custom event is to push the campaign live. As part of rolling out a new campaign, we strongly recommend adding a test user segment to campaigns when testing triggering deliverability. This provides a safety net so that even if a campaign is accidentally sent, it only goes to internal users.

1. **Import test users**<br>Test users can be imported to Braze through a CSV or a one-off batched request through [Postman](https://www.braze.com/docs/api/postman_collection). When importing these users, set a custom attribute on their profiles (such as `internal_test_user: true`) that can be used to build a test group segment. <br><br>
2. **Add test users as Braze-recognized test users**<br>[Marking your test users as Braze-recognized test users](https://www.braze.com/docs/user_guide/administer/global/user_management/internal_groups) in the dashboard gives you access to verbose logging for each user, allowing you to inspect API requests, their payloads, and view deliverability logs. These logs can help you determine if there were any issues delivering campaigns to end users. <br><br>
3. **Create segment**<br>To create a test user segment, create a segment of users with the `internal_test_user` custom attribute set to `true`. This segment can be removed when the campaign goes live. 

## Step 2: Testing sends

Next, you can do a test send from the Braze dashboard or use Inbox Vision (email only) to see what the layout looks like while the campaign is still in draft mode. Composer test sends validate content and rendering; they do not fully replace launching to a limited test segment when you need to confirm trigger timing. For channel prerequisites (including push tokens for in-app message and Content Card tests), see [Test-send prerequisites by channel](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages/#test-send-prerequisites-by-channel).

You can then send the campaign to your test user segment to verify it is behaving as expected. Regardless of whether the campaign is API-triggered or action-based, use Postman to send a one-off request to the Braze API, triggering the campaign. 

## Step 3: Use Braze logging to inspect inbound results

Use Braze logging to troubleshoot triggering, sending, and event problems. 
- The [event user log](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/event_user_log) will show you the raw payload of the API-trigger request, the custom event triggering the campaign, and any associated trigger or event properties.
- [Messaging Observability](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder/messaging_observability) shows why a particular message may not have been sent.

## Step 4: Remove the test segment and roll out the campaign

Once the message is triggering and rendering properly with all clicked links registered, you can remove the segment and update the campaign. If you prefer to start a new campaign so that the few test user impressions are not included, you can duplicate the campaign and restart it without the test user segment. 
