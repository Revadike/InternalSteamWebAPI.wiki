# GET /um/MarketingMessages/GetPartnerReadyToPublishMessages/

Calls the `MarketingMessages.GetPartnerReadyToPublishMessages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/GetPartnerReadyToPublishMessages/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CMarketingMessages_GetPartnerReadyToPublishMessages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message |
>
> **Message**: `CMarketingMessages_GetPartnerReadyToPublishMessages_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `partnerid` | uint32 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CMarketingMessages_GetPartnerReadyToPublishMessages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `messages` | array (object (`CDisplayMarketingMessage`)) | 1 | A list of `CDisplayMarketingMessage` objects |

## Example
`TODO`
