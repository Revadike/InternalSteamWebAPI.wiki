# GET /um/FamilyGroups/GetPurchaseRequests/

Calls the `FamilyGroups.GetPurchaseRequests` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/FamilyGroups/GetPurchaseRequests/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CFamilyGroups_GetPurchaseRequests_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_familygroups.proto) protobuf message |
>
> **Message**: `CFamilyGroups_GetPurchaseRequests_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `family_groupid` | uint64 | 1 | `TODO` |
> | `request_ids` | array (uint64) | 3 | `TODO` |
> | `rt_include_completed_since` | uint32 | 4 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CFamilyGroups_GetPurchaseRequests_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `requests` | array (object (`PurchaseRequest`)) | 1 | A list of `PurchaseRequest` objects |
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
