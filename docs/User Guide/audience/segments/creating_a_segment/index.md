# [![Braze Learning course](https://www.braze.com/docs/assets/img/bl_icon3.png?5f6465f63e399dec15d7020b6f4d2452)](https://learning.braze.com/segmentation-course){: style="float:right;width:120px;border:0;" class="noimgborder"}Create a segment

> Segmentation allows you to target users based upon their demographic, behavioral, or technical characteristics and actions. Creative and intelligent use of segmentation and messaging automation enables you to seamlessly move your users from first touch to long-term customer. Segments update in real-time as data changes, and you can create as many segments as needed for your targeting and messaging purposes.

## Step 1: Navigate to the segments section

Go to **Audience** > **Segments**.

## Step 2: Name your segment

Select **Create Segment** to begin building your segment. Name your segment (up to 150 characters) by describing the type of user you intend to filter for. This helps you identify the segment when you want to target it for your campaigns or Canvases. Vague segment titles can be confusing.

You can also ask Operator to help build your segment's filter logic from a description of your target audience. For details, see [What you can do with Operator](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities#campaigns-and-audiences).

Optionally, you can do the following:
- Add a description to the segment to provide more details about the intention of this audience and leave notes for other team members to refer back to.
- Add a [team](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) to your segment.
- Add [tags](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/tags) to your segment for further organization.

Segments are saved as soon as you select **Create Segment**. You don't need to select **Save** on the segment editor first.

**Note:**


If you have the team-level "Edit Segments" permission only (not workspace-level), Braze assigns a team when the segment is created:

- **One eligible team:** That team is assigned automatically.
- **Multiple eligible teams:** Braze assigns the first team in your list of eligible teams. You can change the team on the segment editor before sharing or using the segment.



## Step 3: Choose your app or platform

Choose which apps or platforms you'd like to target by selecting **Users from all apps** (default), or **Users from specific apps**. **Users from specific apps** targets users with at least one session in the specified apps.

For example, if you'd like to send an in-app message to only iOS devices, select your iOS app. This ensures that users who use both an iOS and an Android device only receive the message on their iOS device. In the list of specific apps, the option **Users from no apps** allows you to include users with no sessions and no app data (typically created through user import or REST API).

