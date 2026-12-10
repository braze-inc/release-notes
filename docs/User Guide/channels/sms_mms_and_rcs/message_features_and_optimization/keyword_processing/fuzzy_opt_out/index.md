# Opt-out detection

> Users that send SMS, MMS, and RCS with Braze must adhere to the applicable laws, regulations, and industry standards that are defined. For opt-out, laws such as the TCPA dictate that when a user sends any message that constitutes a reasonable revocation of consent (including recognized opt-out keywords such as "STOP", "STOPALL", "UNSUBSCRIBE", "CANCEL", "END", or "QUIT"), all subsequent messaging related to that messaging program must be stopped. Braze automatically processes recognized opt-out keywords and unsubscribes the user.<br><br> Fuzzy opt-out and intelligent opt-out control how Braze handles inbound replies that don't exactly match an [opt-out keyword](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/keyword_processing/optin_optout) for the subscription group's **Opt-Out** category. Exact keyword matches still opt users out regardless of which option you select under **Opt-out detection**.

On each SMS, MMS, or RCS subscription group, open the English (primary) keyword category for **Opt-Out** and choose one **Opt-out detection** option:

| Option | What it does |
| --- | --- |
| **Keywords only** | Opts out users only on exact keyword matches. |
| **Fuzzy opt-out** | Detects replies that closely match an English opt-out keyword, such as "Stpo" or "Stoppp". |
| **Intelligent opt-out** | Uses AI to detect opt-out intent in any language, even when the reply isn't similar to a keyword, such as "Please take me off". When it unsubscribes a user, Braze sends the opt-out confirmation message from the English keyword category. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Opt-out detection options" }

**Keywords only** is the default. Exact opt-out keywords (default and custom) always apply with every option. For US brands, automatically unsubscribing when opt-out intent is detected is strongly recommended to comply with TCPA requirements.

## Fuzzy opt-out

Fuzzy opt-out recognizes inbound messages that don't match a configured opt-out keyword but still look like opt-out intent through typos or substrings.

