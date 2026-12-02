# GET /um/Clan/GetAdjacentPartnerEvents/

Calls the `Clan.GetAdjacentPartnerEvents` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Clan/GetAdjacentPartnerEvents/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CClan_GetAdjacentPartnerEvents_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clan.proto) protobuf message |
>
> **Message**: `CClan_GetAdjacentPartnerEvents_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `clan_event_gid` | fixed64 | 2 | `TODO` |
> | `clan_announcement_gid` | fixed64 | 3 | `TODO` |
> | `count_earlier` | uint32 | 4 | `TODO` |
> | `count_later` | uint32 | 5 | `TODO` |
> | `required_tags` | array (string) | 6 | `TODO` |
> | `require_no_tags` | bool | 7 | `TODO` |
> | `language_preference` | array (uint32) | 8 | `TODO` |
> | `rtime_oldest_date` | uint32 | 9 | `TODO` |
> | `include_old_announcements` | bool | 10 | `TODO` |
> | `include_old_events` | bool | 11 | `TODO` |
> | `exclude_tags` | array (string) | 12 | `TODO` |
> | `event_type_filter` | array (int32) | 13 | An enum value |
> | `exclude_event_types` | array (int32) | 14 | An enum value |
> | `only_summaries` | bool | 15 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CClan_GetAdjacentPartnerEvents_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `event_data` | array (object (`CClanEventData`)) | 1 | A list of `CClanEventData` objects |
> | `more_before` | bool | 2 | `TODO` |
> | `more_after` | bool | 3 | `TODO` |
> | `clan_is_creator_home` | bool | 4 | `TODO` |
> | `clan_is_ogg` | bool | 5 | `TODO` |
> | `clan_is_ovg` | bool | 6 | `TODO` |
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
