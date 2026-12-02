# POST /um/TwoFactor/QueryTime/

Calls the `TwoFactor.QueryTime` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/TwoFactor/QueryTime/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CTwoFactor_Time_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_twofactor.proto) protobuf message.
>
> **Message**: `CTwoFactor_Time_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sender_time` | uint64 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CTwoFactor_Time_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `server_time` | uint64 | 1 | `TODO` |
> | `skew_tolerance_seconds` | uint64 | 2 | `TODO` |
> | `large_time_jink` | uint64 | 3 | `TODO` |
> | `probe_frequency_seconds` | uint32 | 4 | `TODO` |
> | `adjusted_time_probe_frequency_seconds` | uint32 | 5 | `TODO` |
> | `hint_probe_frequency_seconds` | uint32 | 6 | `TODO` |
> | `sync_timeout` | uint32 | 7 | `TODO` |
> | `try_again_seconds` | uint32 | 8 | `TODO` |
> | `max_attempts` | uint32 | 9 | `TODO` |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/TwoFactor/QueryTime/
Content-Type: application/octet-stream


```
`X-eresult: 1`
```json
{
    "server_time": "1796246466",
    "skew_tolerance_seconds": "60",
    "large_time_jink": "86400",
    "probe_frequency_seconds": 3600,
    "adjusted_time_probe_frequency_seconds": 300,
    "hint_probe_frequency_seconds": 60,
    "sync_timeout": 60,
    "try_again_seconds": 900,
    "max_attempts": 3
}
```
