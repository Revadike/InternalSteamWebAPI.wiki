# POST /um/Community/ClearSinglePartnerEventsAppPriority/

Calls the `Community.ClearSinglePartnerEventsAppPriority` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/ClearSinglePartnerEventsAppPriority/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_ClearSinglePartnerEventsAppPriority_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_ClearSinglePartnerEventsAppPriority_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_ClearSinglePartnerEventsAppPriority_Response`
>
> The `CCommunity_ClearSinglePartnerEventsAppPriority_Response` message has no fields.

## Example
`TODO`
