# Supported access methods for in-app messages, Content Cards, Banners, and push notifications

> Learn which method Braze supports for delivering in-app messages, Content Cards, Banners, and push notifications to your users' devices.

**Important:**


Braze supports only a Braze SDK for delivering in-app messages, Content Cards, Banners, and push notifications to devices. Any other approach is unsupported. This includes sending requests directly to your SDK endpoint. Braze may block traffic that risks the stability of the platform.



## Supported method

To deliver these channels to devices, [integrate a Braze SDK](https://www.braze.com/docs/developer_guide/sdk_integration) into your app or site. The SDK handles requests, retries, and rate limiting for you.

## Unsupported access

Your [SDK endpoint](https://www.braze.com/docs/user_guide/administer/personal/sdk_endpoints) is the URL that a Braze SDK sends its requests to. It is not the same as the REST endpoint, which you use for the Braze REST API. The requests that SDKs send to the SDK endpoint are an internal interface between the Braze SDKs and Braze. Braze doesn't document this interface, and can change it at any time without notice.

The following approaches are unsupported:

- Sending requests directly to your SDK endpoint without a Braze SDK, for example from your own server or script
- Replaying, copying, or reverse-engineering requests that a Braze SDK sends
- Building an unofficial client that imitates a Braze SDK

Braze doesn't provide support for unsupported access and doesn't guarantee that it will keep working.

## Traffic management

Braze may rate limit or block traffic that risks the stability of the platform. This applies to traffic from unsupported access methods. Braze may take this action without prior notice.

## Related articles

- [Integrate the Braze SDK](https://www.braze.com/docs/developer_guide/sdk_integration)
- [SDK rate limits](https://www.braze.com/docs/developer_guide/sdk_integration/rate_limits)
- [SDK authentication](https://www.braze.com/docs/developer_guide/sdk_integration/authentication)
