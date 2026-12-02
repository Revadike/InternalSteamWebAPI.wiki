# GET /um/Community/GetUserPartnerEventViewStatus/

Calls the `Community.GetUserPartnerEventViewStatus` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetUserPartnerEventViewStatus/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCommunity_GetUserPartnerEventViewStatus_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message |
>
> **Message**: `CCommunity_GetUserPartnerEventViewStatus_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `event_gids` | array (fixed64) | 1 | `TODO` |
> | `include_read_events_only` | bool | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetUserPartnerEventViewStatus_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `events` | array (object (`CCommunity_GetUserPartnerEventViewStatus_Response_PartnerEvent`)) | 1 | A list of `CCommunity_GetUserPartnerEventViewStatus_Response_PartnerEvent` objects |

## Example
`TODO`
