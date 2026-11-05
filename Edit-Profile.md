# POST /profiles/:steamid/edit

Saves the profile's name, summary, location and custom URL.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/edit`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | number | The 64-bit SteamID of the logged-in user |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `type` | string | No | The form being submitted, `profileSave` for the profile settings; the settings are also saved when it is omitted |
> | `personaName` | string | Yes | The profile name, 2 to 32 characters |
> | `real_name` | string | No | The real name |
> | `summary` | string | No | The profile summary (BBCode) |
> | `country` | string | No | The country code of the profile's location (e.g. `US`) |
> | `state` | string | No | The state code of the profile's location |
> | `city` | string | No | The city code of the profile's location |
> | `customURL` | string | No | The vanity URL of the profile |
> | `weblink_1_title` | string | No | The title of the profile's first link |
> | `weblink_1_url` | string | No | The URL of the profile's first link |
> | `weblink_2_title` | string | No | The title of the profile's second link |
> | `weblink_2_url` | string | No | The URL of the profile's second link |
> | `weblink_3_title` | string | No | The title of the profile's third link |
> | `weblink_3_url` | string | No | The URL of the profile's third link |
> | `primary_group_steamid` | string | No | The 64-bit SteamID of the profile's primary group |
> | `json` | number | No | Has no effect; the response is JSON in every case |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1`) or rejected (`2`) |
> | `errmsg` | string | The error message, which may contain HTML; empty when the request was successful |

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/edit { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", type: "profileSave", personaName: "ՏteamKey.Trade", real_name: "", summary: "You can find me in the group chat of the [url=https://steamcommunity.com/groups/SteamKeyTrade]SteamKeyTrade Steam Group[/url], notifying you about your trades!", country: "", state: "", city: "", customURL: "steamkeytrade", weblink_1_title: "", weblink_1_url: "", weblink_2_title: "", weblink_2_url: "", weblink_3_title: "", weblink_3_url: "", json: 1 }
```
```json
{
    "success": 1,
    "errmsg": ""
}
```
