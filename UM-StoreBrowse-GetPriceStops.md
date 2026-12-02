# GET /um/StoreBrowse/GetPriceStops/

Calls the `StoreBrowse.GetPriceStops` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetPriceStops/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetPriceStops_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetPriceStops_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `country_code` | string | 1 | The country code of the region (e.g. `US`) |
> | `currency_code` | string | 2 | The currency code (e.g. `USD`) |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetPriceStops_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `price_stops` | array (object (`CStoreBrowse_GetPriceStops_Response_PriceStop`)) | 1 | A list of `CStoreBrowse_GetPriceStops_Response_PriceStop` objects |
> | `currency_code` | string | 2 | The currency code (e.g. `USD`) |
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
