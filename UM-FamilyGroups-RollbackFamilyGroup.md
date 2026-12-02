# POST /um/FamilyGroups/RollbackFamilyGroup/

Calls the `FamilyGroups.RollbackFamilyGroup` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/RollbackFamilyGroup/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFamilyGroups_RollbackFamilyGroup_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message.
>
> **Message**: `CFamilyGroups_RollbackFamilyGroup_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `rtime32_target` | uint32 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CFamilyGroups_RollbackFamilyGroup_Response`
>
> The `CFamilyGroups_RollbackFamilyGroup_Response` message has no fields.

## Example
`TODO`
