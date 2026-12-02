# POST /um/FamilyGroups/GetPlaytimeSummary/

Calls the `FamilyGroups.GetPlaytimeSummary` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetPlaytimeSummary/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFamilyGroups_GetPlaytimeSummary_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message.
>
> **Message**: `CFamilyGroups_GetPlaytimeSummary_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | fixed64 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetPlaytimeSummary_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `entries` | array (object (`CFamilyGroups_PlaytimeEntry`)) | 1 | A list of `CFamilyGroups_PlaytimeEntry` objects |
> | `entries_by_owner` | array (object (`CFamilyGroups_PlaytimeEntry`)) | 2 | A list of `CFamilyGroups_PlaytimeEntry` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
