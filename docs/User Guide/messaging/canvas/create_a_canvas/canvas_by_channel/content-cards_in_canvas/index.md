# Content Cards in Canvas

> Content Cards can be sent to your customers as part of their Canvas journey. This article describes features and nuances specific to using Content Cards as a messaging channel within Canvas.

As with other Canvas messaging channels, Content Cards are sent to a user's device when they meet the audience and targeting criteria specified for its step. After the Content Card is sent, it is available in each eligible user's feed the next time their cards feed is refreshed.

![Content Cards selected as the messaging channel for a Message step.](https://www.braze.com/docs/assets/img_archive/content-cards-in-canvas.png?6af458860e9aecc6f62c44a9f381d2f7)

Two options that change how the Content Card step interacts with Canvas are its [expiration](#content-card-expiration) and [removal](#removal).

## Content Card expiration {#content-card-expiration}

When composing a new Content Card, you can choose when it should expire from the user's feed based on its send time. The countdown for a Content Card's expiration starts when the user reaches the Message step in the Canvas where the card is sent. The card is active in the user's feed from this point until it expires. A card can exist in a user's feed for up to 30 days.

![Expiration settings for a Content Card for a Message step that is removed after three hours in a user's feed.](https://www.braze.com/docs/assets/img_archive/content-cards-in-canvas-expiration.png?6f2235b7c5061a5e1d6fe6381fa2ed0d)

### Types of expiration

You have two ways to set when a card should disappear from a user's feed: a relative date or an absolute date.

#### Relative dates

When you choose a relative date, like "Remove sent cards after 5 days in a user's feed", you can set an expiration date of up to 30 days.

#### Absolute dates

When you choose an absolute date, like "Remove sent cards on December 1, 2023 at 4 pm", there's some nuance involved.

Although you can specify an expiration duration greater than 30 days, the Content Card exists in a user's feed for a maximum of 30 days. Specifying a duration greater than 30 days allows you to account for any delays before triggering the Message step, but it does not extend the card's maximum life in the user's feed.

Use caution when setting an expiration date further in advance than 30 days from launching the Canvas. If a user reaches the Message step more than 30 days before the specified expiration date, the card isn't sent.

#### Personalized expiry with Liquid

When you use Liquid personalization to set the expiration duration (for example, using custom attributes or Canvas entry properties), the behavior differs from absolute or relative dates:

- If the personalized expiration resolves to a duration greater than 30 days, Braze automatically caps it at the 30-day maximum.
- The Content Card is still sent to the user with the capped expiration.
- The user progresses to the next step in the Canvas.

This capping ensures that cards with personalized expiry are delivered even when the resolved duration exceeds the platform limit. The processing ledger outcome shows "Personalized expiration capped by max TTL" with details indicating `reason=capped_by_max_ttl` and `capped=true`.

### Expiration behavior

The Content Card remains available in the user's feed until it reaches its expiration date, even if the user progresses to subsequent steps in the Canvas journey. If you don't want the Content Card to be live when the next steps in the Canvas are delivered, make sure that the expiration is shorter than the delay on subsequent steps.

After a Content Card expires, it is automatically removed from the user's feed during the next refresh, even if they haven't viewed it yet.

## Content Card removal {#removal}

Content Cards can be removed when users complete a purchase or perform a custom event. You can select one of the following as the removal event: **Perform Custom Event** and **Place Order**. Then, select **Add Trigger**.

**Place Order** removal events accept [property filters](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events#property-filters), so you can remove a card only when the order matches, such as an order containing a particular product category.

!["Remove cards when users complete a purchase or perform a custom event." selected with the trigger to remove cards for users who place a specific order.](https://www.braze.com/docs/assets/img_archive/content-cards-in-canvas-removal-event.png?53f146e9d5efad17e17ca8b00a16bc74)

## Stopping and editing Canvases with Content Cards {#stopping-and-editing}

When you stop a Canvas that sends Content Cards, choose whether to **Remove card from feed** or **Leave card in feed** for users who already received a card. Cards that you leave in the feed stay until they expire or a removal event occurs. For more information, see [Stopped behavior](https://www.braze.com/docs/user_guide/messaging/governance/statuses#stopped-behavior).

After a Content Card is sent, its content can't be edited. If you edit a Canvas step, cards already created keep the content they had when they were created, and only cards created after the edit reflect the change. When cards are created at first impression, users who entered the step before the edit but haven't seen the card yet get the edited content. For strategies on updating launched cards, see [Updating launched cards](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card#updating-launched-cards).

## Reporting and analytics

After launching a Content Cards step in Canvas, you can begin to analyze several different metrics for this step. These metrics include the number of messages sent, unique daily impressions, conversion rates, total revenue, and more.

![Analytics for a Message step with the Content Card message performance.](https://www.braze.com/docs/assets/img_archive/content-cards-in-canvas-analytics.png?7041bb87307ee528f3dbffc81741fb2a)

For more information on the available metrics and their definitions, see [Report Metrics Glossary](https://www.braze.com/docs/user_guide/analytics/metrics_glossary).

The card creation setting you choose (at step entry or at first impression) affects how Braze counts messages sent compared to Canvas entries. For more information, see [Differences between creating cards at launch or entry versus at first impression](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card/card_creation#differences).

## Use cases

### Promotional offers

Add cards to a user's feed as they qualify for specific promotions and advertisements. For example, if a user becomes eligible for a new offer after performing an action or making a purchase, using Canvas you can send them a Content Card, in addition to other messaging channels, so that the next time they open the app the offer is available to them.

### Push notification inbox

There are times when a user may dismiss a push notification or delete an email, but you want to remind them or promote the offer in case they change their mind.

Using Canvas, you can add a component that sends both a Content Card and push notification to give users a persistent "inbox" of cards that align with promotional messages sent via push. 

### Multiple feeds based on categories

You can separate your Content Cards into multiple feeds based on categories such as different topics users can browse, or transactional and marketing feeds. For more information on creating multiple feeds using key-value pairs, check out our guide for [Customizing Content Card feeds](https://www.braze.com/docs/developer_guide/content_cards/customizing_cards/feed#implementing-multiple-feeds).

