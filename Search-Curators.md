# GET /curator/0/ajaxsearchcurators

Searches Steam Curators by name.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/0/ajaxsearchcurators`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `term` | string | Yes | The search query |
> | `require_creator` | number | No | Whether to limit results to Creator Home curators (`1`) instead of all curators (`0`) |
> | `cc` | string | No | Country code |
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `curators[]` | array | The matching curators |
> | `curators[].success` | number | Whether the request was successful |
> | `curators[].creator_clan_id` | number | The 32-bit account ID of the group |
> | `curators[].name` | string | The name |
> | `curators[].avatar_url_full_size` | string | URL of the full-size avatar |
> | `curators[].tag_line_localized` | string | The localized tag line |
> | `curators[].hidden` | boolean | Whether the curator is hidden |
> | `curators[].followers` | number | The number of followers |
> | `curators[].clan_account_flags` | string | The account flags of the group |
> | `curators[].vanity` | string | The vanity URL of the group |
> | `curators[].weblink` | object | The external website of the group |
> | `curators[].weblink.url` | string | URL of the website |
> | `curators[].weblink.title` | string | Title of the website |
> | `curators[].linked_event` | string | The 64-bit ID of the linked event |
> | `curators[].list_info` | object | The lists of the group, keyed by list ID |
> | `curators[].list_info.:listid.order` | string | The order of the list (`random` or `specified`) |
> | `curators[].list_info.:listid.hidetitledesc` | boolean | Whether the title and description of the list are hidden |

## Example
```
GET https://store.steampowered.com/curator/0/ajaxsearchcurators?term=steam&require_creator=0&cc=US&l=english&origin=https%3A%2F%2Fstore.steampowered.com
```
```json
{
    "curators": [
        {
            "success": 1,
            "creator_clan_id": 45479024,
            "name": "Steam Hardware",
            "avatar_url_full_size": "https://avatars.akamai.steamstatic.com/2f38b9c211a1eb565b90d821a2b463dbaa2c31c9_full.jpg",
            "tag_line_localized": "",
            "hidden": false,
            "followers": 659920,
            "clan_account_flags": "10",
            "linked_event": null,
            "list_info": []
        },
        {
            "success": 1,
            "creator_clan_id": 4777282,
            "name": "SteamDB",
            "avatar_url_full_size": "https://avatars.akamai.steamstatic.com/17f0a168bf8ad6acc98f69dcd0a1c28aea95b726_full.jpg",
            "tag_line_localized": "We post informational reviews with concurrent player peaks when it reaches high enough.\n-----\nGame developers: we can track your app and file list changes on steamdb.info by having access to your games.",
            "hidden": false,
            "followers": 54368,
            "clan_account_flags": "15",
            "vanity": "steamdb",
            "weblink": {
                "url": "https://steamdb.info/",
                "title": "SteamDB"
            },
            "linked_event": null,
            "list_info": {
                "74051": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "78428": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "95989": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "109853": {
                    "order": "random",
                    "hidetitledesc": false
                }
            }
        },
        {
            "success": 1,
            "creator_clan_id": 29772,
            "name": "Russian Steam Community",
            "avatar_url_full_size": "https://avatars.akamai.steamstatic.com/7260873cf086432513b4c92a89f47b83c884e0c2_full.jpg",
            "tag_line_localized": "Games made and reviewed by members of the Russian Steam Community, also Russian games and games from developers of ex-USSR countries.",
            "hidden": false,
            "followers": 33126,
            "clan_account_flags": "10",
            "vanity": "RU",
            "weblink": {
                "url": "https://steamcommunity.com/groups/ru_steam/",
                "title": "steamcommunity.com/groups/ru_steam"
            },
            "linked_event": "0",
            "list_info": {
                "324": {
                    "order": "specified",
                    "hidetitledesc": false
                },
                "332": {
                    "order": "specified",
                    "hidetitledesc": false
                },
                "356": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61259": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61260": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61324": {
                    "order": "specified",
                    "hidetitledesc": false
                },
                "61325": {
                    "order": "specified",
                    "hidetitledesc": false
                },
                "61668": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61669": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61670": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "61671": {
                    "order": "random",
                    "hidetitledesc": false
                },
                "": {
                    "order": null,
                    "hidetitledesc": null
                }
            }
        }
    ]
}
```
