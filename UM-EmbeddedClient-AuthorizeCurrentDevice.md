# POST /um/EmbeddedClient/AuthorizeCurrentDevice/

Calls the `EmbeddedClient.AuthorizeCurrentDevice` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/EmbeddedClient/AuthorizeCurrentDevice/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CEmbeddedClient_AuthorizeCurrentDevice_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_embedded.proto) protobuf message.
>
> **Message**: `CEmbeddedClient_AuthorizeCurrentDevice_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `appid` | uint32 | 2 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `device_info` | string | 3 | `TODO` |
> | `deviceid` | uint32 | 4 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CEmbeddedClient_AuthorizeDevice_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `result` | uint32 | 1 | `TODO` |
> | `token` | object (`CEmbeddedClient_Token`) | 2 | A `CEmbeddedClient_Token` object |

## Example
`TODO`
