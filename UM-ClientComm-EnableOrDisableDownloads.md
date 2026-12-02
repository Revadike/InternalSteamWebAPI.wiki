# POST /um/ClientComm/EnableOrDisableDownloads/

Calls the `ClientComm.EnableOrDisableDownloads` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/EnableOrDisableDownloads/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClientComm_EnableOrDisableDownloads_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message.
>
> **Message**: `CClientComm_EnableOrDisableDownloads_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_instanceid` | uint64 | 1 | `TODO` |
> | `enable` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CClientComm_EnableOrDisableDownloads_Response`
>
> The `CClientComm_EnableOrDisableDownloads_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
