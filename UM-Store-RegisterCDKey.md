# POST /um/Store/RegisterCDKey/

Calls the `Store.RegisterCDKey` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/RegisterCDKey/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStore_RegisterCDKey_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CStore_RegisterCDKey_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `activation_code` | string | 1 | `TODO` |
> | `purchase_platform` | int32 | 2 | `TODO` |
> | `is_request_from_client` | bool | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_RegisterCDKey_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `purchase_result_details` | int32 | 1 | `TODO` |
> | `purchase_receipt_info` | object (`CStore_PurchaseReceiptInfo`) | 2 | A `CStore_PurchaseReceiptInfo` object |

## Example
`TODO`
