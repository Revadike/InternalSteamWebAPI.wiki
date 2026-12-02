# GET /um/Player/GetPurchasedAndUpgradedProfileCustomizations/

Calls the `Player.GetPurchasedAndUpgradedProfileCustomizations` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetPurchasedAndUpgradedProfileCustomizations/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `purchased_customizations` | array (object (`CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Response_PurchasedCustomization`)) | 1 | A list of `CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Response_PurchasedCustomization` objects |
> | `upgraded_customizations` | array (object (`CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Response_UpgradedCustomization`)) | 2 | A list of `CPlayer_GetPurchasedAndUpgradedProfileCustomizations_Response_UpgradedCustomization` objects |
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