![Segment Details panel with the "Users from all apps" option selected in the Apps Used section.](https://www.braze.com/docs/assets/img_archive/Segment2.png?5c460b526edc194f290744aed93bbe92){: style="max-width:80%;"}

**Note:**


When using this segment in a campaign or Canvas to deliver an in-app message to specific apps, directly reference the segment in the **Target Users By Segment** section. Adding the segment through the `Segment Membership` filter in the **Additional Filters** section doesn't limit delivery to only those apps.



## Step 4: Add filters to your segment

Add at least one filter to your segment. You can combine as many filters as you want to make your segmentation more specific. 



















### Filter groups

Filters are organized into filter groups. Every filter must be part of a filter group that has a minimum of one filter. A segment can have multiple filter groups. To add one, select **Add filter group**. Edit the filter group name by selecting the icon that appears when you hover next to it.

![Filter group with an editing icon next to its name.](https://www.braze.com/docs/assets/img_archive/edit_filter_group_name.png?4b2c6bb5f4f67b2a5eebd7b1617b36e8)

Select the icons next to each filter to collapse the filter editor or duplicate individual filters. After duplicating a filter, you can adjust its values within each dropdown.

### Segmentation logic using AND and OR

Within a filter group, filters can be joined by either `AND` or `OR`. All filters in a group share the same operator. Between filter groups, groups can be joined by either `AND` or `OR`—every group uses the same between-group operator, but each group can use a different operator internally.

When using filter groups, you can create segmentation logic such as:

- (A AND B AND C) OR (D AND E AND F)
- (A AND B AND C) OR (D OR E OR F)
- (A OR B OR C) AND (D OR E OR F)
- (A OR B) AND (C AND D AND E)

Selecting `OR` means that your segment contains users satisfying any combination of one, some, or all of those filters. Selecting `AND` means that users who don't pass that filter aren't included in your segment.

The same filter group logic applies under **Additional Filters** when you set a campaign or Canvas [target audience](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/target_users/#how-and-and-or-combine). Multiple segments selected under **Target Users by Segment** are always combined with `AND`, and additional filters are combined with those segments using `AND`.

**Tip:**


When selecting `OR` for filters that include a negative filter (such as `is not` in a subscription group), remember that users only need to fulfill one of the `OR` filters to be included in the segment. To apply the negative filter regardless of the other filters, use an [exclusion group](#exclusion).



**When to avoid the OR operator**



There can be user targeting situations where using the `OR` operator should be avoided. The `OR` operator creates a statement that evaluates to true if a user meets the criteria for one or more of the filters in a statement. For example, if you want to create a segment of users who belong to "Foodies" but don't belong to either "Non-foodies" or "Candy-lovers", then using the `OR` operator would work here.

![Filter group for users in segment "foodies" and not in segments "non-foodies" or "candy-lovers".](https://www.braze.com/docs/assets/img_archive/or_operator_segment.png?d6bff360c3bbf4c39df24cbb9af78770)

However, if your goal is to segment users who belong to the "Foodies" segment and aren't in either of the "Non-foodies" and "Candy-lovers" segments, then use the `AND` operator. This way, users who receive the campaign or Canvas are in the intended segment ("foodies") and not in the other segments ("Non-foodies" and "Candy-lovers") at the same time. 

The following negative targeting criteria should not be used with the `OR` operator when two or more filters are referencing the same attribute:

- `not included`
- `is not`
- `does not equal`
- `does not match regex`

If `not included`, `is not`, `does not equal`, or `does not match regex` are used with the `OR` operator two or more times in a statement, users with all values for the relevant attribute will be targeted.




### Filter operators

Depending on the specific filter you select, different operators are available for identifying filter values. For the operators available for each custom attribute data type, see [Custom attribute data types](https://www.braze.com/docs/user_guide/data/activation/custom_data/data_types#strings). When using multi-value operators such as `is any of`, you can include up to 256 values. For examples, case sensitivity, and regex limits, see [String filter operators](https://www.braze.com/docs/user_guide/audience/segments/regex#string-filter-operators).

**Note:**


Braze doesn't generate profiles for users until they've used the app for the first time, so you can't target users who haven't opened your app yet.



![Segmenter filter groups with the AND operator.](https://www.braze.com/docs/assets/img_archive/segmenter_filter_groups.png?ba850355b8967497aaab8f2748046d98)

#### Date and recency filter display

When you set a relative time filter using days (such as an event performed more than 84&nbsp;days and less than 91&nbsp;days ago), Braze converts the value to weeks after you save if the day count divides evenly by seven. For example, 91&nbsp;days displays as 13&nbsp;weeks, but 121&nbsp;days stays in days because it doesn't divide evenly. This is a display change only—the values are still stored and processed as days.

**Important:**


Segments already using the `Segment Membership` filter cannot be further included or nested into other segments. This prevents a cycle where Segment A includes Segment B, which then tries to include Segment A again. If this occurs, the segment keeps referencing itself, making it impossible to calculate who belongs in it.

Also, nesting segments like this adds complexity and can slow things down. Instead, recreate the segment you're trying to include using the same filters.



### Time-based filter lookback windows

Standard segments don't use one shared maximum for every time-based filter. How far you can look back depends on the filter type:

| Filter type | Where you use it | Maximum lookback | Examples |
| --- | --- | --- | --- |
| Relative date filters ("X days/weeks/hours ago") | Standard segments | Up to 100 years (for example, 36,500 days) | Last Used App, First Custom Event, Last Received Email, date custom attributes |
| Absolute date filters (on or after / before a calendar date) | Standard segments | Calendar dates you select in the filter | Same filters as relative date filters, when you choose a fixed date instead of a relative period |
| [X-in-Y filters](https://www.braze.com/docs/x-in-y-behavior) ("X times in the last Y days") | Standard segments | 1–30 calendar days for Y | X Custom Event In Y Days, X Custom Event Property In Y Days, X Purchases in Last Y Days, Soft Bounced |
| Event property filters on purchase or custom events | Standard segments | Up to 30 days | Filtering a default segment by an event property without a Segment Extension |
| [Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension) and [calculated filters](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) | Extensions or calculated filters, then referenced from a segment | Up to 730 days (2 years) for relative ranges | Users who purchased a product 16 months ago, or who completed an event with a property in the past year |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 role="presentation" }

<ul class="guide_tiles"><li><a href="/docs/user_guide/audience/segments/segmentation_filters"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Segmentation filters</span><span class="guide_tile_description">Individual filter descriptions and lookback notes.</span></span></div></a></li><li><a href="/docs/user_guide/audience/segments/segmentation_filter_semantics"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Segmentation filter semantics</span><span class="guide_tile_description">How relative date operators, blank values, and Canvas retargeting filters evaluate.</span></span></div></a></li><li><a href="/docs/segment_extensions_fixed_date_range"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Two-year lookback enforcement</span><span class="guide_tile_description">Fixed date ranges for Segment Extensions.</span></span></div></a></li></ul>

### Exclusion groups (optional) {#exclusion}

When building a segment, you can apply one or multiple exclusion groups. Exclusion groups contain criteria that identify users to exclude from your segment, and will always be connected to your filter groups with an `AND NOT` operator.

Exclusion groups override segment criteria. If a user falls into your exclusion group criteria, they will not be part of your segment, even if they meet the criteria within your filter groups.

Create an exclusion group by adding filters like you would for filter groups. The _Estimated Reachable Users_ statistic in an exclusion group shows the estimated number of users remaining in your segment after the exclusion criteria is applied.

Excluded users are not counted as part of your segment's _Total reachable users_ statistic. The _Total_ row is segment membership; channel rows such as email count only users who also meet that channel's reachability rules. For more information, see [Understanding reachable users](https://www.braze.com/docs/user_guide/audience/segments/measuring_segment_size#understanding-reachable-users).

![An exclusion group with two filters.](https://www.braze.com/docs/assets/img_archive/segmenter_exclusion_groups.png?8702c905449c98e955c0f46fd387ff49)

#### Use Segment Membership filters in exclusion groups

Use the `Segment Membership` filter within an exclusion group to exclude all members of another segment. This is useful when you want to target a broad audience while excluding a specific subset.

For example, to target all active users except those who are already premium subscribers:

1. Add filters in your filter groups to define your target audience (such as `Last Used App` in the last 30 days).
2. Create an exclusion group.
3. Add the `Segment Membership` filter in the exclusion group, select `Included`, and then select the segment you want to exclude (such as "Premium Subscribers").

Users who are members of the excluded segment are not included in your target segment, even if they meet all other criteria.

### View funnel statistics {#viewing-funnel-statistics}

Select **View funnel statistics** to display the statistics for that filter group and see how each added filter impacts your segment statistics. You'll see an estimated count and percentage for users who are targeted by all filters up to that point. Once the statistics are displayed for a filter group, they will update automatically whenever you change the filters. These statistics are estimated and may take a moment to generate.

Keep in mind that if you use `AND` in between your filters, the funnel statistics will decrease; if you use `OR` in between your filters, the funnel statistics will increase.

![Two filters with segment funnel statistics.](https://www.braze.com/docs/assets/img_archive/segment_funnel_statistics.png?e1fc04089930c04a53f64a85f687a0fb)

By adding filters that document your user flow, you can see the points where users fall off. For example, if you're a social networking app and you want to see where you might be losing users during your onboarding process, you may want to add custom data filters for signing up, adding friends, and sending the first message. If you find that 85% of users are signing up and adding friends, but only 45% sent the first message, then you'll know to focus on encouraging more message sends during your onboarding and marketing campaigns.

### Test segments {#testing-segments}

After adding apps and filters to your segment, you can test if your segment is set up as expected by looking up a user to confirm if they match the segment criteria. To do so, search for a user’s `external_id` or `braze_id` in the **User Lookup** section. 

**Note:**


**User Lookup** accepts only `external_id` and `braze_id`. It does not accept email addresses, phone numbers, or other identifiers. To find a profile by email, phone, or other fields, use [**Search Users**](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles#access-profiles) instead.



![User Lookup section with a search field.](https://www.braze.com/docs/assets/img_archive/user_lookup.png?a23b1b90dd9a139a54218f61761a0040){: style="max-width:70%;"}

User lookup is available when:
- Creating a segment
- Setting up a campaign or Canvas audience
- Setting up an Audience Paths step

When a user matches the segment, filter, and app criteria, an alert will state so.

![A user lookup of "testuser" triggers an alert stating, "testuser matches all of the segments, filters, and apps.](https://www.braze.com/docs/assets/img_archive/user_lookup_match.png?b28fa566457c75a7bee6a38d72e927e6)

When a user doesn’t match part or all of the segment, filter, or app criteria, the missing criteria is listed for troubleshooting purposes.

![A user lookup with an alert stating, "test1 does not match the following targeting criteria:" and displays missing criteria.](https://www.braze.com/docs/assets/img_archive/user_lookup_nomatch.png?c3f9d41481597bc04170f5ebb58fab56)

### Single-user segments

You can create single user segments (or segments of a handful of users) using unique attributes that identify users, like a user name or a user ID.

However, the segmentation stats or preview may not show this individual user because segment stats are calculated based on a random sample with a 95% confidence interval that the result is within +/- 1%. The larger your user base is, the more likely it is that the size of your segment is a rough estimate. To make sure that your segment contains the single user you are targeting, select **Calculate exact statistics**. This will calculate the exact number of users in your segment with greater than 99.999% accuracy.

Braze has testing filters to target specific users by user ID or email address.

## Step 5: Save your segment

Select **Save**. Now you're ready to start sending messages to your users!

## Measuring segment size

To learn about monitoring your segment's membership and size, refer to [Measuring segment size](https://www.braze.com/docs/user_guide/audience/segments/measuring_segment_size).

## Archiving segments

If you no longer need or wish to retire a specific segment, you can archive it by going to the **Segments** page and selecting **Archive** from the menu in that segment's row.

**Warning:**


When you archive a segment, any campaigns or Canvases using it (even if the segment is only used in a single Canvas component) will also be archived. This also includes nested segments where both segments and any campaigns or Canvases using them will also be archived.

You will get a warning listing which campaigns and Canvases are about to be archived by archiving the associated segment.



You can unarchive the segment by navigating to it within the **Segments** page, then selecting **Unarchive**.

## Targeting behavior when users have multiple devices

Users have more than one device if they log into the same account on multiple devices. You can check for multiple devices in the **Recent Devices** section of a [user profile](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles).

When segmenting with device-dependent filters (device model, device OS, and app version), your segment will contain all users that match your filter criteria. These users will be sent a message on all their devices, including ones that may not meet your filter criteria. For example, let's say User A has two devices: Device 1 is OS 13.0, and Device 2 is OS 10.0. If a segment targets users with OS 10.0, this user will be part of that segment and receive messages on both of their devices.

### Push notifications

You can specify that only one push notification is sent to each user. When [composing your message](https://www.braze.com/docs/user_guide/channels/push/create_a_push_message#step-4-compose-your-push-message), select **Only send to the user’s last used device** under **Additional Settings**.

!["Additional settings" with a checkbox for only sending to the user's last used device.](https://www.braze.com/docs/assets/img_archive/send_to_last_device.png?d6e74efc2f8219e0047fb8ff2eda04e8){: style="max-width:60%;"}

### Considerations

- **Messages sent can exceed audience size.** When some users have more than one device, each device can receive a message. This causes a higher number of message sends than users in your segment.
- **A user's segment membership might not look how you'd expect.**
    - A user may be targeted on their current device based on attributes associated with a different device. If you didn't expect a user to receive a message, check their user profile for multiple devices.
    - A user may have been in your target segment at send time, but due to behaviors associated with any of their devices, may not be part of that segment afterward. This may result in a user receiving a campaign or Canvas even though they currently don’t match the filter criteria. <br><br>For example, a user could receive a message targeting users with a most recent app version of OS 10.0 even though they currently have OS 13.0. In this case, the user had OS 10.0 when the message was sent and then upgraded to OS 13.0 afterward.<br><br> Similarly, if a user later uses a device with a different app version, their user profile will update with a new most recent app version. This might make it seem that the user shouldn't have qualified for the message, even though they qualified when it was sent.


