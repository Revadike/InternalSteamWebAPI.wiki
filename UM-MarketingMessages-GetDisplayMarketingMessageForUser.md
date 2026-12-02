# GET /um/MarketingMessages/GetDisplayMarketingMessageForUser/

Calls the `MarketingMessages.GetDisplayMarketingMessageForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/GetDisplayMarketingMessageForUser/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CMarketingMessages_GetDisplayMarketingMessage_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message |
>
> **Message**: `CMarketingMessages_GetDisplayMarketingMessage_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `gid` | fixed64 | 1 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 2 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 3 | The data to include in the response |

## Response
> ### 200 OK
>
> **Message**: `CMarketingMessages_GetDisplayMarketingMessage_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `message` | object (`CDisplayMarketingMessage`) | 1 | A `CDisplayMarketingMessage` object |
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
