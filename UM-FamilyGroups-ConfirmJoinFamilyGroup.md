# POST /um/FamilyGroups/ConfirmJoinFamilyGroup/

Calls the `FamilyGroups.ConfirmJoinFamilyGroup` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/ConfirmJoinFamilyGroup/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFamilyGroups_ConfirmJoinFamilyGroup_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message.
>
> **Message**: `CFamilyGroups_ConfirmJoinFamilyGroup_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `invite_id` | uint64 | 2 | The invite ID |
> | `nonce` | uint64 | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_ConfirmJoinFamilyGroup_Response`
>
> The `CFamilyGroups_ConfirmJoinFamilyGroup_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
