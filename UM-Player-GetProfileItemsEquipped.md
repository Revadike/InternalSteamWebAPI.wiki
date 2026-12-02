# GET /um/Player/GetProfileItemsEquipped/

Calls the `Player.GetProfileItemsEquipped` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetProfileItemsEquipped/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetProfileItemsEquipped_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetProfileItemsEquipped_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `language` | string | 2 | The language (e.g. `english`) |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetProfileItemsEquipped_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `profile_background` | object (`ProfileItem`) | 1 | A `ProfileItem` object |
> | `mini_profile_background` | object (`ProfileItem`) | 2 | A `ProfileItem` object |
> | `avatar_frame` | object (`ProfileItem`) | 3 | A `ProfileItem` object |
> | `animated_avatar` | object (`ProfileItem`) | 4 | A `ProfileItem` object |
> | `profile_modifier` | object (`ProfileItem`) | 5 | A `ProfileItem` object |
> | `steam_deck_keyboard_skin` | object (`ProfileItem`) | 6 | A `ProfileItem` object |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
`TODO`
