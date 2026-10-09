# GET /search/suggest

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/search/suggest`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `realm` | string | No | `TODO` |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |
> | `f` | string | No | `TODO` |
> | `term` | string | Yes | The search term |
> | `require_type` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]id` | string | The unique identifier |
> | `[]type` | string | The type |
> | `[]name` | string | The name |
> | `[]price` | string | The price |
> | `[]img` | string | URL of the image |

## Example
```
GET https://store.steampowered.com/search/suggest?cc=US&l=english&realm=1&origin=https:%2F%2Fstore.steampowered.com&f=jsonfull&term=tf2&require_type=game,software
```
```json
[
    {
        "id": "440",
        "type": "game",
        "name": "Team Fortress 2",
        "price": "Free To Play",
        "img": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/440/capsule_sm_120.jpg?t=1757348372",
        "small_cap": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/440/capsule_231x87.jpg?t=1757348372"
    },
    {
        "id": "4158610",
        "type": "game",
        "name": "TFC2: The Fertile Crescent 2 - Collapse of The Bronze Age",
        "price": "$17.99",
        "img": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4158610/9d978abe58269820c7f4d7eb7ba4106580b961f1/capsule_sm_120.jpg?t=1790696091",
        "small_cap": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4158610/9d978abe58269820c7f4d7eb7ba4106580b961f1/capsule_231x87.jpg?t=1790696091"
    }
]
```