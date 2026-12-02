# POST /um/Community/ClearUserPartnerEventsAppPriorities/

Calls the `Community.ClearUserPartnerEventsAppPriorities` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/ClearUserPartnerEventsAppPriorities/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_ClearUserPartnerEventsAppPriorities_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_ClearUserPartnerEventsAppPriorities_Request`
>
> The `CCommunity_ClearUserPartnerEventsAppPriorities_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_ClearUserPartnerEventsAppPriorities_Response`
>
> The `CCommunity_ClearUserPartnerEventsAppPriorities_Response` message has no fields.

## Example
`TODO`
