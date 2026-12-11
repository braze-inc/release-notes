# Multivariate and A/B test FAQ

> This article covers frequently asked questions for multivariate and A/B tests with Braze.

## Testing basics

### What is the difference between A/B testing and multivariate testing?

#### A/B testing

In A/B testing, the marketer is experimenting with a single variable within the campaign (such as email subject lines or message send time). This involves randomly dividing a subset of the audience into two or more groups, presenting each group with a different variation, and observing which variation exhibits the highest conversion rate. Typically, the best-performing variation is subsequently sent to the remainder of the audience.

#### Multivariate testing 

Multivariate testing is an extension of A/B testing, which allows the marketer to test multiple variables at once to determine the most effective combination. For example, you could test the subject line of your email message, the image that accompanies your text, and the color of the CTA button. This type of testing allows you to explore more variables and variation combinations within a single experiment, and obtain insights faster and more comprehensively than A/B testing. However, testing more variables and combinations within a single experiment requires a larger audience to yield statistical significance.

### How are A/B test results calculated?

Braze compares the best-performing variant against each of the other variants with pairwise chi-squared tests, adjusted for the number of variants being compared, to check whether it statistically outperforms every other variant at an overall significance level of p < 0.05, or what is referred to as 95% significance. If it does, Braze marks that variant as the "winner". If no variant passes and you chose to send the best-performing variant anyway, Braze still sends it and labels it the "winner". For more details, see [How the winning variant is selected](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics#how-the-winning-variant-is-selected).

This is a separate test from the confidence score, which only describes the performance of a variant compared to the control with a numeric value between 0 and 100%. Specifically, a high confidence score means that an observed difference in conversion rate between the variant and control would be unlikely if there were no true difference between them at the population level. For more details, see [Understanding confidence](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics#understanding-confidence).

### Why isn't the variant distribution even?

Variant assignment is randomized on each send, so the actual split may not match your configured percentages exactly, especially with smaller sample sizes. For more information, see [Variant distribution](https://www.braze.com/docs/user_guide/messaging/ab_testing/concepts/variant_distribution).

### Is a conversion event required for a multivariate campaign?

Not always. You must add at least one conversion event when the campaign includes a control group with a positive audience percentage. Without a control group, or with a 0% control group, a conversion event is optional for launch.

For multi-send campaigns that use **Optimize with BrazeAI™**, you must define at least one conversion event. For setup details, see [Create tests](https://www.braze.com/docs/user_guide/messaging/ab_testing/create_tests#step-5-designate-a-conversion-event) and [Optimize A/B tests with BrazeAI](https://www.braze.com/docs/user_guide/brazeai/intelligence_suite/variant_selection).

## Running and concluding tests

### When is the initial test over?

For a single-send campaign using **Optimize with BrazeAI™**, the initial test ends after the configured experiment duration. BrazeAI™ then sends the best-performing variant to the remaining audience.

For recurring, action-based, and API-triggered campaigns that send multiple times, **Optimize with BrazeAI™** continuously tracks variant performance and shifts campaign traffic toward better-performing variants.

### How does Braze handle users who received a message variant in a recurring campaign or Canvas entry step? 

Users are randomly assigned to a particular variant before receiving the campaign for the first time. Each successive time the campaign is received (or the user re-enters a Canvas variant), they receive the same variant unless the variant percentages are modified. If the variant percentages change, users may be redistributed to other variants. Users stay in these variants until percentages are modified again. Users are redistributed only for the variants that were edited.

For example, let’s say we have a campaign or Canvas with three variants. If only Variant A and Variant B are changed or updated, then users in Variant C won’t be redistributed because Variant C's variant percentage wasn't changed. Control groups remain consistent if the variant percentage is unchanged. Users who previously received messages can’t enter the control group on a later send, nor can any user in the control group ever receive a message. 

**Note:**


A user can be marked as having "received" a message if they share a channel identifier (such as an email or phone number) with someone who received, opened, or clicked the message.



#### What about Experiment Paths?

The same applies because the Canvas paths following an experiment are also variants.

#### Can I take actions to redistribute users in campaigns and Canvases?

The only way to redistribute users in Canvases is to use [Randomized Paths in Experiment Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/experiment_step#step-1-choose-the-number-of-paths-and-audience-distribution), which always randomizes path assignments when users re-enter the Canvas. However, this isn’t a standard experiment and could invalidate any experiment results because the control group can become contaminated with treatment users.

## Confidence and bias

### Does confidence increase over time?

Not necessarily. Confidence depends on two things: the size of the difference between a variant and the control (the effect size) and the sample size. Sending more messages increases the statistical power of the test, which is the probability of detecting a true effect, if a true effect exists in the population. With enough data, even a very small difference can reach 95% confidence.

This is why confidence alone doesn't tell you whether a result matters. Two variants rarely perform exactly the same, so a large enough test will often find a statistically significant difference, even when that difference is too small to matter for your campaign. Look at the effect size, meaning the actual difference between conversion rates, alongside confidence.

Confidence also doesn't climb steadily as data arrives. It can rise and fall from send to send, and it can cross 95% by chance early in a test. It can also shift when other marketing factors influence variants during the test, such as Variant A talking about a 25% off sale that ends midway through the test. And if conversion rates across variants and the control converge (get closer together) as more messages are sent, confidence can decrease, because the measured gap you care about is shrinking, which can outweigh the benefit of a larger sample size.

**Important:**


Before you act on an early result, avoid stopping a test the moment confidence first reaches 95%. Because confidence can rise and fall, checking results repeatedly and stopping as soon as they cross the threshold increases the chance of picking a variant that isn't truly better. When you can, decide your audience size and test duration before you launch, and evaluate the results when the test reaches that point. If you need to act on an early result, treat it as directional and consider confirming it with a [follow-up test](https://www.braze.com/docs/user_guide/messaging/ab_testing/analytics#recommended-follow-ups).



### Can control and test group assignments introduce bias to testing?

There is no practical way that a user’s attributes or behaviors before the creation of a particular campaign or Canvas could vary systematically between variants and control. 

To assign users to message variants, Canvas variants, or their respective control groups, we start by linking their randomly generated user ID with the randomly generated campaign or Canvas ID. Next, we apply a sha256 hashing algorithm and divide that result by 100, and keep the remainder (also known as a modulus with 100). Finally, we order users into slices that correspond to the percentage assignments for variants (and optional control) chosen in the dashboard.

### Why can't I use rate limiting with a control group?

Braze currently doesn’t support rate limiting with A/B testing that has a control group. Rate limiting doesn’t apply to the control group in the same way as the variants, which introduces bias. Instead, consider using [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/brazeai/intelligence_suite/variant_selection), which automatically adjusts the percentage of users that receive each variant based on campaign performance.
