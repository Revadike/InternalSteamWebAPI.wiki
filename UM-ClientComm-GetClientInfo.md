# GET /um/ClientComm/GetClientInfo/

Calls the `ClientComm.GetClientInfo` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/ClientComm/GetClientInfo/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CClientComm_GetClientInfo_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clientcomm.proto) protobuf message |
>
> **Message**: `CClientComm_GetClientInfo_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_instanceid` | uint64 | 1 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CClientComm_GetClientInfo_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `client_info` | object (`CClientComm_ClientData`) | 1 | A `CClientComm_ClientData` object |

## Example
`TODO`
