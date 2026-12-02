# POST /um/FamilyGroups/SetPreferredLender/

Calls the `FamilyGroups.SetPreferredLender` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/SetPreferredLender/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CFamilyGroups_SetPreferredLender_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message.
>
> **Message**: `CFamilyGroups_SetPreferredLender_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `lender_steamid` | fixed64 | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CFamilyGroups_SetPreferredLender_Response`
>
> The `CFamilyGroups_SetPreferredLender_Response` message has no fields.

## Example
`TODO`
