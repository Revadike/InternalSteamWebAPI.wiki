# POST /um/AccountPrivateApps/ToggleAppPrivacy/

Calls the `AccountPrivateApps.ToggleAppPrivacy` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountPrivateApps/ToggleAppPrivacy/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountPrivateApps_ToggleAppPrivacy_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountprivateapps.proto) protobuf message.
>
> **Message**: `CAccountPrivateApps_ToggleAppPrivacy_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | array (int32) | 1 | A list of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `private` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CAccountPrivateApps_ToggleAppPrivacy_Response`
>
> The `CAccountPrivateApps_ToggleAppPrivacy_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
