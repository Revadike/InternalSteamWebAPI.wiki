# GET /um/MarketingMessages/GetDisplayMarketingMessageAdmin/

Calls the `MarketingMessages.GetDisplayMarketingMessageAdmin` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/GetDisplayMarketingMessageAdmin/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CMarketingMessages_GetDisplayMarketingMessage_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message |
>
> **Message**: `CMarketingMessages_GetDisplayMarketingMessage_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gid` | fixed64 | 1 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_GetDisplayMarketingMessage_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `message` | object (`CDisplayMarketingMessage`) | 1 | A `CDisplayMarketingMessage` object |

## Example
`TODO`
