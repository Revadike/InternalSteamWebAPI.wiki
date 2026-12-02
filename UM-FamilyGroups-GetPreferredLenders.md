# GET /um/FamilyGroups/GetPreferredLenders/

Calls the `FamilyGroups.GetPreferredLenders` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetPreferredLenders/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetPreferredLenders_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetPreferredLenders_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetPreferredLenders_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `members` | array (object (`CFamilyGroups_GetPreferredLenders_Response_FamilyMember`)) | 1 | A list of `CFamilyGroups_GetPreferredLenders_Response_FamilyMember` objects |

## Example
`TODO`
