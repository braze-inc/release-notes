# Optimize A/B tests with BrazeAI

> Turn on **Optimize with BrazeAI™** to automatically optimize a campaign with multiple variants. Optimize with BrazeAI finds one winner for your campaign audience. For single-send campaigns, this method is called Winning Variant. For multi-send campaigns, it was formerly known as Intelligent Selection.

For Canvas path tests, see [Winning Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/experiment_step/winning_path). To generate and mix content variants for the audience, see [Content Optimizer](https://www.braze.com/docs/user_guide/brazeai/content_optimizer). For per-recipient personalization, see [Decisioning Studio Go](https://www.braze.com/docs/user_guide/brazeai/decisioning_studio_go). For a full comparison of BrazeAI features, see [BrazeAI](https://www.braze.com/docs/user_guide/brazeai).

## Prerequisites

To use **Optimize with BrazeAI™**, your campaign must include at least two message variants.

For a multi-send campaign, you must also:

- Define at least one conversion event.
- Set the re-eligibility window to 24 hours or longer.

## Turn on optimization

In the **Target Audiences** step, go to **A/B Testing**, then turn on **Optimize with BrazeAI™**.

## Single-send campaigns

For a single-send campaign, Braze sends an initial portion of the audience to each variant. After the experiment duration ends, BrazeAI™ selects the best-performing variant and sends it to the remaining audience (called the holdout group).

This method is called **Winning Variant**. On the campaign analytics page, the **A/B Test Result** section shows the results under the **Initial Test** and **Winning Variant** tabs. For how the winning variant is selected, see [A/B testing analytics](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics#single-send-optimization).

To learn how a holdout group differs from a control group, see [Holdout group versus control group](https://www.braze.com/docs/user_guide/messaging/ab_testing/create_tests#holdout-group-versus-control-group).

Braze applies recommended settings when you turn on optimization. To change these settings, open **Advanced controls**:

- **Optimization Event:** Select the metric that BrazeAI™ uses to compare variants. The available events depend on the channel.
- **Experiment duration:** Select 4 hours, 24 hours, 72 hours, or enter a custom duration.
- **Variant distribution:** Change the percentage assigned to each variant or control group.

The default experiment duration is 4 hours. If you optimize for a primary conversion event, the default is 24 hours.

### Optimization events by channel

| Channel | Default event | Available events |
|---|---|---|
| Push notifications | *Opens* | *Opens*<br>*Primary Conversion Event - A* |
| Email | *Unique Clicks* | *Unique Clicks*<br>*Unique Opens*<br>*Primary Conversion Event - A* |
| SMS, MMS, RCS, and WhatsApp | *Clicks* | *Clicks*<br>*Primary Conversion Event - A* |
| Other supported channels | *Primary Conversion Event - A* | *Primary Conversion Event - A* |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Optimization events by channel" }

## Multi-send campaigns

For recurring, action-based, and API-triggered campaigns that send multiple times, BrazeAI™ continuously optimizes the distribution of your audience. After the initial conversion deadline, Braze reviews performance every 12 hours and sends more users to better-performing variants.

This method is Optimize with BrazeAI, formerly known as Intelligent Selection.

The initial distribution may be even while BrazeAI™ gathers performance data. The distribution changes as the optimization identifies performance trends.

Open **Advanced controls** to add or remove a control group. A control group doesn't receive a message. Braze uses its conversion rate as the baseline for measuring lift. The control group stays at the percentage you set while optimization is on. BrazeAI only changes the split between your message variants.

Under **When to stop optimizing**, select one of the following. You can't change this after optimization starts.

- **Send the top variant once it reaches 95% confidence** (default): At least three days after the first send, Braze stops optimizing when it is at least 95% confident that one variant is best and further optimization is unlikely to improve results. Braze then sends that variant to all users outside the control group, and Optimize with BrazeAI™ turns off for that campaign. You can't turn it on again.
- **Keep optimizing**: Braze keeps adjusting the split between variants until you turn off optimization.

## Optimization versus A/B testing

A/B testing and multi-send optimization share the similarity that they both compare variants. However, they're built for different goals:

- The goal of A/B testing is statistical inference. Each variant keeps a fixed share of a randomly assigned audience, so the comparison between variants is unbiased. That lets you estimate how much better one variant performs and test whether the difference is statistically significant.
- The goal of multi-send optimization is maximization of a target metric, such as click rate. BrazeAI™ dynamically allocates sends: as results accumulate, it keeps shifting more users toward the variants that are performing better.

In a single-send campaign, the initial test sends each variant to the share of the audience you set, and those shares don't change until the experiment ends. You can read the initial test results the same way you'd read a standard A/B test. In a multi-send campaign, Braze keeps changing how many users receive each variant based on earlier results, so variant results from the optimized period can't be read the same way as results from a standard A/B test.

The 95% used to decide when to stop optimizing is also a different measure from the [confidence score](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics#understanding-confidence) reported for A/B tests with a control group: it's the estimated probability that the top variant is the best one, not a comparison against the control.

If your goal is to measure the difference between variants, run a standard A/B test with **Optimize with BrazeAI™** turned off. If your goal is to dynamically allocate more users to the best-performing variant, with the split updating continuously as data accumulates, use optimization.

## Reporting

After a single-send experiment completes, or after a multi-send campaign has collected enough data, the **Campaign Analytics** page shows the uplift produced by the optimization.

![Campaign analytics showing uplift from Optimize with BrazeAI™, including comparison metrics after the experiment window.](https://www.braze.com/docs/assets/img_archive/braze_ai_variant_selection_reporting.png?3ce2af3786c2dc645b555e6523c5155b)

For more information, see [A/B testing analytics](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics).

## Frequently asked questions

### Why can't I turn on Optimize with BrazeAI™?

Optimization isn't available when:

- The campaign has fewer than two active variants.
- A multi-send campaign has no conversion events.
- A multi-send campaign has a re-eligibility window shorter than 24 hours.

### Why do my variants have similar send counts at first?

BrazeAI™ begins with an initial distribution to gather performance data. It adjusts the distribution over time as it identifies performance trends.

### Can a multi-send campaign stop optimizing without selecting one variant?

No. Optimization stops only when **Send the top variant once it reaches 95% confidence** is selected and one variant reaches that confidence. With **Keep optimizing**, optimization continues until you turn it off.

Campaigns and Canvases that turned on Optimize with BrazeAI™ before this behavior was released keep the previous behavior, where the control group could change and optimization could stop without a winner. If optimization is still running, you can switch to the current behavior: turn Optimize with BrazeAI™ off, save, then turn it on again.
