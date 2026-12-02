# GET /um/UserAccount/GetAvailableValveDiscountPromotions/

Calls the `UserAccount.GetAvailableValveDiscountPromotions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/GetAvailableValveDiscountPromotions/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CUserAccount_GetAvailableValveDiscountPromotions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message |
>
> **Message**: `CUserAccount_GetAvailableValveDiscountPromotions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `country_code` | string | 1 | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
>
> **Message**: `CUserAccount_GetAvailableValveDiscountPromotions_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `promotions` | array (object (`CUserAccount_GetAvailableValveDiscountPromotions_Response_ValveDiscountPromotionDetails`)) | 1 | A list of `CUserAccount_GetAvailableValveDiscountPromotions_Response_ValveDiscountPromotionDetails` objects |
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
