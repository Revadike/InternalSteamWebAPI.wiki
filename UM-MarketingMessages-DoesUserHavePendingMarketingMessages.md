# GET /um/MarketingMessages/DoesUserHavePendingMarketingMessages/

Calls the `MarketingMessages.DoesUserHavePendingMarketingMessages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/DoesUserHavePendingMarketingMessages/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CMarketingMessages_DoesUserHavePendingMarketingMessages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message |
>
> **Message**: `CMarketingMessages_DoesUserHavePendingMarketingMessages_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `country_code` | string | 2 | The country code of the region (e.g. `US`) |
> | `elanguage` | int32 | 3 | The numeric language code |
> | `operating_system` | int32 | 4 | `TODO` |
> | `client_package_version` | int32 | 5 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_DoesUserHavePendingMarketingMessages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `has_pending_messages` | bool | 1 | `TODO` |
> | `pending_message_count` | int32 | 2 | `TODO` |

## Example
`TODO`
