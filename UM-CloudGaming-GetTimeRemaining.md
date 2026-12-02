# GET /um/CloudGaming/GetTimeRemaining/

Calls the `CloudGaming.GetTimeRemaining` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/CloudGaming/GetTimeRemaining/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CCloudGaming_GetTimeRemaining_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_cloudgaming.proto) protobuf message |
>
> **Message**: `CCloudGaming_GetTimeRemaining_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `platform` | string | 1 | `TODO` |
> | `appid_list` | array (uint32) | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CCloudGaming_GetTimeRemaining_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `entries` | array (object (`CCloudGaming_TimeRemaining`)) | 2 | A list of `CCloudGaming_TimeRemaining` objects |

## Example
`TODO`
