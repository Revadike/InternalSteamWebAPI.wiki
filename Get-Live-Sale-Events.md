# GET /saleaction/ajaxgetlivesaleevents

Returns the events that are currently live on sale pages, as used by "live now" sections on sale and event pages.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetlivesaleevents`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code |
> | `l` | string | No | Language |
> | `start_time` | number | No | Unix timestamp of the earliest event start |
> | `end_time` | number | No | Unix timestamp of the latest event end |
> | `count` | number | No | The number of events to return. The same list was returned regardless of this value in observed requests |
> | `show_recent_first` | boolean | No | Whether recent events are sorted first |
> | `tags` | string | No | CSV of event tag IDs |
> | `tabuniqueid` | number | No | The unique identifier of the sale page tab |
> | `tabfilter` | string | No | The filter configured for the sale page tab |
> | `sectionid` | number | No | The unique identifier of the sale page section |
> | `sectionfilter` | string | No | The filter configured for the sale page section |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `recent_events[]` | array | The live events |
> | `recent_events[].clan_steamid` | string | The 64-bit SteamID of the group hosting the event |
> | `recent_events[].gid` | string | The 64-bit ID of the event |
> | `recent_events[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the event (0 when the event is not tied to an app) |
> | `recent_events[].nLastModifiedTime` | number | Unix timestamp when the event was last modified |
> | `partnerevents[]` | array | Full partner event data; only present when the response includes it. The object shape was not observed |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetlivesaleevents?cc=US&l=english&count=5
```
```json
{
    "success": 1,
    "recent_events": [
        {
            "clan_steamid": "103582791462938269",
            "gid": "710025644106317998",
            "appid": 0,
            "nLastModifiedTime": 1793466060
        },
        {
            "clan_steamid": "103582791475998148",
            "gid": "675133527946166383",
            "appid": 0,
            "nLastModifiedTime": 1793441134
        },
        {
            "clan_steamid": "103582791472101005",
            "gid": "677384695610082535",
            "appid": 0,
            "nLastModifiedTime": 1793322059
        },
        {
            "clan_steamid": "103582791470167024",
            "gid": "699902693745886547",
            "appid": 0,
            "nLastModifiedTime": 1793298080
        },
        {
            "clan_steamid": "103582791475731407",
            "gid": "679630785292012436",
            "appid": 0,
            "nLastModifiedTime": 1793293236
        },
        {
            "clan_steamid": "103582791437085518",
            "gid": "704406925525124440",
            "appid": 0,
            "nLastModifiedTime": 1793293237
        },
        {
            "clan_steamid": "103582791475783263",
            "gid": "686393795070132231",
            "appid": 0,
            "nLastModifiedTime": 1793210576
        },
        {
            "clan_steamid": "103582791475787414",
            "gid": "714536220261090625",
            "appid": 0,
            "nLastModifiedTime": 1793461348
        },
        {
            "clan_steamid": "103582791467341254",
            "gid": "697652884114767885",
            "appid": 0,
            "nLastModifiedTime": 1793185358
        },
        {
            "clan_steamid": "103582791432723615",
            "gid": "714535585202569232",
            "appid": 0,
            "nLastModifiedTime": 1793048221
        },
        {
            "clan_steamid": "103582791439675067",
            "gid": "684137556498973575",
            "appid": 0,
            "nLastModifiedTime": 1793034040
        },
        {
            "clan_steamid": "103582791473800854",
            "gid": "690897394695405590",
            "appid": 0,
            "nLastModifiedTime": 1793320990
        },
        {
            "clan_steamid": "103582791475670825",
            "gid": "667242081733836841",
            "appid": 0,
            "nLastModifiedTime": 1793008890
        },
        {
            "clan_steamid": "103582791474324096",
            "gid": "670629928317749006",
            "appid": 0,
            "nLastModifiedTime": 1792771350
        },
        {
            "clan_steamid": "103582791465322904",
            "gid": "687519061335081016",
            "appid": 0,
            "nLastModifiedTime": 1792781046
        },
        {
            "clan_steamid": "103582791475787966",
            "gid": "692018855848969111",
            "appid": 0,
            "nLastModifiedTime": 1792096347
        },
        {
            "clan_steamid": "103582791474230347",
            "gid": "708899744197378516",
            "appid": 0,
            "nLastModifiedTime": 1792740810
        },
        {
            "clan_steamid": "103582791438557519",
            "gid": "671753291385798984",
            "appid": 0,
            "nLastModifiedTime": 1792688447
        },
        {
            "clan_steamid": "103582791429633801",
            "gid": "698766010868565786",
            "appid": 0,
            "nLastModifiedTime": 1792688447
        },
        {
            "clan_steamid": "103582791466789905",
            "gid": "716788653799506615",
            "appid": 0,
            "nLastModifiedTime": 1792637419
        },
        {
            "clan_steamid": "103582791475338261",
            "gid": "699901423506162991",
            "appid": 0,
            "nLastModifiedTime": 1792716086
        },
        {
            "clan_steamid": "103582791462462930",
            "gid": "704406293371161392",
            "appid": 0,
            "nLastModifiedTime": 1792429244
        },
        {
            "clan_steamid": "103582791468742342",
            "gid": "699893179027030431",
            "appid": 0,
            "nLastModifiedTime": 1792407517
        },
        {
            "clan_steamid": "103582791475224476",
            "gid": "680761125088790197",
            "appid": 0,
            "nLastModifiedTime": 1790080086
        }
    ]
}
```
