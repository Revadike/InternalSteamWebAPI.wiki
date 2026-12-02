# POST /um/AccountCart/DeleteCart/

Calls the `AccountCart.DeleteCart` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/AccountCart/DeleteCart/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CAccountCart_DeleteCart_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_accountcart.proto) protobuf message.
>
> **Message**: `CAccountCart_DeleteCart_Request`
>
> The `CAccountCart_DeleteCart_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CAccountCart_DeleteCart_Response`
>
> The `CAccountCart_DeleteCart_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
