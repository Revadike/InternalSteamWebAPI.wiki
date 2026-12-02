# GET /um/FamilyGroups/GetFamilyGroupForUser/

Calls the `FamilyGroups.GetFamilyGroupForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetFamilyGroupForUser/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetFamilyGroupForUser_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetFamilyGroupForUser_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `include_family_group_response` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetFamilyGroupForUser_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `is_not_member_of_any_group` | bool | 2 | `TODO` |
> | `latest_time_joined` | uint32 | 3 | `TODO` |
> | `latest_joined_family_groupid` | uint64 | 4 | `TODO` |
> | `pending_group_invites` | array (object (`FamilyGroupPendingInviteForUser`)) | 5 | A list of `FamilyGroupPendingInviteForUser` objects |
> | `role` | uint32 | 6 | `TODO` |
> | `cooldown_seconds_remaining` | uint32 | 7 | `TODO` |
> | `family_group` | object (`CFamilyGroups_GetFamilyGroup_Response`) | 8 | A `CFamilyGroups_GetFamilyGroup_Response` object |
> | `can_undelete_last_joined_family` | bool | 9 | `TODO` |
> | `membership_history` | array (object (`FamilyGroupMembership`)) | 10 | A list of `FamilyGroupMembership` objects |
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
```http
GET https://store.steampowered.com/um/FamilyGroups/GetFamilyGroupForUser/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "family_groupid": "19245997",
    "is_not_member_of_any_group": false,
    "latest_time_joined": 1759251752,
    "latest_joined_family_groupid": "19245997",
    "role": 1,
    "cooldown_seconds_remaining": 0,
    "can_undelete_last_joined_family": false,
    "membership_history": [
        {
            "family_groupid": "19245997",
            "rtime_joined": 1759251752,
            "rtime_left": 0,
            "role": 1,
            "participated": false
        },
        {
            "family_groupid": "19245997",
            "rtime_joined": 1757881668,
            "rtime_left": 1757883885,
            "role": 1,
            "participated": false
        }
    ]
}
```
