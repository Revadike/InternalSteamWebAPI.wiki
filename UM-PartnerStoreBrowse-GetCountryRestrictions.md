# GET /um/PartnerStoreBrowse/GetCountryRestrictions/

Calls the `PartnerStoreBrowse.GetCountryRestrictions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/PartnerStoreBrowse/GetCountryRestrictions/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPartnerStoreBrowse_GetCountryRestrictions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_partnerstorebrowse.proto) protobuf message |
>
> **Message**: `CPartnerStoreBrowse_GetCountryRestrictions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `ids` | array (object (`StoreItemID`)) | 1 | A list of store item IDs (`appid`, `packageid` or `bundleid`) |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPartnerStoreBrowse_GetCountryRestrictions_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `results` | array (object (`CPartnerStoreBrowse_GetCountryRestrictions_Response_CCountryRestrictions`)) | 1 | The results |
> | `no_info` | array (object (`StoreItemID`)) | 2 | A list of `StoreItemID` objects |

## Example
`TODO`
