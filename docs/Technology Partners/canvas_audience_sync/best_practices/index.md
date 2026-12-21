# Audience Sync best practices and Action Credit consumption

> Optimize Audience Sync Canvas configurations to minimize unnecessary Action Credit consumption, maintain accurate audience membership, and establish sustainable governance practices.

## Understanding Action Credit consumption

If you're on Action Credits, Audience Sync uses credits from your contract allotment. Syncing users who are already in an audience again and again can use a large share of your credits.

- Braze bills against the *Users Synced* metric for the Audience Sync step, which is how many users Braze successfully sends to the partner. That count doesn't depend on whether the partner matches the user. Users the partner rejects aren't billed; they appear as *Users Errored*.
- Every sync counts, even when the user is already in the audience. When a user passes through an Audience Sync step again, Braze sends them to the partner again.
- Usage counts separately for each audience and partner. For example, a user synced to three audiences counts as three syncs.
- Steps that remove users from an audience count the same as steps that add users. Moving a user from one audience to another is two syncs.
- After any included allowance in your contract, syncs use credits at your contracted credit ratio, which you can find on the **Credit Ratios** tab of the [Credits Usage dashboard](https://www.braze.com/docs/user_guide/administer/global/billing/credits_usage).

## Recommended Canvas optimization

- **Review entry and re-eligibility:** Turn off [re-eligibility](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility) when users don't need to sync again, or set a window that matches how often their membership actually changes.
- **Trigger syncs based on need:** Trigger syncs from a change in a user's status, behavior, or eligibility, instead of syncing a full audience on a schedule.
- **Sync only changes (deltas):** Only add or remove users when their audience eligibility changes. This is particularly important for suppression and dynamic audiences.
- **Consolidate overlapping audiences:** If several audiences share most of their members, consider combining them.
- **Retire unused audiences:** Regularly review Canvases with Audience Sync steps and stop any that sync audiences you no longer use for ads.

## Implementing change-based syncing in Braze

If you need a scheduled Canvas to keep an audience up to date, store each user's last synced state so that only users whose state changes reach an Audience Sync step.

1. Create a custom attribute that records the audience each user was last synced to, such as their lifetime value (LTV) tier.
2. Add an [Audience Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/audience_paths) step that compares each user's current eligibility to the stored value.
3. Send only users whose eligibility changed to your Audience Sync steps, to add them to the new audience and remove them from the previous one.
4. After the Audience Sync steps, add a [User Update](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/user_update) step that saves the new value to the custom attribute.
5. Let users whose eligibility didn't change exit the Canvas without reaching an Audience Sync step.

### Example: Daily LTV audience Canvas

| User's status | What the Canvas does |
| --- | --- |
| Newly qualifies for a tier | Adds the user to the tier's audience and saves the tier |
| Stays in the same tier | Exits without syncing |
| Moves to a different tier | Removes the user from the previous audience, adds them to the new one, and saves the new tier |
| No longer qualifies | Removes the user from the previous audience and clears the saved tier |
{: .reset-td-br-1 .reset-td-br-2 aria-label="How a change-based Canvas handles each LTV tier status" }

The custom attribute records the audience state your Canvas treats as last synced. It doesn't confirm that the partner received or matched the user. Users can reach the User Update step while a sync is still pending, missing identifiers, or later errored, so a failed sync can still be saved as synced and skipped on later runs. Build a process for failed syncs and audience reconciliation before you launch. Also test additions, removals, moves between tiers, and re-entry, and check that your re-eligibility settings still let users enter when their tier changes.

## Implementation and validation

- Prioritize the highest volume and highest consumption Canvases. The **Audience Sync** tab of the [Credits Usage dashboard](https://www.braze.com/docs/user_guide/administer/global/billing/credits_usage) shows syncs and credits by workspace and partner. It doesn't break usage down by Canvas. To find which Canvases sync the most users, compare the *Users Synced* metric in each Canvas's Audience Sync steps.
- Establish an initial baseline of existing audience membership.
- Test additions, removals, audience transitions, and re-entry before launch.
- Ensure users who no longer qualify are captured within the evaluation process.
- Ensure re-eligibility settings do not prevent genuine future audience changes.
- Establish a process for failed syncs and audience reconciliation.
- Monitor consumption before and after implementing changes.

## Governance and consumption monitoring

- **Access and permissions:** There's no permission limited to Audience Sync steps. Connecting a partner requires the "Edit Technology Partners" permission. Limit who has the "Launch Canvases" permission, and review Canvases with Audience Sync steps before launch. Check the expected audience size, how often users enter the step, and the estimated credit usage.
- **Launch governance:** Introduce a pre-launch review process, including estimated audience size, sync frequency, and expected credit consumption.
- **Contractual clarity:** Understand contracted credit ratios, included allowances, and applicable overage rates.
- **Consumption monitoring:** Regularly review the [Credits Usage dashboard](https://www.braze.com/docs/user_guide/administer/global/billing/credits_usage) to monitor pacing against contracted allowances. Use Canvas-level *Users Synced* metrics when you need to identify which Canvases drive consumption.
- **Usage alerts:** Users with the "View Billing Details" permission receive [usage alerts](https://www.braze.com/docs/user_guide/administer/global/billing/usage_alerts) when total Action Credit consumption crosses 50%, 75%, 90%, and 100% of your allotment. Give this permission to the people who manage your credit spend.
- **Ongoing optimization:** Regularly review audience performance, relevance, and credit efficiency.

## Pre-launch checklist

- Canvas entry and re-eligibility settings are intentional.
- Only necessary audience additions and removals are synced.
- Audience transitions and suppression logic have been validated.
- Unnecessary or overlapping audiences have been reviewed.
- Expected Action Credit consumption has been estimated, including remove steps and multi-audience moves.
- Canvas configuration has been reviewed and approved by someone with the "Launch Canvases" permission.
- People who manage credit spend have the "View Billing Details" permission so they receive usage alerts.

## Related resources

<ul class="guide_tiles"><li><a href="/docs/partners/canvas_audience_sync/overview"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">About Audience Sync</span></span></div></a></li><li><a href="/docs/user_guide/messaging/canvas/canvas_components/audience_paths"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Audience Paths</span></span></div></a></li><li><a href="/docs/user_guide/messaging/canvas/canvas_components/user_update"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">User Update</span></span></div></a></li><li><a href="/docs/user_guide/messaging/messaging_fundamentals/re_eligibility"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Re-eligibility</span></span></div></a></li><li><a href="/docs/user_guide/administer/global/billing/credits_usage"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Credits Usage dashboard</span></span></div></a></li><li><a href="/docs/user_guide/administer/global/billing/usage_alerts"><div class="guide_tile"><span class="guide_tile_text"><span class="guide_tile_title">Usage alerts</span></span></div></a></li></ul>

Your Braze account manager can help review existing Audience Sync configurations, identify optimization opportunities, and estimate expected credit consumption before launch.
