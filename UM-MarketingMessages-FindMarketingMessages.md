# POST /um/MarketingMessages/FindMarketingMessages/

Calls the `MarketingMessages.FindMarketingMessages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/FindMarketingMessages/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CMarketingMessages_FindMarketingMessages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message.
>
> **Message**: `CMarketingMessages_FindMarketingMessages_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `lookup_type` | int32 | 1 | An enum value |
> | `gid` | fixed64 | 2 | `TODO` |
> | `message_type` | int32 | 3 | An enum value |
> | `gidlist` | array (fixed64) | 4 | `TODO` |
> | `title` | string | 5 | `TODO` |
> | `associated_id` | uint32 | 6 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_FindMarketingMessages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `messages` | array (object (`CMarketingMessageProto`)) | 1 | A list of `CMarketingMessageProto` objects |

## Example
`TODO`
