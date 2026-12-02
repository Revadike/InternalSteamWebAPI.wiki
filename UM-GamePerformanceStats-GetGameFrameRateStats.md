# GET /um/GamePerformanceStats/GetGameFrameRateStats/

Calls the `GamePerformanceStats.GetGameFrameRateStats` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/GamePerformanceStats/GetGameFrameRateStats/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CGamePerformanceStats_GetGameFrameRateStats_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_gameperformancestats.proto) protobuf message |
>
> **Message**: `CGamePerformanceStats_GetGameFrameRateStats_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> **Message**: `CGamePerformanceStats_GetGameFrameRateStats_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `frame_rates` | array (object (`CGamePerformanceStats_GetGameFrameRateStats_Response_FrameRate`)) | 1 | A list of `CGamePerformanceStats_GetGameFrameRateStats_Response_FrameRate` objects |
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
