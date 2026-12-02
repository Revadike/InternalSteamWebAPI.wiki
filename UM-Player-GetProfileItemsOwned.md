# GET /um/Player/GetProfileItemsOwned/

Calls the `Player.GetProfileItemsOwned` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetProfileItemsOwned/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetProfileItemsOwned_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetProfileItemsOwned_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | string | 1 | The language (e.g. `english`) |
> | `filters` | array (int32) | 2 | The filters |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetProfileItemsOwned_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `profile_backgrounds` | array (object (`ProfileItem`)) | 1 | A list of `ProfileItem` objects |
> | `mini_profile_backgrounds` | array (object (`ProfileItem`)) | 2 | A list of `ProfileItem` objects |
> | `avatar_frames` | array (object (`ProfileItem`)) | 3 | A list of `ProfileItem` objects |
> | `animated_avatars` | array (object (`ProfileItem`)) | 4 | A list of `ProfileItem` objects |
> | `profile_modifiers` | array (object (`ProfileItem`)) | 5 | A list of `ProfileItem` objects |
> | `steam_deck_keyboard_skins` | array (object (`ProfileItem`)) | 6 | A list of `ProfileItem` objects |
> | `steam_deck_startup_movies` | array (object (`ProfileItem`)) | 7 | A list of `ProfileItem` objects |

## Example
`TODO`
