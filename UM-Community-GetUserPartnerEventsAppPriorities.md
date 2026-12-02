# POST /um/Community/GetUserPartnerEventsAppPriorities/

Calls the `Community.GetUserPartnerEventsAppPriorities` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetUserPartnerEventsAppPriorities/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_GetUserPartnerEventsAppPriorities_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_GetUserPartnerEventsAppPriorities_Request`
>
> The `CCommunity_GetUserPartnerEventsAppPriorities_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetUserPartnerEventsAppPriorities_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `priorities` | array (object (`CCommunity_PartnerEventsAppPriority`)) | 1 | A list of `CCommunity_PartnerEventsAppPriority` objects |

## Example
`TODO`
