# GET /um/FamilyGroups/GetSharedLibraryApps/

Calls the `FamilyGroups.GetSharedLibraryApps` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetSharedLibraryApps/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetSharedLibraryApps_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetSharedLibraryApps_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | fixed64 | 1 | `TODO` |
> | `include_own` | bool | 2 | `TODO` |
> | `include_excluded` | bool | 3 | `TODO` |
> | `language` | string | 5 | The language (e.g. `english`) |
> | `max_apps` | uint32 | 6 | `TODO` |
> | `include_non_games` | bool | 7 | `TODO` |
> | `steamid` | fixed64 | 8 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetSharedLibraryApps_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `apps` | array (object (`CFamilyGroups_GetSharedLibraryApps_Response_SharedApp`)) | 1 | A list of `CFamilyGroups_GetSharedLibraryApps_Response_SharedApp` objects |
> | `owner_steamid` | fixed64 | 2 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
