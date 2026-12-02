# POST /um/ClientComm/LaunchClientApp/

Calls the `ClientComm.LaunchClientApp` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/LaunchClientApp/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientComm_LaunchClientApp_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message.
>
> **Message**: `CClientComm_LaunchClientApp_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_instanceid` | uint64 | 1 | `TODO` |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `query_params` | string | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CClientComm_LaunchClientApp_Response`
>
> The `CClientComm_LaunchClientApp_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
