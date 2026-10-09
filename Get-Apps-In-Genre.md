# GET /api/getappsingenre

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/getappsingenre/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `genre` | string | No | `TODO` |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | string | The unique identifier |
> | `status` | number | The status code |
> | `name` | string | The name |
> | `tabs` | object | The tabs |
> | `tabs.featured` | object | Whether it is featured |
> | `tabs.featured.name` | string | The name |
> | `tabs.featured.total_item_count` | number | The total number of items |
> | `tabs.featured.items[]` | array | The items |
> | `tabs.featured.items[].type` | number | The type |
> | `tabs.featured.items[].id` | number | The unique identifier |
> | `tabs.newreleases` | object | The new releases tab |
> | `tabs.newreleases.name` | string | The name |
> | `tabs.newreleases.total_item_count` | number | The total number of items |
> | `tabs.newreleases.items[]` | array | The items |
> | `tabs.newreleases.items[].type` | number | The type |
> | `tabs.newreleases.items[].id` | number | The unique identifier |
> | `tabs.topsellers` | object | The top sellers tab |
> | `tabs.topsellers.name` | string | The name |
> | `tabs.topsellers.total_item_count` | number | The total number of items |
> | `tabs.topsellers.items[]` | array | The items |
> | `tabs.topsellers.items[].type` | number | The type |
> | `tabs.topsellers.items[].id` | number | The unique identifier |
> | `tabs.comingsoon` | object | The coming soon tab |
> | `tabs.comingsoon.name` | string | The name |
> | `tabs.comingsoon.total_item_count` | number | The total number of items |
> | `tabs.comingsoon.items[]` | array | The items |
> | `tabs.comingsoon.items[].type` | number | The type |
> | `tabs.comingsoon.items[].id` | number | The unique identifier |
> | `tabs.specials` | object | The specials |
> | `tabs.specials.name` | string | The name |
> | `tabs.specials.total_item_count` | number | The total number of items |
> | `tabs.specials.items[]` | array | The items |
> | `tabs.specials.items[].type` | number | The type |
> | `tabs.specials.items[].id` | number | The unique identifier |

## Example
```
GET https://store.steampowered.com/api/getappsingenre/?genre=action&cc=us&l=english
```
```json
{
    "id": "action",
    "status": 1,
    "name": "Action",
    "tabs": {
        "newreleases": {
            "name": "New Releases",
            "total_item_count": 34339,
            "items": [
                {
                    "type": 0,
                    "id": 2680280
                },
                {
                    "type": 0,
                    "id": 5249390
                },
                {
                    "type": 0,
                    "id": 4975240
                },
                {
                    "type": 0,
                    "id": 3151660
                },
                {
                    "type": 0,
                    "id": 5234450
                },
                {
                    "type": 0,
                    "id": 2287050
                },
                {
                    "type": 0,
                    "id": 3775510
                },
                {
                    "type": 0,
                    "id": 4642120
                },
                {
                    "type": 0,
                    "id": 3090810
                },
                {
                    "type": 0,
                    "id": 4682330
                }
            ]
        },
        "topsellers": {
            "name": "Top Sellers",
            "total_item_count": 14128,
            "items": [
                {
                    "type": 0,
                    "id": 3055670
                },
                {
                    "type": 0,
                    "id": 4078430
                },
                {
                    "type": 0,
                    "id": 3010850
                },
                {
                    "type": 0,
                    "id": 2593290
                },
                {
                    "type": 0,
                    "id": 1551980
                },
                {
                    "type": 0,
                    "id": 5201760
                },
                {
                    "type": 0,
                    "id": 1867240
                },
                {
                    "type": 0,
                    "id": 2254990
                },
                {
                    "type": 0,
                    "id": 2288340
                },
                {
                    "type": 0,
                    "id": 4435490
                }
            ]
        },
        "comingsoon": {
            "name": "Coming Soon",
            "total_item_count": 5872,
            "items": [
                {
                    "type": 0,
                    "id": 5322030
                },
                {
                    "type": 0,
                    "id": 4841390
                },
                {
                    "type": 0,
                    "id": 5067390
                },
                {
                    "type": 0,
                    "id": 5333520
                },
                {
                    "type": 0,
                    "id": 4843280
                },
                {
                    "type": 0,
                    "id": 3627560
                },
                {
                    "type": 0,
                    "id": 5332620
                },
                {
                    "type": 0,
                    "id": 5371780
                },
                {
                    "type": 0,
                    "id": 5315210
                },
                {
                    "type": 0,
                    "id": 5318150
                }
            ]
        },
        "specials": {
            "name": "Specials",
            "total_item_count": 1384,
            "items": [
                {
                    "type": 0,
                    "id": 1808500
                },
                {
                    "type": 0,
                    "id": 2781620
                },
                {
                    "type": 0,
                    "id": 3240220
                },
                {
                    "type": 0,
                    "id": 2333000
                },
                {
                    "type": 0,
                    "id": 2138710
                },
                {
                    "type": 0,
                    "id": 1174180
                },
                {
                    "type": 0,
                    "id": 814380
                },
                {
                    "type": 0,
                    "id": 632360
                },
                {
                    "type": 0,
                    "id": 1620730
                },
                {
                    "type": 0,
                    "id": 5155360
                }
            ]
        }
    }
}
```