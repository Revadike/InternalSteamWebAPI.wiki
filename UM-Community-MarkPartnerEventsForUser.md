# POST /um/Community/MarkPartnerEventsForUser/

Calls the `Community.MarkPartnerEventsForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Community/MarkPartnerEventsForUser/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CCommunity_MarkPartnerEventsForUser_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_community.proto) protobuf message.
>
> **Message**: `CCommunity_MarkPartnerEventsForUser_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `markings` | array (object (`CCommunity_MarkPartnerEventsForUser_Request_PartnerEventMarking`)) | 1 | A list of `CCommunity_MarkPartnerEventsForUser_Request_PartnerEventMarking` objects |

## Response
> ### 200 OK
>
> **Message**: `CCommunity_MarkPartnerEventsForUser_Response`
>
> The `CCommunity_MarkPartnerEventsForUser_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
