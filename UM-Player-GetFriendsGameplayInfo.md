# GET /um/Player/GetFriendsGameplayInfo/

Calls the `Player.GetFriendsGameplayInfo` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetFriendsGameplayInfo/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetFriendsGameplayInfo_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetFriendsGameplayInfo_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | uint32 | 1 | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `include_family_licenses` | bool | 2 | Whether to include family-shared licenses |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetFriendsGameplayInfo_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `your_info` | object (`CPlayer_GetFriendsGameplayInfo_Response_OwnGameplayInfo`) | 1 | A `CPlayer_GetFriendsGameplayInfo_Response_OwnGameplayInfo` object |
> | `in_game` | array (object (`CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo`)) | 2 | A list of `CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo` objects |
> | `played_recently` | array (object (`CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo`)) | 3 | A list of `CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo` objects |
> | `played_ever` | array (object (`CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo`)) | 4 | A list of `CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo` objects |
> | `owns` | array (object (`CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo`)) | 5 | A list of `CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo` objects |
> | `in_wishlist` | array (object (`CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo`)) | 6 | A list of `CPlayer_GetFriendsGameplayInfo_Response_FriendsGameplayInfo` objects |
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
`TODO`
