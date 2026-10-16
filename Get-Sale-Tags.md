# GET /saleaction/ajaxgetsaletags

Returns the sale tag filter groups (tag categories) used by the store's sale pages.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetsaletags`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The sale tag filter groups |
> | `[]id` | string | The identifier of the tag filter group (e.g. `fps`) |
> | `[]name` | string | The name |
> | `[]colors[]` | array | Hex color values used for the tag filter |
> | `[]url` | string | URL of the tag page for the filter |
> | `[]square` | string | The square icon URL for the tag filter (observed empty) |
> | `[]tagids[]` | array | Array of Steam tag IDs |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetsaletags?cc=US&l=english
```
```json
[
    {
        "id": "fps",
        "name": "FIRST PERSON SHOOTERS",
        "colors": [
            "#96436a",
            "#e0744a"
        ],
        "url": "https://store.steampowered.com/tags/en/FPS/",
        "square": "",
        "tagids": [
            1663
        ]
    },
    {
        "id": "turnbased",
        "name": "TURN- BASED GAMES",
        "colors": [
            "#372c5c",
            "#8176ac",
            "#9a83b4"
        ],
        "url": "https://store.steampowered.com/tags/en/Turn-Based/",
        "square": "",
        "tagids": [
            1677,
            1741,
            14139,
            4325
        ]
    },
    {
        "id": "management",
        "name": "MANAGEMENT GAMES",
        "colors": [
            "#3a422f",
            "#6f7844",
            "#e4e564"
        ],
        "url": "https://store.steampowered.com/tags/en/Management/",
        "square": "",
        "tagids": [
            12472
        ]
    },
    {
        "id": "thirdperson",
        "name": "THIRD PERSON SHOOTERS",
        "colors": [
            "#353d8b",
            "#5b66a5",
            "#8186ba"
        ],
        "url": "https://store.steampowered.com/tags/en/Third-Person%20Shooter/",
        "square": "",
        "tagids": [
            3814
        ]
    },
    {
        "id": "sports",
        "name": "SPORTS GAMES",
        "colors": [
            "#78445e",
            "#4f3f59",
            "#1d354c"
        ],
        "url": "https://store.steampowered.com/tags/en/Sports/",
        "square": "",
        "tagids": [
            701
        ]
    },
    {
        "id": "rpg",
        "name": "ROLE- PLAYING GAMES",
        "colors": [
            "#466541",
            "#8bafa7"
        ],
        "url": "https://store.steampowered.com/tags/en/RPG/",
        "square": "",
        "tagids": [
            122
        ]
    },
    {
        "id": "fighting",
        "name": "FIGHTING GAMES",
        "colors": [
            "#e0744a",
            "#96436a"
        ],
        "url": "https://store.steampowered.com/tags/en/Fighting/",
        "square": "",
        "tagids": [
            1743
        ]
    },
    {
        "id": "stealth",
        "name": "STEALTH GAMES",
        "colors": [
            "#2b2b2b",
            "#655959",
            "#b4a19e"
        ],
        "url": "https://store.steampowered.com/tags/en/Stealth/",
        "square": "",
        "tagids": [
            1687
        ]
    },
    {
        "id": "hackslash",
        "name": "HACK & SLASH GAMES",
        "colors": [
            "#c98446",
            "#d9ab64",
            "#eed290"
        ],
        "url": "https://store.steampowered.com/tags/en/Hack%20and%20Slash/",
        "square": "",
        "tagids": [
            1646,
            4158
        ]
    },
    {
        "id": "survival",
        "name": "SURVIVAL GAMES",
        "colors": [
            "#73859f",
            "#e5b3a6",
            "#e9bb7f"
        ],
        "url": "https://store.steampowered.com/tags/en/Survival/",
        "square": "",
        "tagids": [
            1662
        ]
    },
    {
        "id": "adventure",
        "name": "ADVENTURE GAMES",
        "colors": [
            "#23303b",
            "#44595a",
            "#769e7f"
        ],
        "url": "https://store.steampowered.com/tags/en/Adventure/",
        "square": "",
        "tagids": [
            21
        ]
    },
    {
        "id": "crimes",
        "name": "CRIME GAMES",
        "colors": [
            "#1d354c",
            "#281e2d"
        ],
        "url": "https://store.steampowered.com/tags/en/Crime/",
        "square": "",
        "tagids": [
            6378
        ]
    },
    {
        "id": "drivingsim",
        "name": "DRIVING SIMULATORS",
        "colors": [
            "#3c584f",
            "#5f9592",
            "#88c8bf",
            "#b1e7df"
        ],
        "url": "https://store.steampowered.com/tags/en/Driving/",
        "square": "",
        "tagids": [
            1644
        ]
    },
    {
        "id": "rts",
        "name": "REAL-TIME STRATEGY GAMES",
        "colors": [
            "#823e4e",
            "#a493c1"
        ],
        "url": "https://store.steampowered.com/tags/en/RTS/",
        "square": "",
        "tagids": [
            1676
        ]
    },
    {
        "id": "4x",
        "name": "4x STRATEGY GAMES",
        "colors": [
            "#e0843d",
            "#f7d39f"
        ],
        "url": "https://store.steampowered.com/tags/en/4X/",
        "square": "",
        "tagids": [
            1670,
            4364,
            4853
        ]
    }
]
```
