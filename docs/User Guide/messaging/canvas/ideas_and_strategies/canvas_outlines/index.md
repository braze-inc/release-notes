# Canvas outlines

> This article highlights several examples that demonstrate how you can use Canvas to accomplish targeted, personalized messaging using a combination of [Delay](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/delay_step) and [Message](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step) steps.

[![Braze Learning course](https://www.braze.com/docs/assets/img/bl_icon3.png?5f6465f63e399dec15d7020b6f4d2452)](https://learning.braze.com/page/courses){: style="float:right;width:120px;border:0;" class="noimgborder"}

Braze Learning also offers several dedicated Canvas courses that go over common Canvas outlines. Check them out for valuable insights into technical terms and concepts explained through a mix of videos, lessons, and interactive exercises.

- [Create Customer Journeys with Canvas Flow](https://learning.braze.com/create-customer-journeys-with-canvas-flow)
- [New Loyalty Member Onboarding](https://learning.braze.com/new-loyalty-member-onboarding)
- [Lapsed Users](https://learning.braze.com/lapsing-users)
- [Build an Abandoned Cart User Journey](https://learning.braze.com/build-an-abandoned-cart-user-journey)

## Onboarding

Let's say your restaurant wants to help onboard users to make their first reservation. Since this Canvas is just for onboarding, an ideal time for the Canvas to launch would be at session start for all new customers. For a quick and effective way of reaching your dining audience, you can use the SMS messaging channel.

### Upsell

Upselling your subscriptions can also be encouraged through building and sending effective Canvases. For example, if you want to upgrade active users who are on a free version of your app, you can create an action-based Canvas to trigger when a customer has reached the custom event "3 hours streamed". Using a Message step, you can prompt these customers to sign up for your premium subscriptions.

### Abandoned carts

Retail businesses may often find themselves needing to remind customers of incomplete purchases. With an action-based Canvas, you can send a reminder to all registered customers to purchase the items in their abandoned carts. You can also test how receptive your customers will be to your messaging with different delay times.

### Customer resources

You can use Canvases to educate customers on resources. For example, for airline businesses, you can create a Canvas that primes customers who have booked for travel in three days by scheduling a weekly email with their flight information and related airport FAQ.

## Anniversary and date-based recurring campaigns

You can send annual messages on a user's birthday, subscription anniversary, or any other date stored as a custom attribute. The core pattern combines a daily scheduled Canvas with a date-based entry audience filter that matches only users whose event date falls on today.

### Birthday campaigns

To send an annual birthday message using the standard `dob` field:

1. Set the entry schedule to **Scheduled Delivery** with a **Daily** recurring schedule.
2. In the entry audience, add the **Birthday** filter and set the comparison to `is today`.
3. Under **Entry Controls**, select **Allow users to re-enter Canvas** so users can receive the Canvas annually.
4. Keep the Canvas maximum duration short—a few hours or days—so users exit before the next scheduled run.

Because the Birthday filter evaluates only the month and day of a user's birth date (not the year), each user enters once per year on their birthday. Users with a February 29 birthday are included in March 1 segments in non-leap years.

For more information on how the Birthday filter evaluates, see [Birthday](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters#birthday) in Segmentation filters.

### Custom date anniversary campaigns

For a date stored in a Time custom attribute—such as a subscription start date or first purchase date—use the **Day of Recurring Event** filter:

1. Set the entry schedule to **Scheduled Delivery** with a **Daily** recurring schedule.
2. In the entry audience, add the **Day of Recurring Event** filter, select your Time custom attribute, and set the comparison to `is today`.
3. Under **Entry Controls**, select **Allow users to re-enter Canvas** so users can receive the Canvas annually.
4. Keep the Canvas maximum duration short so users exit before the next scheduled run.

The Day of Recurring Event filter uses the month and day derived from the stored timestamp, ignoring the year. By default, it uses your company time zone to evaluate "today." When you enable local time zone delivery on the Canvas, it uses each user's local time zone instead, so users enter at the equivalent local time on their anniversary date.

For more information, see [Day of Recurring Event](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters#day-of-recurring-event) and [Segmentation filter semantics](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filter_semantics).
