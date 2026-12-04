# Application-to-Person 10-Digit Long Codes

> A2P 10DLC refers to a system in the United States that allows businesses to send Application-to-Person (A2P) type messaging through a standard 10-digit long code (10DLC) phone number. These registered long codes are granted higher throughput, better deliverability, and improved compliance than the standard long code.

**Important:**


All customers who currently have and/or use US long codes to send to US customers are required to register their long codes for 10DLC; those who fail to do so will experience heavy filtering of all messages. This application process takes 4-6 weeks.



## Why it's necessary

Historically, long codes were meant for Person-to-Person (P2P) messaging. When businesses used them for commercial messaging, they faced limited throughput and heightened filtering. Major US carriers now require A2P 10DLC registration for commercial messaging on long codes.

10DLC offers the following benefits: 
- **Higher Throughput**: 10DLC numbers support a higher volume of messages than regular long codes.
- **Better Deliverability**: 10DLC numbers are designated for A2P traffic, so messages sent with these numbers are more likely to reach the recipient and are less likely to get filtered or rejected by the carrier than messages sent via regular local long codes. 
- **Improved Compliance**: Using a local long code for commercial text messaging is against the [CTIA](https://api.ctia.org/wp-content/uploads/2019/07/190719-CTIA-Messaging-Principles-and-Best-Practices-FINAL.pdf) guidelines. 10DLC numbers were designated for mass messaging and allow brands to comply with industry regulations without relying on short codes.
- **Lower Cost**: Compared with short codes, 10DLC is typically more cost-effective for lower messaging volumes. For brands sending more than 100,000 messages a day, we recommend using a short code. 

## What you need to know

### Access

Registering long codes with A2P 10DLC will take 4-6 weeks.

### Costs 

Registering with A2P 10DLC may include several types of fees:

| Fee Type | Description |
| -------- | ---------- |
| Registration Fees | Nominal fees applied when registering your brand and use case across all major US networks. |
| Secondary Vetting Fees | Brands can appeal their [Brand Trust Score](#trust-score) and request a secondary vetting process to improve their overall throughput; there is a fee associated with this process. |
| Carrier Fees | Fees charged by carriers for outbound SMS and MMS messages. Unregistered long-code traffic is typically priced and filtered more aggressively than registered 10DLC traffic. Fee amounts change over time—check with your SMS provider for current figures. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Costs" }

See Twilio's article [What pricing and fees are associated with the A2P 10DLC service?](https://support.twilio.com/hc/en-us/articles/1260803965530-What-pricing-and-fees-are-associated-with-the-A2P-10DLC-service-) for updated fee estimates.

### Throughput

Message throughput for your 10DLC depends on several factors, including brand trust score, daily message limits, and your messaging use cases.

#### Brand trust score {#trust-score}

The Campaign Registry (TCR) is a third-party agency that uses a reputation algorithm to review specific criteria relating to your company and assign a trust score that determines messaging throughput for each brand. This trust score will be assigned when a customer registers for US 10DLC messaging. The higher the trust score, the better the messages per second (MPS) you will experience. 

|     | Trust Score | AT&T | T-Mobile | Verizon |
| --- | ----------- | ---- | -------- | ------- |
| High | 75-100 | 75 MPS | 75 MPS | 75 MPS |
| Medium | 50-74 | 40 MPS | 40 MPS | 40 MPS |
| Low | 1-49 | 4 MPS | 4 MPS | 4 MPS | 
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="Brand trust score #trust-score" }

**Tip:**


Companies listed in the Russell 3000 Index are typically granted a high throughput and brand trust score after 10DLC registration and review. 

 

#### Daily message limits

Daily limits range from 2,000 to 200,000 messages depending on your brand trust score and apply across all long codes. High brand trust scores can reach about 75 messages per second per major carrier (see the [trust score table](#trust-score)), but carrier daily caps still apply. 

For mid-to-high volume programs, use registered 10DLC or a short code instead of toll-free numbers. Use a short code when daily peak volume exceeds the 10DLC daily limit.

#### Messaging use cases

Throughput is also affected by the type of messaging use case you choose. Most customers will fall under the standard marketing or mixed marketing use case. Other less common use cases will be susceptible to differing throughput values.

Depending on your use case, the trust score needed to achieve the maximum throughput will vary. The following tables list standard use cases and common use case trust score ranges. For special use cases such as emergency services or charity, reference the [Twilio docs](https://support.twilio.com/hc/en-us/articles/1260803225669-Message-throughput-MPS-and-Trust-Scores-for-A2P-10DLC-in-the-US).

| Standard Use Cases | Description |
| ------------------ | ----------- |
| Marketing | Promotional content such as sales and limited-time offers. |
| Mixed | Campaign that covers multiple use cases, such as Customer Care. | 
| Higher Education | Campaigns for higher education institutions. |
| Polling & Voting | Non-political polling and voting, such as customer surveys. |
| PSA | PSAs to raise awareness about a given topic. |
| Customer Care | Support, account management, and other customer interactions. |
| Delivery Notifications | Status of delivery messages. |
| Account Notifications | Notifications about the status of an account. |
| 2FA | Any authentication of account verification, such as OTP. | 
| Security Alerts | Notification of a compromised system. |
| Fraud Alerts | Messaging about potentially fraudulent activity. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Messaging use cases" }



A declared use case means you have chosen one specific non-marketing use case (for example, 2FA or Account Notifications).

| Trust Score | Total throughput toward major US networks | AT&T | T-Mobile | Verizon |
| --- | ----------- | ---- | -------- | ------- |
| 75-100 | 225 MPS | 75 MPS | 75 MPS | 75 MPS |
| 50-74	 | 120 MPS | 40 MPS | 40 MPS | 40 MPS |
| 1-49 | 12 MPS | 4 MPS | 4 MPS | 4 MPS| 
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="Messaging use cases" }




Mixed marketing use cases can be registered for customers who want to send messages for multiple use cases from the same set of numbers or for marketing.

| Trust Score | Total throughput toward major US networks | AT&T | T-Mobile  | Verizon |
| --- | ----------- | ---- | -------- | ------- |
| 75-100 | 225 MPS | 75 MPS | 75 MPS | 75 MPS |
| 50-74 | 120 MPS | 40 MPS | 40 MPS | 40 MPS |
| 1-49 | 12 MPS | 4 MPS | 4 MPS | 4 MPS| 
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="Messaging use cases" }




Visit the Twilio 10DLC article to check out updated [throughput estimates](https://support.twilio.com/hc/en-us/articles/1260803225669-Message-throughput-MPS-and-Trust-Scores-for-A2P-10DLC-in-the-US).

## Next steps

If you have not yet registered for 10DLC, work with your customer success manager to register your long codes. Contact your customer success manager to get started on your 10DLC registration.

**Important:**


Unregistered US long codes used for A2P traffic experience heavy carrier filtering.


