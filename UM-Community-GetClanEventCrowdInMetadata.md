# GET /um/Community/GetClanEventCrowdInMetadata/

Calls the `Community.GetClanEventCrowdInMetadata` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/GetClanEventCrowdInMetadata/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCommunity_GetClanEventCrowdInMetadata_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message |
>
> **Message**: `CCommunity_GetClanEventCrowdInMetadata_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `itemid` | uint64 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCommunity_GetClanEventCrowdInMetadata_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `crowdin_project_id` | uint64 | 1 | `TODO` |
> | `crowdin_file_id` | uint64 | 2 | `TODO` |

## Example
`TODO`
