# GET /api/getappsincategory

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/getappsincategory/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `category` | string | No | `TODO` |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | string | The unique identifier |
> | `name` | string | The name |
> | `tabs` | object | The tabs |
> | `tabs.viewall` | object | The view all tab |
> | `tabs.viewall.name` | string | The name |
> | `tabs.viewall.total_item_count` | number | The total number of items |
> | `tabs.viewall.items[]` | array | The items |
> | `tabs.viewall.items[].type` | number | The type |
> | `tabs.viewall.items[].id` | number | The unique identifier |
> | `tabs.topsellers` | object | The top sellers tab |
> | `tabs.topsellers.name` | string | The name |
> | `tabs.topsellers.total_item_count` | number | The total number of items |
> | `tabs.topsellers.items[]` | array | The items |
> | `tabs.topsellers.items[].type` | number | The type |
> | `tabs.topsellers.items[].id` | number | The unique identifier |
> | `tabs.specials` | object | The specials |
> | `tabs.specials.name` | string | The name |
> | `tabs.specials.total_item_count` | number | The total number of items |
> | `tabs.specials.items[]` | array | The items |
> | `tabs.specials.items[].type` | number | The type |
> | `tabs.specials.items[].id` | number | The unique identifier |
> | `tabs.under_ten` | object | The under $10 tab |
> | `tabs.under_ten.name` | string | The name |
> | `tabs.under_ten.total_item_count` | number | The total number of items |
> | `tabs.under_ten.items[]` | array | The items |
> | `tabs.under_ten.items[].type` | number | The type |
> | `tabs.under_ten.items[].id` | number | The unique identifier |
> | `tabs.dlc` | object | Array of DLC Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `tabs.dlc.name` | string | The name |
> | `tabs.dlc.total_item_count` | number | The total number of items |
> | `tabs.dlc.items[]` | array | The items |
> | `tabs.dlc.items[].type` | number | The type |
> | `tabs.dlc.items[].id` | number | The unique identifier |
> | `status` | number | The status code |

