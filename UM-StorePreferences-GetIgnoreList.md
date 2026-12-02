# GET /um/StorePreferences/GetIgnoreList/

Calls the `StorePreferences.GetIgnoreList` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StorePreferences/GetIgnoreList/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStorePreferences_GetIgnoreList_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storepreferences.proto) protobuf message |
>
> **Message**: `CStorePreferences_GetIgnoreList_Request`
>
> The `CStorePreferences_GetIgnoreList_Request` message has no fields.

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStorePreferences_GetIgnoreList_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ignore_list` | array (object (`CStorePreferences_GetIgnoreList_Response_IgnoreListEntry`)) | 1 | A list of `CStorePreferences_GetIgnoreList_Response_IgnoreListEntry` objects |

## Example
`TODO`
