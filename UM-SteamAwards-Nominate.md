# GET /um/SteamAwards/Nominate/

Calls the `SteamAwards.Nominate` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/SteamAwards/Nominate/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CSteamAwards_Nominate_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_steamawards.proto) protobuf message |
>
> **Message**: `CSteamAwards_Nominate_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `category_id` | uint32 | 1 | `TODO` |
> | `nominated_id` | uint32 | 2 | `TODO` |
> | `source` | int32 | 3 | An enum value |

## Response
> ### 200 OK
>
> **Message**: `CSteamAwards_Nominate_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `nominations` | array (object (`CSteamAwardsNomination`)) | 1 | A list of `CSteamAwardsNomination` objects |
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
