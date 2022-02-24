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
> | `genre` | string | `TODO` | `TODO` |
> | `cc` | string | `TODO` | Country code |
> | `l` | string | `TODO` | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | string | `TODO` |
> | `status` | number | `TODO` |
> | `name` | string | `TODO` |
> | `tabs` | object | `TODO` |
> | `tabs.featured` | object | `TODO` |
> | `tabs.featured.name` | string | `TODO` |
> | `tabs.featured.total_item_count` | number | `TODO` |
> | `tabs.featured.items[]` | array | `TODO` |
> | `tabs.featured.items[].type` | number | `TODO` |
> | `tabs.featured.items[].id` | number | `TODO` |
> | `tabs.newreleases` | object | `TODO` |
> | `tabs.newreleases.name` | string | `TODO` |
> | `tabs.newreleases.total_item_count` | number | `TODO` |
> | `tabs.newreleases.items[]` | array | `TODO` |
> | `tabs.newreleases.items[].type` | number | `TODO` |
> | `tabs.newreleases.items[].id` | number | `TODO` |
> | `tabs.topsellers` | object | `TODO` |
> | `tabs.topsellers.name` | string | `TODO` |
> | `tabs.topsellers.total_item_count` | number | `TODO` |
> | `tabs.topsellers.items[]` | array | `TODO` |
> | `tabs.topsellers.items[].type` | number | `TODO` |
> | `tabs.topsellers.items[].id` | number | `TODO` |
> | `tabs.comingsoon` | object | `TODO` |
> | `tabs.comingsoon.name` | string | `TODO` |
> | `tabs.comingsoon.total_item_count` | number | `TODO` |
> | `tabs.comingsoon.items[]` | array | `TODO` |
> | `tabs.comingsoon.items[].type` | number | `TODO` |
> | `tabs.comingsoon.items[].id` | number | `TODO` |
> | `tabs.specials` | object | `TODO` |
> | `tabs.specials.name` | string | `TODO` |
> | `tabs.specials.total_item_count` | number | `TODO` |
> | `tabs.specials.items[]` | array | `TODO` |
> | `tabs.specials.items[].type` | number | `TODO` |
> | `tabs.specials.items[].id` | number | `TODO` |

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
        "featured": {
            "name": "Featured",
            "total_item_count": 1,
            "items": [
                {
                    "type": 0,
                    "id": 571310
                }
            ]
        },
        "newreleases": {
            "name": "New Releases",
            "total_item_count": 17211,
            "items": [
                {
                    "type": 0,
                    "id": 1705820
                },
                {
                    "type": 0,
                    "id": 1747080
                },
                {
                    "type": 0,
                    "id": 1730712
                },
                {
                    "type": 0,
                    "id": 1730715
                },
                {
                    "type": 0,
                    "id": 1730713
                },
                {
                    "type": 0,
                    "id": 1730714
                },
                {
                    "type": 0,
                    "id": 1730711
                },
                {
                    "type": 0,
                    "id": 1625110
                },
                {
                    "type": 0,
                    "id": 1672970
                },
                {
                    "type": 0,
                    "id": 1687070
                }
            ]
        },
        "topsellers": {
            "name": "Top Sellers",
            "total_item_count": 6854,
            "items": [
                {
                    "type": 0,
                    "id": 1705820
                },
                {
                    "type": 0,
                    "id": 1063730
                },
                {
                    "type": 0,
                    "id": 1063730
                },
                {
                    "type": 0,
                    "id": 1252330
                },
                {
                    "type": 0,
                    "id": 699130
                },
                {
                    "type": 0,
                    "id": 311210
                },
                {
                    "type": 0,
                    "id": 1656360
                },
                {
                    "type": 0,
                    "id": 1174180
                },
                {
                    "type": 0,
                    "id": 311210
                },
                {
                    "type": 0,
                    "id": 1672970
                }
            ]
        },
        "comingsoon": {
            "name": "Coming Soon",
            "total_item_count": 3183,
            "items": [
                {
                    "type": 0,
                    "id": 1750880
                },
                {
                    "type": 0,
                    "id": 1327440
                },
                {
                    "type": 0,
                    "id": 1407080
                },
                {
                    "type": 0,
                    "id": 1641450
                },
                {
                    "type": 0,
                    "id": 1753090
                },
                {
                    "type": 0,
                    "id": 1755290
                },
                {
                    "type": 0,
                    "id": 1030740
                },
                {
                    "type": 0,
                    "id": 1750280
                },
                {
                    "type": 0,
                    "id": 1684830
                },
                {
                    "type": 0,
                    "id": 1755170
                }
            ]
        },
        "specials": {
            "name": "Specials",
            "total_item_count": 661,
            "items": [
                {
                    "type": 0,
                    "id": 311210
                },
                {
                    "type": 0,
                    "id": 1174180
                },
                {
                    "type": 0,
                    "id": 1222680
                },
                {
                    "type": 0,
                    "id": 311210
                },
                {
                    "type": 0,
                    "id": 1097150
                },
                {
                    "type": 0,
                    "id": 1325200
                },
                {
                    "type": 0,
                    "id": 349040
                },
                {
                    "type": 0,
                    "id": 633230
                },
                {
                    "type": 1,
                    "id": 49986
                },
                {
                    "type": 0,
                    "id": 202970
                }
            ]
        }
    }
}
```