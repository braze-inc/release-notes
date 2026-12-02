# Measure segment size

> This page covers how you can monitor your segment's membership and size, including what _Total_ and per-channel reachable user counts mean.

## Segment membership calculation

Braze updates the user's segment membership as data is sent back to our servers and processed, typically instantaneously. A user's segment membership will not change until that session has been processed. For example, a user who falls into a lapsed user segment when the session first starts will be immediately moved out of the lapsed user segment when the session is processed.

## Understanding reachable users

Each segment shows **Reachable users** counts for the segment overall (_Total_) and for common messaging channels. Those numbers answer different questions, so they often don't match.

| Count | What it measures |
| --- | --- |
| _Total_ | Unique users who match your segment filters (segment membership). It does not mean every user can receive a message on a specific channel. |
| Channel rows (such as _Email_, _iOS_, _Android_, _Web_, _Kindle_, or _SMS_) | Unique users in the segment who also meet that channel's reachability rules. For more information, see [Reachable users by channel](#reachable-users-by-channel). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="What Total and channel reachable user counts measure" }

![A table displaying total reachable users broken down by users reachable by email, iOS push, Android push, web push, and Kindle push.](https://www.braze.com/docs/assets/img_archive/segmenter_reachable_users.png?184fabdc62b12f0daf6347872f60cb66)

### Why Total differs from channel counts

_Total_ can be higher than any channel row for any of these reasons:

- **Channel eligibility:** Each channel row only includes users who meet that channel's reachability rules. For email, that means **Email Available** is true—so users who are unsubscribed, hard-bounced, marked as spam, or missing an email address can still be in _Total_ without counting toward _Email_. For more information, see [Email Available](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters#email-available) and [Reachable users by channel](#reachable-users-by-channel).
- **Reachable on a different channel:** A user can match the segment and qualify for one channel without qualifying for another. They're included in _Total_ and only in the channel rows they meet.
- **Channels missing from the breakdown:** Content Cards, webhooks, WhatsApp, and some other channels aren't listed in the **Reachable users** table. Users who are only contactable on those channels still count toward _Total_.
- **Users aren't unique across channel rows:** The same person can appear in more than one channel row (for example, email and Android push). _Total_ still counts them once. Because of that overlap, summing the channel rows is not a reliable way to reconstruct _Total_.

To limit a segment to users who can receive a specific channel, add filters such as **Email Available** is true or **Foreground Push Enabled** is true, or an SMS **Subscription Group** filter.

### Profiles without email or phone

Segment membership doesn't require an email address or phone number. A profile with no email, no phone, or neither can still appear in _Total_ when it matches your filters—for example, a user identified only by an `external_id` or push token.

Those profiles:

- Aren't counted in the _Email_ row (no email, or not email-available)
- Aren't counted in the _SMS_ row when they have no valid phone number or aren't in an SMS subscription group
- Can still appear in push or other channel rows when they meet that channel's rules
- Can still receive in-app messages, Content Cards, or webhooks when your campaign or Canvas uses those channels and the profile is otherwise eligible

If you expect every segment member to be emailable or SMS-reachable, add the matching channel filters when you build the segment, then use [Calculate exact statistics](#calculating-exact-statistics) to confirm the count.

## Statistics for segment size

Estimated statistics are approximated by sampling only a portion of your segment, so you should expect to see estimated sizes that are larger or smaller than the actual value, with larger workspaces seeing potentially larger margins of error. To get an accurate count of users in your segment, select **Calculate Exact Statistics**. The exact segment membership is always calculated before a segment is affected by a message sent in a campaign or Canvas. 

Send counts for a campaign or Canvas can be lower than the segment estimate when:

- Segment membership changes after you preview the audience
- Users fail channel reachability checks at send time
- Audience filters change after launch

If send counts are still lower than expected, see [Why are sends lower than the estimated audience size?](https://www.braze.com/docs/user_guide/messaging/campaigns/faq/#why-are-sends-lower-than-the-estimated-audience-size) for additional causes before contacting Braze Support.

Braze provides the following statistics on segment size. 

### Filter statistics

For each filter group, you can view estimated reachable users. Select **Expand extra funnel statistics** to see a breakdown across channels.

![A filter group with a filter for users who had exactly one session count.](https://www.braze.com/docs/assets/img_archive/segment_filter_stats.png?d555902c6771d1947ebd6903b370002f)

## Reachable users estimate

You can view an entire segment's estimated reachable users, including estimated user counts for each channel, in the **Reachable users** side panel. This estimation shows you an approximate range for your segment size, and an estimate of what percentage of your overall user base falls into this segment. Note that estimated statistics are cached for 15 minutes unless you make edits to your segment, in which case estimated statistics will automatically update. You can also view an exact count of reachable users (for both the segment overall and per channel) by selecting **Calculate exact statistics**. 

**Note:**


Workspaces with more than 50,000 users show **Estimated users**; smaller workspaces show **Exact users**.



![The "Reachable users" panel stating there are 2.3M—2.4M estimated users.](https://www.braze.com/docs/assets/img_archive/reachable_users_side_panel.png?6f7ee99d4bc1f5d2c459f08b642151ac)

### Considerations for estimate counts

Braze measures the number of estimated users by querying a subset of your users, and then extrapolates those results to your entire audience. Because the subset of users that Braze queries may differ each time we calculate this estimate, the estimate may also change in cases where your audience membership technically should have stayed the same. For example, if you re-order your filters or re-check the same segment at a different time, it’s possible that the estimated count changes (even though **Calculate exact stats** would reveal the same results if your segment didn't change).

If you have a large user population in your workspace, you may see more variation between your estimated counts compared to your exact calculation counts, especially in cases where your segment is a very small percentage of your overall workspace population. This is because Braze measures the estimate by querying a subset of your users and extrapolating the results to your entire user base. For larger user bases, larger differences between estimated and exact counts are to be expected.

Very small segments will have an estimated range that includes 0, meaning the percentage of total users may round to 0. In these cases, **Calculate exact stats** will help you see an accurate count of your segment size, which may not actually be 0.

![The "Reachable users" side panel showing an exact user count of "31".](https://www.braze.com/docs/assets/img_archive/reachable_users_panel.png?b935f952c313c0c48c7bdca1824379fb)

### Reachable users by channel

To view the number of users that are reachable for each message channel, select **Show breakdown** in the **Reachable users** panel. This displays some of the most frequently used messaging channels and the number of reachable users for those channels.

_Total_ counts unique segment members. A user with both Android push and iOS push is counted in both channel rows, but only once in _Total_. For why _Total_ can differ from the channel rows, see [Why Total differs from channel counts](#why-total-differs-from-channel-counts).

#### Applied filters for channel-specific reachable users

Braze applies the following filters when counting reachable users for each displayed channel.

| Channel | Filters used for the channel count |
| --- | --- |
| Email | **Email Available** is true. That requires a valid email address and that the user isn't unsubscribed, hard-bounced, or marked as spam. For more information, see [Email Available](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters#email-available). |
| Push | **Foreground Push Enabled** is true for that push platform. |
| SMS | The user is in an SMS **Subscription Group**, and **Invalid Phone Number** is false. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Applied filters for channel-specific reachable users" }

These channel counts are about segment membership and reachability in the segmenter. Campaign and Canvas target population counts can differ when Global Control Groups, send-time subscription settings, or channel-specific exclusions apply. For more information, see [Why the target audience count could differ from the reachable users count](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/target_users#why-the-target-audience-count-could-differ-from-the-reachable-users-count).

## Calculating exact statistics 

To view an accurate count of the number of users in your segment, select **Calculate exact stats** in the **Reachable users** pane.

To update the stats for a calculation you've previously run, select **Refresh exact statistics**. The date this calculation was last ran will automatically be updated.

Note that a calculation's accuracy is only 99.999% or greater. So for large segments, you may notice slight variations&#8212;even when calculating exact statistics&#8212;which is normal behavior. In addition, exact statistics results are cached for 24 hours unless you make edits to your segment, in which case you can re-calculate the exact statistics.

**Note:**


Segments divided evenly by [random bucket numbers](https://www.braze.com/docs/user_guide/messaging/ab_testing/concepts/random_bucket_numbers) won't be the same size. For example, if you create one segment with the filter **Random Bucket # less than 5000** and one segment with the filter **Random Bucket # at least 5000**, it is possible and expected for the segment sizes to vary by up to a few percentage points. This is because of situations such as inactive users getting deleted and users being unreachable.



![Screenshot of the Reachable users panel showing exact statistics and an expanded breakdown menu.](https://www.braze.com/docs/assets/img_archive/reachable_users_breakdown.png?9d4642d76797e0e8ce2af6793cc3d25d)

The statistics on a per-filter level will always be estimated, even if you calculate exact stats. **Calculate exact stats** only calculates the exact statistics at the segment level, not at the filter or filter group level. This calculation may take a few minutes to run. Larger workspaces in particular may require longer periods to complete calculations. You can track your progress on the progress bar in the **Reachable users** panel. When a calculation is expected to run more than five minutes, Braze will email you the results. 

Braze prioritizes one calculation at a time per workspace, so running multiple calculations at once will cause delays. You can select **View calculation queue** to see what segments are ahead of yours, their progress, and their initiator, and get an idea of when your calculation may be prioritized.

![A calculation queue with one calculation.](https://www.braze.com/docs/assets/img_archive/calculation_queue.png?1a4a3425ea695bdb625431076753e7fe)

You can cancel an exact statistics calculation by selecting **Cancel**. This can be beneficial if there are multiple calculations in the queue and you want to prioritize another calculation first.


## Viewing historical segment membership size

For all segments, you can view a historical membership chart that shows the estimated segment membership for each day. This chart shows how the size of your segment changed over time. Use the dropdown to filter segment membership by date range.

![Use the Historical Membership dropdown to filter segment membership by date range.](https://www.braze.com/docs/assets/img_archive/historical_membership2.png?d5ed09fde58aca38cbf6fa3cf960c9b0)

Because the goal of this chart is to give you a sense of overall segment membership trends, the daily count is an estimate, similar to how the segment size is an estimate before you select **Calculate Exact Statistics**. And because this graph shows estimates, it's possible that your segment’s size appears as "0" in this chart, even though its actual size (which can be determined after selecting **Calculate Exact Stats**) is not "0". It is especially likely for the chart to show an estimate of "0" if your segment is very small relative to the size of your workspace population.

For example, let's say your workspace contains 100 million users and your segment has about 700 users. It's possible that on some days, no users are in the segment, and no users land in the random bucket range used for the historical membership estimate, resulting in a one-day membership count of 0.

Braze estimates the segment membership count by querying a subset of your users, and then extrapolating those results to your entire audience. This means that the chart's results provide only an estimate of what segment membership might be on that day, and is expected to also fluctuate from day-to-day because a different sample of users may get queried for this estimate each day.

**Note:**


All estimates may be higher or lower than the shown value by approximately 1% of your workspace’s entire population size. Larger workspaces with more users are more likely to have estimates that may differ from exact calculations by a higher numerical amount, even if the difference is still 1% of the workspace’s user population. This means that bigger differences between estimates and exact counts among large workspaces are to be expected.



### Chart styling

| Style | Meaning |
| --- | --- |
| Solid line and markers | Braze recorded a membership estimate for that day. |
| Dotted line and orange markers | Braze has no data for that day. A dotted segment connects neighboring points around days without recorded membership. |
| Vertical error bars | The chart's **Margin of Error** for the estimated membership on that day. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Historical Membership chart styling" }

A day with no data means Braze didn't record a historical membership value for that date, not that membership is `0`. An estimate of `0` means Braze recorded a membership estimate and that estimate was zero.

A day can have no data for reasons such as:

- The estimate hasn't been calculated for today yet
- The segment was created on that day
- The segment was archived on that day
- The membership estimation job failed
- A delay pushed the calculation across midnight
- Your local timezone differs from the company timezone, so the day boundaries don't match the recorded estimates

### Reasons for significant changes

The membership count may significantly change for a number of reasons, such as those in this table.

| Reason | Example |
| --- | --- |
| Normal user behavior | Users subscribe after a particularly successful campaign. |
| Users are imported by CSV | A CSV file of users was imported that significantly increased segment membership. |
| Segment audience criteria is modified | An existing segment's audience rules (such as filters) were changed, causing significant changes in the segment membership. |
| Users are deleted | A significant number of users were deleted. |
| A partner integration synced with Braze | A third party sent data to Braze that significantly influenced segment membership. |
| Dormant users are archived | A significant number of inactive profiles were archived. For example, a large number of CSV-imported users never log activity and get archived at the same time. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Reasons for significant changes" }
