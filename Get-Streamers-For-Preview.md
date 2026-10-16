# GET /broadcast/ajaxgetstreamersforpreview

Returns the broadcasts shown in an embeddable store broadcast preview for a partner event. Returns an empty array when no broadcasts match the given preview accounts.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/broadcast/ajaxgetstreamersforpreview`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `eventid` | number | No | The 64-bit ID of the event |
> | `previewAccounts` | string | No | CSV of the 32-bit account IDs of the broadcasters to preview |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `filtered[]` | array | The preview broadcasts |
> | `filtered[].accountid` | number | The account ID |
> | `filtered[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `filtered[].title` | string | The title |
> | `filtered[].duration` | number | The duration (in seconds) |
> | `filtered[].viewer_count` | number | The number of viewers |
> | `filtered[].has_adult_content` | number | Whether it has adult content |
> | `filtered[].relay_broadcast_id` | string | The relay broadcast ID |
> | `filtered[].thumbnail_http_address` | string | URL of the thumbnail |
> | `filtered[].whitelist_rank` | number | The whitelist rank |
> | `filtered[].rowversion` | string | The row version |
> | `filtered[].default_selection_priority` | number | The default selection priority |
> | `filtered[].snr` | string | The Steam network request ID |
> | `filtered[].app_name` | string | The app name |
> | `filtered[].app_link` | string | The app URL |
> | `filtered[].app_capsule_image` | string | URL of the app capsule image |
> | `filtered[].popular` | boolean | Whether it is popular |
> | `filtered[].hub_popular` | boolean | Whether it is popular in the hub |
> | `filtered[].broadcaststeamid` | string | The 64-bit SteamID of the broadcaster |
> | `filtered[].store_title` | string | The store title |
> | `filtered[].left_panel` | string | The left panel (HTML) |
> | `filtered[].right_panel` | string | The right panel (HTML) |
> | `filtered[].broadcast_chat_visibility` | string | The broadcast chat visibility |
> | `broadcast_chat_visibility` | string | The broadcast chat visibility |
> | `total_count` | number | The total number of items |
> | `err_msg` | string | The error message |

> **Note**: The populated response shape above is inferred from the shared broadcast handler
> (`HandleHintLoadBroadcastResponse`, the same one used by `ajaxgetstreamersforpage`). Live probing
> returns `[]` (an empty array) when no preview broadcasts match — see the Example.

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetstreamersforpreview?previewAccounts=825837603
```
```json
[]
```
