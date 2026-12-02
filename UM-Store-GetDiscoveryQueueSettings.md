# GET /um/Store/GetDiscoveryQueueSettings/

Calls the `Store.GetDiscoveryQueueSettings` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetDiscoveryQueueSettings/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetDiscoveryQueueSettings_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetDiscoveryQueueSettings_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `queue_type` | int32 | 1 | The discovery queue type |
> | `store_page_filter` | object (`CStorePageFilter`) | 2 | A `CStorePageFilter` object |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_GetDiscoveryQueueSettings_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `country_code` | string | 1 | The country code of the region (e.g. `US`) |
> | `settings` | object (`CStoreDiscoveryQueueSettings`) | 2 | A `CStoreDiscoveryQueueSettings` object |

## Example
`TODO`
