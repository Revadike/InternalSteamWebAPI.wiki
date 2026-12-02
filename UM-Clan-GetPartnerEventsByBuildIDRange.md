# GET /um/Clan/GetPartnerEventsByBuildIDRange/

Calls the `Clan.GetPartnerEventsByBuildIDRange` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Clan/GetPartnerEventsByBuildIDRange/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CClan_GetPartnerEventsByBuildIDRange_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clan.proto) protobuf message |
>
> **Message**: `CClan_GetPartnerEventsByBuildIDRange_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `requests` | array (object (`CClan_GetPartnerEventsByBuildIDRange_Request_PatchNoteRange`)) | 1 | A list of `CClan_GetPartnerEventsByBuildIDRange_Request_PatchNoteRange` objects |
> | `cursor` | string | 2 | `TODO` |
> | `count` | uint32 | 3 | The number of items |

## Response
> ### 200 OK
>
> **Message**: `CClan_GetPartnerEventsByBuildIDRange_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `matches` | array (object (`CClan_GetPartnerEventsByBuildIDRange_Response_PatchNotesDesc`)) | 1 | A list of `CClan_GetPartnerEventsByBuildIDRange_Response_PatchNotesDesc` objects |
> | `num_total_results` | uint32 | 2 | `TODO` |
> | `next_cursor` | string | 3 | `TODO` |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
