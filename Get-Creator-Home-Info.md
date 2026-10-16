# GET /curator/:clanid/ajaxgetcreatorhomeinfo

Returns information about a Steam creator home (a curator, developer, publisher or franchise): name, avatar, tag line, follower count, vanity URL, web link, linked event, curator lists and — when requested — the AppIDs associated with the creator.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/ajaxgetcreatorhomeinfo`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `get_appids` | boolean | No | When `true`, includes the `appids` array in the response |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `creator_clan_id` | number | The 32-bit account ID of the group |
> | `name` | string | The name |
> | `avatar_url_full_size` | string | URL of the avatar (full size) |
> | `tag_line_localized` | string | The tag line (localized) |
> | `hidden` | boolean | Whether the creator home is hidden |
> | `followers` | number | The number of followers |
> | `clan_account_flags` | string | The group account flags (bitmask) |
> | `vanity` | string | The vanity URL string of the creator (omitted when unset) |
> | `weblink` | object | The web link of the creator home (omitted when unset) |
> | `weblink.url` | string | The URL |
> | `weblink.title` | string | The title |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) associated with the creator (included when `get_appids=1`) |
> | `linked_event` | string | The 64-bit ID of the linked event (`null` when none) |
> | `list_info` | object | The creator's curator lists, keyed by list ID |
> | `list_info.:listid` | object | One curator list |
> | `list_info.:listid.order` | string | The list order (enum (`random`/`specified`), or `null`) |
> | `list_info.:listid.hidetitledesc` | boolean | Whether the list title and description are hidden (or `null`) |

## Example
```
GET https://store.steampowered.com/curator/4/ajaxgetcreatorhomeinfo?get_appids=1&l=english
```
```json
{
    "success": 1,
    "creator_clan_id": 4,
    "name": "Valve",
    "avatar_url_full_size": "https://avatars.fastly.steamstatic.com/7ba781b5f0b8a99d4cc0b0b0dcaa22df73db7db2_full.jpg",
    "tag_line_localized": "Valve's debut title, Half-Life, was released in 1998. Since then, we've released dozens of titles that changed the world (and one that didn't). Today, millions of people play our games every day.",
    "hidden": false,
    "followers": 1032763,
    "clan_account_flags": "10",
    "vanity": "valve",
    "weblink": {
        "url": "https://www.valvesoftware.com/",
        "title": "Website"
    },
    "appids": [
        130,
        30,
        50,
        300,
        340,
        440,
        1840,
        353380,
        450390,
        320,
        400,
        500,
        570,
        411180,
        20,
        40,
        60,
        220,
        360,
        380,
        323130,
        323180,
        353370,
        620,
        630,
        323120,
        323140,
        323150,
        80,
        240,
        280,
        420,
        550,
        245550,
        534600,
        629330,
        322070,
        323160,
        10,
        70,
        730,
        323170,
        539730,
        583950,
        652720,
        1059530,
        1059550,
        1059570,
        868020,
        887260,
        1046930,
        1241930,
        1244060,
        1244070,
        546560,
        1269260,
        1310460,
        1434240,
        1456090,
        1615160,
        1615180,
        1660740,
        1669410,
        1675200,
        1902490,
        1634050,
        1778370,
        1422450,
        2678630,
        4165870,
        4165890,
        4165910,
        4465480
    ],
    "linked_event": "592913666340290785",
    "list_info": {
        "7": {
            "order": "random",
            "hidetitledesc": false
        },
        "8": {
            "order": "specified",
            "hidetitledesc": false
        },
        "9": {
            "order": "specified",
            "hidetitledesc": false
        },
        "10": {
            "order": null,
            "hidetitledesc": null
        },
        "60": {
            "order": null,
            "hidetitledesc": null
        },
        "31025": {
            "order": null,
            "hidetitledesc": null
        },
        "31039": {
            "order": null,
            "hidetitledesc": null
        },
        "32971": {
            "order": "specified",
            "hidetitledesc": false
        },
        "33125": {
            "order": null,
            "hidetitledesc": null
        },
        "34751": {
            "order": null,
            "hidetitledesc": null
        },
        "34752": {
            "order": null,
            "hidetitledesc": null
        },
        "37433": {
            "order": "specified",
            "hidetitledesc": true
        },
        "37465": {
            "order": "specified",
            "hidetitledesc": null
        },
        "37733": {
            "order": "random",
            "hidetitledesc": false
        },
        "48358": {
            "order": "specified",
            "hidetitledesc": false
        },
        "48359": {
            "order": "specified",
            "hidetitledesc": false
        },
        "48511": {
            "order": "random",
            "hidetitledesc": false
        },
        "": {
            "order": "specified",
            "hidetitledesc": null
        }
    }
}
```
