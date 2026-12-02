# GET /um/Billing/GetRecurringSubscriptionsCount/

Calls the `Billing.GetRecurringSubscriptionsCount` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Billing/GetRecurringSubscriptionsCount/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CBilling_GetRecurringSubscriptionsCount_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_billing.proto) protobuf message |
>
> **Message**: `CBilling_GetRecurringSubscriptionsCount_Request`
>
> The `CBilling_GetRecurringSubscriptionsCount_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CBilling_GetRecurringSubscriptionsCount_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `active_subscriptions_count` | int32 | 1 | `TODO` |
> | `inactive_subscriptions_count` | int32 | 2 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/Billing/GetRecurringSubscriptionsCount/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "active_subscriptions_count": 0,
    "inactive_subscriptions_count": 0
}
```
