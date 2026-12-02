# POST /um/MarketingMessages/MarkMessageClicked/

Calls the `MarketingMessages.MarkMessageClicked` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/MarkMessageClicked/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CMarketingMessages_MarkMessageClicked_Notification`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message.
>
> **Message**: `CMarketingMessages_MarkMessageClicked_Notification`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gid` | fixed64 | 1 | `TODO` |
> | `display_index` | uint32 | 2 | `TODO` |
> | `template_type` | int32 | 3 | An enum value |
> | `click_location` | int32 | 4 | An enum value |

## Response
> ### 200 OK
>
> **Message**: `NoResponse`
>
> The `NoResponse` message has no fields.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
