# GET /um/ClientComm/GetAllClientLogonInfo/

Calls the `ClientComm.GetAllClientLogonInfo` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/GetAllClientLogonInfo/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CClientComm_GetAllClientLogonInfo_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message |
>
> **Message**: `CClientComm_GetAllClientLogonInfo_Request`
>
> The `CClientComm_GetAllClientLogonInfo_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CClientComm_GetAllClientLogonInfo_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `sessions` | array (object (`CClientComm_GetAllClientLogonInfo_Response_Session`)) | 1 | A list of `CClientComm_GetAllClientLogonInfo_Response_Session` objects |
> | `refetch_interval_sec` | uint32 | 2 | `TODO` |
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
