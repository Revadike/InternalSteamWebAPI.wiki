# POST /um/Playtest/UpdateInvites/

Calls the `Playtest.UpdateInvites` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Playtest/UpdateInvites/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CPlaytest_UpdateInvites_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_playtest.proto) protobuf message.
>
> **Message**: `CPlaytest_UpdateInvites_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invite_ids` | array (uint64) | 1 | A list of invite IDs |
> | `status` | int32 | 2 | The status |

## Response
> ### 200 OK
>
> **Message**: `CPlaytest_UpdateInvites_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `invites_updated` | uint32 | 1 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
