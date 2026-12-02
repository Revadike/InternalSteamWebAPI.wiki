# POST /um/MarketingMessages/UpdateMarketingMessage/

Calls the `MarketingMessages.UpdateMarketingMessage` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/UpdateMarketingMessage/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CMarketingMessages_UpdateMarketingMessage_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message.
>
> **Message**: `CMarketingMessages_UpdateMarketingMessage_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gid` | fixed64 | 1 | `TODO` |
> | `message` | object (`CMarketingMessageProto`) | 2 | A `CMarketingMessageProto` object |
> | `from_json` | bool | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_UpdateMarketingMessage_Response`
>
> The `CMarketingMessages_UpdateMarketingMessage_Response` message has no fields.

## Example
`TODO`
