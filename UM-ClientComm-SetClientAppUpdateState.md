# POST /um/ClientComm/SetClientAppUpdateState/

Calls the `ClientComm.SetClientAppUpdateState` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/SetClientAppUpdateState/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientComm_SetClientAppUpdateState_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message.
>
> **Message**: `CClientComm_SetClientAppUpdateState_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `action` | uint32 | 2 | `TODO` |
> | `client_instanceid` | uint64 | 3 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CClientComm_SetClientAppUpdateState_Response`
>
> The `CClientComm_SetClientAppUpdateState_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
