# POST /um/FamilyGroups/ResendInvitationToFamilyGroup/

Calls the `FamilyGroups.ResendInvitationToFamilyGroup` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/ResendInvitationToFamilyGroup/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFamilyGroups_ResendInvitationToFamilyGroup_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message.
>
> **Message**: `CFamilyGroups_ResendInvitationToFamilyGroup_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `steamid` | uint64 | 2 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_ResendInvitationToFamilyGroup_Response`
>
> The `CFamilyGroups_ResendInvitationToFamilyGroup_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
