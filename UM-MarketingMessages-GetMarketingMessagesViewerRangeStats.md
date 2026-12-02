# POST /um/MarketingMessages/GetMarketingMessagesViewerRangeStats/

Calls the `MarketingMessages.GetMarketingMessagesViewerRangeStats` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/GetMarketingMessagesViewerRangeStats/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CMarketingMessages_GetMarketingMessagesViewerRangeStats_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message.
>
> **Message**: `CMarketingMessages_GetMarketingMessagesViewerRangeStats_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `rt_start_time` | uint32 | 1 | `TODO` |
> | `rt_end_time` | uint32 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_GetMarketingMessagesViewerRangeStats_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `stats` | array (object (`CMarketingMessageHourlyStats`)) | 1 | A list of `CMarketingMessageHourlyStats` objects |
> | `clicked_stats` | array (object (`CMarketingMessageClickedHourlyStats`)) | 2 | A list of `CMarketingMessageClickedHourlyStats` objects |

## Example
`TODO`