## Example
```
GET https://store.steampowered.com/api/getappsincategory/?category=cat_newreleases&cc=us&l=english
```
```json
{
    "id": "cat_newreleases",
    "name": "New Releases",
    "tabs": {
        "viewall": {
            "name": "View All",
            "total_item_count": 96036,
            "items": [
                {
                    "type": 0,
                    "id": 4235370
                },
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
                    "id": 4761360
                },
                {
                    "type": 0,
                    "id": 3358360
                },
                {
                    "type": 0,
                    "id": 4975240
                },
                {
                    "type": 0,
                    "id": 5083730
                },
                {
                    "type": 0,
                    "id": 3151660
                },
                {
                    "type": 0,
                    "id": 2010030
                },
                {
                    "type": 0,
                    "id": 4347270
                },
                {
                    "type": 0,
                    "id": 4190960
                },
                {
                    "type": 0,
                    "id": 5202720
                },
                {
                    "type": 0,
                    "id": 5259810
                },
                {
                    "type": 0,
                    "id": 5102980
                },
                {
                    "type": 0,
                    "id": 5234450
                },
                {
                    "type": 0,
                    "id": 5234850
                },
                {
                    "type": 0,
                    "id": 2287050
                },
                {
                    "type": 0,
                    "id": 2830780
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
                    "id": 5252510
                },
                {
                    "type": 0,
                    "id": 4764780
                },
                {
                    "type": 0,
                    "id": 3948100
                },
                {
                    "type": 0,
                    "id": 3090810
                },
                {
                    "type": 0,
                    "id": 5091950
                },
                {
                    "type": 0,
                    "id": 4682330
                },
                {
                    "type": 0,
                    "id": 4529700
                },
                {
                    "type": 0,
                    "id": 5166730
                },
                {
                    "type": 0,
                    "id": 5314960
                },
                {
                    "type": 0,
                    "id": 4884070
                }
            ]
        },
        "topsellers": {
            "name": "Top Sellers",
            "total_item_count": 27612,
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
                    "id": 4019220
                },
                {
                    "type": 0,
                    "id": 499170
                },
                {
                    "type": 0,
                    "id": 3031880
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
                    "id": 2333000
                },
                {
                    "type": 1,
                    "id": 1686532
                },
                {
                    "type": 0,
                    "id": 1374490
                },
                {
                    "type": 0,
                    "id": 3669870
                },
                {
                    "type": 0,
                    "id": 3883570
                },
                {
                    "type": 0,
                    "id": 4032350
                },
                {
                    "type": 0,
                    "id": 1808500
                },
                {
                    "type": 0,
                    "id": 3940610
                },
                {
                    "type": 0,
                    "id": 2781620
                },
                {
                    "type": 0,
                    "id": 5026420
                },
                {
                    "type": 0,
                    "id": 4968640
                },
                {
                    "type": 0,
                    "id": 3090810
                },
                {
                    "type": 0,
                    "id": 2406770
                },
                {
                    "type": 0,
                    "id": 4080220
                },
                {
                    "type": 0,
                    "id": 1912410
                },
                {
                    "type": 0,
                    "id": 1623730
                },
                {
                    "type": 1,
                    "id": 1746527
                },
                {
                    "type": 0,
                    "id": 1478500
                }
            ]
        },
        "specials": {
            "name": "Specials",
            "total_item_count": 3498,
            "items": [
                {
                    "type": 0,
                    "id": 3358360
                },
                {
                    "type": 0,
                    "id": 2010030
                },
                {
                    "type": 0,
                    "id": 3948100
                },
                {
                    "type": 0,
                    "id": 4316340
                },
                {
                    "type": 0,
                    "id": 3441000
                },
                {
                    "type": 0,
                    "id": 2637940
                },
                {
                    "type": 0,
                    "id": 3031880
                },
                {
                    "type": 0,
                    "id": 4718490
                },
                {
                    "type": 0,
                    "id": 4968640
                },
                {
                    "type": 0,
                    "id": 4233960
                },
                {
                    "type": 0,
                    "id": 4183770
                },
                {
                    "type": 0,
                    "id": 4321030
                },
                {
                    "type": 0,
                    "id": 3771660
                },
                {
                    "type": 0,
                    "id": 3744190
                },
                {
                    "type": 0,
                    "id": 5155360
                },
                {
                    "type": 0,
                    "id": 5271830
                },
                {
                    "type": 0,
                    "id": 4964960
                },
                {
                    "type": 0,
                    "id": 4282780
                },
                {
                    "type": 0,
                    "id": 3749130
                },
                {
                    "type": 0,
                    "id": 2333000
                },
                {
                    "type": 0,
                    "id": 4149040
                },
                {
                    "type": 0,
                    "id": 1965550
                },
                {
                    "type": 0,
                    "id": 2184080
                },
                {
                    "type": 0,
                    "id": 440310
                },
                {
                    "type": 0,
                    "id": 4511680
                },
                {
                    "type": 0,
                    "id": 4713280
                },
                {
                    "type": 0,
                    "id": 3155980
                },
                {
                    "type": 0,
                    "id": 1215940
                },
                {
                    "type": 0,
                    "id": 5130480
                },
                {
                    "type": 0,
                    "id": 4112840
                }
            ]
        },
        "under_ten": {
            "name": "Under $10",
            "total_item_count": 73843,
            "items": [
                {
                    "type": 0,
                    "id": 4235370
                },
                {
                    "type": 0,
                    "id": 5249390
                },
                {
                    "type": 0,
                    "id": 4761360
                },
                {
                    "type": 0,
                    "id": 3358360
                },
                {
                    "type": 0,
                    "id": 4975240
                },
                {
                    "type": 0,
                    "id": 5083730
                },
                {
                    "type": 0,
                    "id": 3151660
                },
                {
                    "type": 0,
                    "id": 4347270
                },
                {
                    "type": 0,
                    "id": 4190960
                },
                {
                    "type": 0,
                    "id": 5202720
                },
                {
                    "type": 0,
                    "id": 5259810
                },
                {
                    "type": 0,
                    "id": 5102980
                },
                {
                    "type": 0,
                    "id": 5234450
                },
                {
                    "type": 0,
                    "id": 5234850
                },
                {
                    "type": 0,
                    "id": 2830780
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
                    "id": 5252510
                },
                {
                    "type": 0,
                    "id": 4764780
                },
                {
                    "type": 0,
                    "id": 3948100
                },
                {
                    "type": 0,
                    "id": 5091950
                },
                {
                    "type": 0,
                    "id": 4682330
                },
                {
                    "type": 0,
                    "id": 4529700
                },
                {
                    "type": 0,
                    "id": 5166730
                },
                {
                    "type": 0,
                    "id": 5314960
                },
                {
                    "type": 0,
                    "id": 4884070
                },
                {
                    "type": 0,
                    "id": 4316340
                },
                {
                    "type": 0,
                    "id": 4746560
                },
                {
                    "type": 0,
                    "id": 3446730
                },
                {
                    "type": 0,
                    "id": 3441000
                }
            ]
        },
        "dlc": {
            "name": "DLC",
            "total_item_count": 10,
            "items": [
                {
                    "type": 0,
                    "id": 24021
                },
                {
                    "type": 0,
                    "id": 10195
                },
                {
                    "type": 0,
                    "id": 24055
                },
                {
                    "type": 0,
                    "id": 10608
                },
                {
                    "type": 0,
                    "id": 10607
                },
                {
                    "type": 0,
                    "id": 10606
                },
                {
                    "type": 0,
                    "id": 25892
                },
                {
                    "type": 0,
                    "id": 20902
                },
                {
                    "type": 0,
                    "id": 10604
                },
                {
                    "type": 0,
                    "id": 10600
                }
            ]
        }
    },
    "status": 1
}
```