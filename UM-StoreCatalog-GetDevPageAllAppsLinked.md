# POST /um/StoreCatalog/GetDevPageAllAppsLinked/

Calls the `StoreCatalog.GetDevPageAllAppsLinked` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreCatalog/GetDevPageAllAppsLinked/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CStoreCatalog_GetDevPageAllAppsLinked_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storecatalog.proto) protobuf message.
>
> **Message**: `CStoreCatalog_GetDevPageAllAppsLinked_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `clan_account_ids` | array (uint32) | 1 | `TODO` |
> | `ignore_dlc` | bool | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStoreCatalog_GetDevPageAllAppsLinked_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `results` | array (object (`CDeveloperPageToApps`)) | 1 | The results |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
