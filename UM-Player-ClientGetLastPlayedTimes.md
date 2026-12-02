# GET /um/Player/ClientGetLastPlayedTimes/

Calls the `Player.ClientGetLastPlayedTimes` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/ClientGetLastPlayedTimes/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetLastPlayedTimes_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetLastPlayedTimes_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `min_last_played` | uint32 | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetLastPlayedTimes_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `games` | array (object (`CPlayer_GetLastPlayedTimes_Response_Game`)) | 1 | A list of `CPlayer_GetLastPlayedTimes_Response_Game` objects |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/Player/ClientGetLastPlayedTimes/?input_protobuf_encoded=CJrT4NQG
```
```json
{
    "min_last_played": 1788357018
}
```
`X-eresult: 1`
```json
{
    "games": [
        {
            "appid": 221100,
            "last_playtime": 1794584478,
            "playtime_2weeks": 0,
            "playtime_forever": 411,
            "first_playtime": 1794423303,
            "playtime_windows_forever": 411,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "first_windows_playtime": 1794423303,
            "first_mac_playtime": 0,
            "first_linux_playtime": 0,
            "last_windows_playtime": 1794584478,
            "last_mac_playtime": 0,
            "last_linux_playtime": 0,
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0,
            "first_deck_playtime": 0,
            "last_deck_playtime": 0
        },
        {
            "appid": 250820,
            "last_playtime": 1790265895,
            "playtime_2weeks": 0,
            "playtime_forever": 75534,
            "first_playtime": 1390421411,
            "playtime_windows_forever": 13386,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "first_windows_playtime": 1575584975,
            "first_mac_playtime": 0,
            "first_linux_playtime": 0,
            "last_windows_playtime": 1790265895,
            "last_mac_playtime": 0,
            "last_linux_playtime": 0,
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0,
            "first_deck_playtime": 0,
            "last_deck_playtime": 0
        },
        {
            "appid": 250900,
            "last_playtime": 1793122107,
            "playtime_2weeks": 0,
            "playtime_forever": 388,
            "first_playtime": 1782919145,
            "playtime_windows_forever": 388,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "first_windows_playtime": 1782919145,
            "first_mac_playtime": 0,
            "first_linux_playtime": 0,
            "last_windows_playtime": 1793122107,
            "last_mac_playtime": 0,
            "last_linux_playtime": 0,
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0,
            "first_deck_playtime": 0,
            "last_deck_playtime": 0
        },
        "..."
    ]
}
```
