# POST /um/Store/SkipDiscoveryQueueItem/

Calls the `Store.SkipDiscoveryQueueItem` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/SkipDiscoveryQueueItem/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_SkipDiscoveryQueueItem_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_SkipDiscoveryQueueItem_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `queue_type` | int32 | 1 | The discovery queue type |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `store_page_filter` | object (`CStorePageFilter`) | 3 | A `CStorePageFilter` object |

## Response
> ### 200 OK
>
> **Message**: `CStore_SkipDiscoveryQueueItem_Response`
>
> The `CStore_SkipDiscoveryQueueItem_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
