# Push message and image formats

> This reference article describes message and image formats for push notifications.

For best results, refer to the following image size and message length guidelines when crafting your push messages. There may be some variance depending on the presence of an image, the notification state (iOS) and display setting of the user's device, as well as the size of the device. When in doubt, keep your copy short and sweet.

## Title and body limits {#title-and-body-limits}

Braze doesn't enforce a separate maximum character count for a push title or message body. The limit that Braze enforces is the size, in bytes, of the entire push payload. How much of the title and body a user sees depends on their device, operating system, and display settings.

### Payload size limits

The following table lists the payload size limits for each platform. Braze adds its own fields to every payload for integration and analytics purposes, so the approximate content budget is lower than the maximum size.

<table aria-label="Push payload size limits by platform">
  <caption>Push payload size limits by platform</caption>
  <thead>
    <tr>
      <th>Platform</th>
      <th>Maximum payload size</th>
      <th>Approximate content budget</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>iOS</td>
      <td>4,096&nbsp;bytes</td>
      <td>3,960&nbsp;bytes</td>
    </tr>
    <tr>
      <td>Android</td>
      <td>4,096&nbsp;bytes</td>
      <td>3,930&nbsp;bytes</td>
    </tr>
    <tr>
      <td>Web</td>
      <td>4,096&nbsp;bytes</td>
      <td>3,794&nbsp;bytes</td>
    </tr>
    <tr>
      <td>Kindle</td>
      <td>6,144&nbsp;bytes</td>
      <td>5,985&nbsp;bytes</td>
    </tr>
  </tbody>
</table>

These estimates account for standard Braze overhead. The final serialized payload, including personalization and optional fields, must fit within the maximum payload size.

Huawei push has the same 4,096-byte maximum payload size as iOS, Android, and Web.

The payload size counts everything in the push, not only the title and body. This includes the final render of any Liquid personalization, URLs for images and click targets, button names, and key-value pairs. For the full list, see [What is a push payload?](https://www.braze.com/docs/user_guide/channels/push/best_practices#what-is-a-push-payload)

Keep the following in mind when you check your message against these limits:

- The limits are in bytes, not characters. Characters outside the ASCII set, such as emoji and accented letters, take more than one byte each.
- Because Liquid renders differently for each user, the size of your payload can vary from user to user.
- Braze checks the payload size when it validates an API request. This check renders your message without recipient attributes, so [`/messages/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages) returns a 400 error only for payloads that exceed the maximum size at that point. For details, see [API errors](https://www.braze.com/docs/api/errors).
- If personalization causes a payload to exceed the maximum size later, the request can still succeed, but Braze cancels the push send for the affected device.

### Display length

Devices truncate long titles and bodies when they display a push. For recommended lengths, refer to the **Text** tab for each platform in the following sections. For more information about how iOS truncates text, see [iOS character count guidelines](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/rich_notifications#character-count).

## iOS and Android push




**Image Type** | **Recommended Image Size** | **Max Image Size** | **File Types**
--- | --- | --- | ---
(iOS) 2:1 *Recommended* | 500&nbsp;KB | 5&nbsp;MB | PNG, JPEG, GIF
(Android) Push icon | 500&nbsp;KB | 5&nbsp;MB | PNG, JPEG
(Android) Expanded notification | 500&nbsp;KB | 5&nbsp;MB | PNG, JPEG
(Android) Inline image | 500&nbsp;KB | 5&nbsp;MB | PNG, JPEG
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="iOS and Android push" }

**Note:**


Inline image push uses a 3:2 aspect ratio.
























| Message Type | Recommended Message Length (Text only) | Recommended Message Length (Rich)
--- | ---
(iOS) Lock Screen | 160 characters | 130 characters
(iOS) Notification Center | 160 characters | 130 characters
(iOS) Banner Alert | 80 characters | 65 characters
(Android) Lock Screen | 49 characters | N/A
(Android) Notification Drawer | 597 characters | N/A
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="iOS and Android push" }

Wondering how many characters you can use in an iOS push notification without it being truncated? Check out our [iOS character count guidelines](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/rich_notifications#character-count).

For the maximum payload size, see [Payload size limits](#payload-size-limits).






![iOS push notification with text that reads: "Hi! This is an iOS Push with an image" with an emoji. There is a small image beside the text.](https://www.braze.com/docs/assets/img_archive/braze_richpush1.png?ef4e0bdea0cc8bad17fcdd73d3217f6e){: style="max-width:50%;"}
![iOS push notification on a hard push with the same text as the previous message with an expanded image preceding the text.](https://www.braze.com/docs/assets/img_archive/braze_richpush2.png?d084b6ecdf38632d542b0312de9ef22a){: style="max-width:50%;"}




![Android push notification with a large image under the message text.](https://www.braze.com/docs/assets/img_archive/android_push_img2.png?e3ea367aa6289702384fd3d9bbc4df0b)

**Note:**


Large image notifications display best when using an image of at least 600x300 pixels.










![iOS push notification with text that reads: "Hi! This is an iOS Push".](https://www.braze.com/docs/assets/img_archive/iOS_push_notification_small.png?3cb03d1af1f40aa294bc9c9bcc893603)



![Android push notification displayed on the home screen.](https://www.braze.com/docs/assets/img_archive/Push_Android_2.png?1dc8a0d31e842142c9476b7131136313)





## Web push




| **Browser** | **Recommended Icon Size**
| --- | ---
{: .reset-td-br-1 .reset-td-br-2 aria-label="Web push" }
Chrome | 192 x 192 ≥
Firefox | 192 x 192 ≥
Safari | 192 x 192 ≥ (Icons are configurable on a per-campaign basis with Safari 16+ on macOS 13+)
Opera | 192x192 ≥
{: .reset-td-br-1 .reset-td-br-2 aria-label="Web push" }

| **Browser** | **Platform** | **Large Image Size**
| --- | --- | ---
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Web push" }
Chrome | Android | 2:1 aspect ratio
Firefox | Android | N/A
Chrome | Windows | 2:1 aspect ratio
Edge | Windows | 2:1 aspect ratio
Firefox | Windows | N/A
Firefox | Windows | 2:1 aspect ratio
Safari | macOS | N/A
Chrome | macOS | N/A
Firefox | macOS | N/A
Opera | macOS | N/A
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Web push" }




These character counts are display guidance, not limits enforced by Braze. The enforced limit applies to the entire serialized push payload. For more information, see [Payload size limits](#payload-size-limits).

| **Browser** | **Platform** | **Title display-length guidance**  | **Body display-length guidance**
| --- | --- | --- | ---
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Web push" }
Chrome | Android | 35 | 50
Firefox | Android | 35 | 50
Chrome | Windows | 50 | 120
Edge | Windows | 50 | 120
Firefox | Windows | 54 | 200
Opera | Windows | 50 | 120
Chrome | macOS | 35 | 50
Safari | macOS | 38 | 84
Firefox | macOS | 38 | 42
Opera | macOS | 38 | 42
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3  .reset-td-br-4 aria-label="Web push" }



