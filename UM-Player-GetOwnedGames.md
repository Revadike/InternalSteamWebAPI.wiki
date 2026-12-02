# GET /um/Player/GetOwnedGames/

Calls the `Player.GetOwnedGames` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetOwnedGames/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetOwnedGames_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetOwnedGames_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | uint64 | 1 | The 64-bit SteamID |
> | `include_appinfo` | bool | 2 | Whether to include app info |
> | `include_played_free_games` | bool | 3 | Whether to include played free games |
> | `appids_filter` | array (uint32) | 4 | `TODO` |
> | `include_free_sub` | bool | 5 | Whether to include free subscriptions |
> | `skip_unvetted_apps` | bool | 6 | Whether to skip unvetted apps |
> | `language` | string | 7 | The language (e.g. `english`) |
> | `include_extended_appinfo` | bool | 8 | Whether to include extended app info |
> | `include_family_licenses` | bool | 9 | Whether to include family-shared licenses |
> | `include_all_free_games` | bool | 10 | Whether to include all free games |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetOwnedGames_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `game_count` | uint32 | 1 | `TODO` |
> | `games` | array (object (`CPlayer_GetOwnedGames_Response_Game`)) | 2 | A list of `CPlayer_GetOwnedGames_Response_Game` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
GET https://store.steampowered.com/um/Player/GetOwnedGames/?input_protobuf_encoded=CJLKt6eQgICIARAB
```
```json
{
    "steamid": "76561198042965266",
    "include_appinfo": true
}
```
`X-eresult: 1`
```json
{
    "game_count": 17358,
    "games": [
        {
            "appid": 10,
            "name": "Counter-Strike",
            "playtime_forever": 0,
            "img_icon_url": "6b0312cda02f5f777efa2f3318c307ff9acafbb5",
            "playtime_windows_forever": 0,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "rtime_last_played": 0,
            "content_descriptorids": [
                2,
                5
            ],
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0
        },
        {
            "appid": 20,
            "name": "Team Fortress Classic",
            "playtime_forever": 0,
            "img_icon_url": "38ea7ebe3c1abbbbf4eabdbef174c41a972102b9",
            "playtime_windows_forever": 0,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "rtime_last_played": 0,
            "content_descriptorids": [
                2,
                5
            ],
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0
        },
        {
            "appid": 30,
            "name": "Day of Defeat",
            "playtime_forever": 0,
            "img_icon_url": "aadc0ce51ff6ba2042d633f8ec033b0de62091d0",
            "playtime_windows_forever": 0,
            "playtime_mac_forever": 0,
            "playtime_linux_forever": 0,
            "rtime_last_played": 0,
            "content_descriptorids": [
                2,
                5
            ],
            "playtime_disconnected": 0,
            "playtime_deck_forever": 0
        },
        "..."
    ]
}
```
