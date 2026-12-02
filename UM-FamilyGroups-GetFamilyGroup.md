# GET /um/FamilyGroups/GetFamilyGroup/

Calls the `FamilyGroups.GetFamilyGroup` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetFamilyGroup/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetFamilyGroup_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetFamilyGroup_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `send_running_apps` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetFamilyGroup_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `name` | string | 1 | The name |
> | `members` | array (object (`FamilyGroupMember`)) | 2 | A list of `FamilyGroupMember` objects |
> | `pending_invites` | array (object (`FamilyGroupPendingInvite`)) | 3 | A list of `FamilyGroupPendingInvite` objects |
> | `free_spots` | uint32 | 4 | `TODO` |
> | `country` | string | 5 | `TODO` |
> | `slot_cooldown_remaining_seconds` | uint32 | 6 | `TODO` |
> | `former_members` | array (object (`FamilyGroupFormerMember`)) | 7 | A list of `FamilyGroupFormerMember` objects |
> | `slot_cooldown_overrides` | uint32 | 8 | `TODO` |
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
