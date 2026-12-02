# GET /um/Community/GetUserPartnerEventNews/

Calls the `Community.GetUserPartnerEventNews` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetUserPartnerEventNews/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCommunity_GetUserPartnerEventNews_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message |
>
> **Message**: `CCommunity_GetUserPartnerEventNews_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `count` | uint32 | 1 | The number of items |
> | `offset` | uint32 | 2 | `TODO` |
> | `rtime32_start_time` | uint32 | 3 | `TODO` |
> | `rtime32_end_time` | uint32 | 4 | `TODO` |
> | `language_preference` | array (uint32) | 5 | `TODO` |
> | `filter_event_type` | array (int32) | 6 | An enum value |
> | `filter_to_appid` | bool | 7 | `TODO` |
> | `app_list` | array (object (`CAppPriority`)) | 8 | A list of `CAppPriority` objects |
> | `count_after` | uint32 | 9 | `TODO` |
> | `count_before` | uint32 | 10 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetUserPartnerEventNews_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `results` | array (object (`CClanMatchEventByRange`)) | 1 | The results |

## Example
`TODO`
