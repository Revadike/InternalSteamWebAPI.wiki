# GET /um/StoreBrowse/GetDLCForApps/

Calls the `StoreBrowse.GetDLCForApps` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetDLCForApps/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetDLCForApps_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetDLCForApps_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `store_page_filter` | object (`CStorePageFilter`) | 2 | A `CStorePageFilter` object |
> | `appids` | array (object (`StoreItemID`)) | 3 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `steamid` | uint64 | 4 | The 64-bit SteamID |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetDLCForApps_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `dlc_data` | array (object (`CStoreBrowse_GetDLCForApps_Response_DLCData`)) | 1 | A list of `CStoreBrowse_GetDLCForApps_Response_DLCData` objects |
> | `playtime` | array (object (`CStoreBrowse_GetDLCForApps_Response_PlaytimeForApp`)) | 2 | A list of `CStoreBrowse_GetDLCForApps_Response_PlaytimeForApp` objects |

## Example
`TODO`
