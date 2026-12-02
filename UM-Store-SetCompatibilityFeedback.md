# POST /um/Store/SetCompatibilityFeedback/

Calls the `Store.SetCompatibilityFeedback` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/SetCompatibilityFeedback/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CSteamDeckCompatibility_SetFeedback_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message.
>
> **Message**: `CSteamDeckCompatibility_SetFeedback_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `feedback` | int32 | 2 | An enum value |
> | `feedback_details` | uint32 | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CSteamDeckCompatibility_SetFeedback_Response`
>
> The `CSteamDeckCompatibility_SetFeedback_Response` message has no fields.

## Example
`TODO`
