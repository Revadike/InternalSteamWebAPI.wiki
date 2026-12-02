# POST /um/Clan/GetPartnerEventSummaries/

Calls the `Clan.GetPartnerEventSummaries` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Clan/GetPartnerEventSummaries/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CClan_GetPartnerEventSummaries_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_clan.proto) protobuf message.
>
> **Message**: `CClan_GetPartnerEventSummaries_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `events` | array (object (`CClan_GetPartnerEventSummaries_Request_Event`)) | 2 | A list of `CClan_GetPartnerEventSummaries_Request_Event` objects |
> | `language` | uint32 | 3 | The language (e.g. `english`) |

## Response
> ### 200 OK
>
> **Message**: `CClan_GetPartnerEventSummaries_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `summaries` | array (object (`CPartnerEventSummary`)) | 1 | A list of `CPartnerEventSummary` objects |
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
