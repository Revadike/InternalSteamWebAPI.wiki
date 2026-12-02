# GET /um/FamilyGroups/GetInviteCheckResults/

Calls the `FamilyGroups.GetInviteCheckResults` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetInviteCheckResults/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetInviteCheckResults_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetInviteCheckResults_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `steamid` | fixed64 | 2 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetInviteCheckResults_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `wallet_country_matches` | bool | 1 | `TODO` |
> | `ip_match` | bool | 2 | `TODO` |
> | `join_restriction` | uint32 | 3 | `TODO` |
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