![iOS message chat that shows outbound opt-out messages in response to the inbound fuzzy opt-out "Please stopppp".](https://www.braze.com/docs/assets/img/sms/fuzzy1.jpg?07695e2227980555a87321f4d04589da){: style="float:right;max-width:30%;margin-left:15px;"}

### What is deemed as fuzzy?

The criteria for an inbound response to be deemed as "fuzzy" are as follows (comparisons use every keyword in the **Opt-Out** category, including defaults and custom keywords):

- If replacing a letter with an adjacent key on a QWERTY keyboard yields a matching opt-out keyword.
- A substring of the message matches an opt-out keyword.

For example, "Stpo" or "Please stopppp" will be deemed fuzzy. What happens next depends on your setting:

| Setting | What Braze does |
| --- | --- |
| **Automatically unsubscribe** | Unsubscribes the user and sends the opt-out confirmation message. |
| **Send opt-out instructions** | Sends your instruction message without unsubscribing. If the user then replies with an exact opt-out keyword, an unsubscribe event triggers. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Fuzzy opt-out response settings" }

## Intelligent opt-out

Intelligent opt-out uses a Braze-managed AI model to classify whether an unmatched inbound reply is asking to stop messages. It works for SMS and RCS subscription groups.

### Prerequisites

Before you can use Intelligent opt-out, make sure you have the following:

| Requirement | Description |
| --- | --- |
| Intelligent opt-out | The Intelligent opt-out feature is enabled for your company. |
| Generative AI | Generative AI is turned on for your company. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Intelligent opt-out prerequisites" }

Until these prerequisites are met, the subscription group shows the earlier **Fuzzy Opt-Out** toggle instead of the **Opt-out detection** options.

When a reply is classified as an opt-out request, Braze applies your setting:

| Setting | What Braze does |
| --- | --- |
| **Automatically unsubscribe** | Unsubscribes the user immediately, then sends the **Opt-out confirmation message** for the English keyword category. |
| **Send opt-out instructions** | Sends your custom **Opt-out instruction message** without unsubscribing yet. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Intelligent opt-out response settings" }

If the model provider is unavailable, Braze falls back to the same fuzzy keyword matching used for **Fuzzy opt-out**, so inbound processing isn't blocked.

<a id="configure-fuzzy-opt-out"></a>
## Configure Opt-out detection

1. Go to **Audience** > **Subscription Group Management** and select an **SMS/MMS/RCS** subscription group.
2. In **Global Keywords**, open the English (primary) language, find the **Opt-Out** category, and select the pencil icon.
3. Under **Opt-out detection**, choose **Keywords only**, **Fuzzy opt-out**, or **Intelligent opt-out**.
4. If you selected **Fuzzy opt-out** or **Intelligent opt-out**, choose what happens when a reply matches that method:
   - **Automatically unsubscribe:** Unsubscribe the user immediately, then send the opt-out confirmation message.
   - **Send opt-out instructions:** Send a custom **Opt-out instruction message** explaining how to unsubscribe.
5. If you selected **Send opt-out instructions**, enter your custom text in the **Opt-out instruction message** field. This field is required for that setting.
6. Select **Save**.

You can switch between **Keywords only**, **Fuzzy opt-out**, and **Intelligent opt-out** at any time. Only one method is active per subscription group.

<a id="best-practices-for-fuzzy-opt-out-messages"></a>
## Best practices for opt-out instruction messages

To create a clear, compliant, and positive experience for your subscribers, configure the **Opt-out instruction message** thoughtfully. That message guides users who sent a reply that looked like an opt-out but hasn't completed an unsubscribe yet.

### Critical considerations

**Warning:**


If you selected **Send opt-out instructions**, do not configure your instruction message to confirm an unsubscribe. The message must not contain language that implies a user has already successfully unsubscribed. For example, do not use "You have been unsubscribed," "You will not receive any more messages from this number," or "You are now opted out".



The instruction message is sent before the user has successfully opted out. Using confirmation language misleads the subscriber into believing they are unsubscribed when they are not, leading to continued unwanted messages, subscriber frustration, and significant compliance risks.

To unsubscribe users immediately when opt-out intent is detected, use **Automatically unsubscribe** instead.

**Warning:**


Do not configure your opt-out instruction message to be identical or similar to your exact opt-out keyword or your opt-out confirmation message.



If your instruction message is the same as, or too close to, your exact opt-out keyword (for example, if "STOP" is your exact keyword and your instruction message is "Text STOP to unsubscribe"), it can create confusion about whether the user's initial message actually resulted in an unsubscribe or if they need to take another action. The instruction message should always clarify what action the user needs to take.

### Examples of opt-out instruction messages

If you choose **Send opt-out instructions**, focus your message on guiding the user. For example, if your opt-out keyword is "STOP", these are good and poor examples:

<table role="presentation" class="reset-td-br-1 reset-td-br-2">
  <thead>
    <tr>
      <th style="width: 50%">
        Good examples <span aria-hidden="true">✅</span>
      </th>
      <th style="width: 50%">
        Poor examples <span aria-hidden="true">🚫</span>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>"To unsubscribe from all messages, please reply with the word STOP."</td>
      <td>"You have successfully been unsubscribed. You will not receive any more messages from this number. Reply START to resubscribe." (This is a direct confirmation of unsubscribe, which is misleading before the user has opted out.)</td>
    </tr>
    <tr>
      <td>"We received your message. If you'd like to stop receiving texts, please text STOP."</td>
      <td>"STOP." (This is just the exact keyword itself, which doesn't guide the user.)</td>
    </tr>
    <tr>
      <td>"Did you mean to unsubscribe? Reply STOP to opt out of all future messages."</td>
      <td>"Text STOP to unsubscribe." (If "STOP" is also your exact keyword, this is redundant and doesn't clarify the action if the initial message was unclear.)</td>
    </tr>
  </tbody>
</table>
