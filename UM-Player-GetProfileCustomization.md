# GET /um/Player/GetProfileCustomization/

Calls the `Player.GetProfileCustomization` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetProfileCustomization/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetProfileCustomization_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetProfileCustomization_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | fixed64 | 1 | The 64-bit SteamID |
> | `include_inactive_customizations` | bool | 2 | `TODO` |
> | `include_purchased_customizations` | bool | 3 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CPlayer_GetProfileCustomization_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `customizations` | array (object (`ProfileCustomization`)) | 1 | A list of `ProfileCustomization` objects |
> | `slots_available` | uint32 | 2 | `TODO` |
> | `profile_theme` | object (`ProfileTheme`) | 3 | A `ProfileTheme` object |
> | `purchased_customizations` | array (object (`CPlayer_GetProfileCustomization_Response_PurchasedCustomization`)) | 4 | A list of `CPlayer_GetProfileCustomization_Response_PurchasedCustomization` objects |
> | `profile_preferences` | object (`ProfilePreferences`) | 5 | A `ProfilePreferences` object |

## Example
`TODO`
