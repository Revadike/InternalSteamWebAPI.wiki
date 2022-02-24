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
> | `category` | string | `TODO` | `TODO` |
> | `cc` | string | `TODO` | Country code |
> | `l` | string | `TODO` | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | string | `TODO` |
> | `name` | string | `TODO` |
> | `tabs` | object | `TODO` |
> | `tabs.viewall` | object | `TODO` |
> | `tabs.viewall.name` | string | `TODO` |
> | `tabs.viewall.total_item_count` | number | `TODO` |
> | `tabs.viewall.items[]` | array | `TODO` |
> | `tabs.viewall.items[].type` | number | `TODO` |
> | `tabs.viewall.items[].id` | number | `TODO` |
> | `tabs.topsellers` | object | `TODO` |
> | `tabs.topsellers.name` | string | `TODO` |
> | `tabs.topsellers.total_item_count` | number | `TODO` |
> | `tabs.topsellers.items[]` | array | `TODO` |
> | `tabs.topsellers.items[].type` | number | `TODO` |
> | `tabs.topsellers.items[].id` | number | `TODO` |
> | `tabs.specials` | object | `TODO` |
> | `tabs.specials.name` | string | `TODO` |
> | `tabs.specials.total_item_count` | number | `TODO` |
> | `tabs.specials.items[]` | array | `TODO` |
> | `tabs.specials.items[].type` | number | `TODO` |
> | `tabs.specials.items[].id` | number | `TODO` |
> | `tabs.under_ten` | object | `TODO` |
> | `tabs.under_ten.name` | string | `TODO` |
> | `tabs.under_ten.total_item_count` | number | `TODO` |
> | `tabs.under_ten.items[]` | array | `TODO` |
> | `tabs.under_ten.items[].type` | number | `TODO` |
> | `tabs.under_ten.items[].id` | number | `TODO` |
> | `tabs.dlc` | object | `TODO` |
> | `tabs.dlc.name` | string | `TODO` |
> | `tabs.dlc.total_item_count` | number | `TODO` |
> | `tabs.dlc.items[]` | array | `TODO` |
> | `tabs.dlc.items[].type` | number | `TODO` |
> | `tabs.dlc.items[].id` | number | `TODO` |
> | `status` | number | `TODO` |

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
            "total_item_count": 35403,
            "items": [
                {
                    "type": 0,
                    "id": 1727040
                },
                {
                    "type": 0,
                    "id": 1394540
                },
                {
                    "type": 0,
                    "id": 1747080
                },
                {
                    "type": 0,
                    "id": 1686500
                },
                {
                    "type": 0,
                    "id": 1759530
                },
                {
                    "type": 0,
                    "id": 1693050
                },
                {
                    "type": 0,
                    "id": 1743260
                },
                {
                    "type": 0,
                    "id": 1520610
                },
                {
                    "type": 0,
                    "id": 1700240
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
                },
                {
                    "type": 0,
                    "id": 1152120
                },
                {
                    "type": 0,
                    "id": 1741730
                },
                {
                    "type": 0,
                    "id": 1719830
                },
                {
                    "type": 0,
                    "id": 1597480
                },
                {
                    "type": 0,
                    "id": 1751220
                },
                {
                    "type": 0,
                    "id": 1714680
                },
                {
                    "type": 0,
                    "id": 1713710
                },
                {
                    "type": 0,
                    "id": 1737240
                },
                {
                    "type": 0,
                    "id": 1746130
                },
                {
                    "type": 0,
                    "id": 1755420
                },
                {
                    "type": 0,
                    "id": 938860
                },
                {
                    "type": 0,
                    "id": 1251090
                },
                {
                    "type": 0,
                    "id": 1642600
                },
                {
                    "type": 0,
                    "id": 1647940
                },
                {
                    "type": 0,
                    "id": 1289380
                },
                {
                    "type": 0,
                    "id": 1581010
                },
                {
                    "type": 0,
                    "id": 1641880
                },
                {
                    "type": 0,
                    "id": 1571220
                }
            ]
        },
        "topsellers": {
            "name": "Top Sellers",
            "total_item_count": 14725,
            "items": [
                {
                    "type": 0,
                    "id": 1210320
                },
                {
                    "type": 0,
                    "id": 1705820
                },
                {
                    "type": 0,
                    "id": 1252330
                },
                {
                    "type": 1,
                    "id": 354231
                },
                {
                    "type": 0,
                    "id": 1149620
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
                    "id": 1062090
                },
                {
                    "type": 0,
                    "id": 1174180
                },
                {
                    "type": 0,
                    "id": 892970
                },
                {
                    "type": 0,
                    "id": 739630
                },
                {
                    "type": 0,
                    "id": 739630
                },
                {
                    "type": 0,
                    "id": 311210
                },
                {
                    "type": 0,
                    "id": 1644960
                },
                {
                    "type": 0,
                    "id": 1672970
                },
                {
                    "type": 0,
                    "id": 505460
                },
                {
                    "type": 0,
                    "id": 252490
                },
                {
                    "type": 0,
                    "id": 1222140
                },
                {
                    "type": 0,
                    "id": 1184370
                },
                {
                    "type": 1,
                    "id": 514915
                },
                {
                    "type": 0,
                    "id": 740130
                },
                {
                    "type": 0,
                    "id": 1222680
                },
                {
                    "type": 0,
                    "id": 427520
                },
                {
                    "type": 0,
                    "id": 997070
                },
                {
                    "type": 0,
                    "id": 1325200
                },
                {
                    "type": 0,
                    "id": 526870
                },
                {
                    "type": 0,
                    "id": 1172620
                },
                {
                    "type": 0,
                    "id": 1438630
                },
                {
                    "type": 0,
                    "id": 1303605
                },
                {
                    "type": 0,
                    "id": 1303605
                }
            ]
        },
        "specials": {
            "name": "Specials",
            "total_item_count": 1582,
            "items": [
                {
                    "type": 0,
                    "id": 1210320
                },
                {
                    "type": 0,
                    "id": 1647940
                },
                {
                    "type": 0,
                    "id": 852220
                },
                {
                    "type": 0,
                    "id": 1169520
                },
                {
                    "type": 0,
                    "id": 1534260
                },
                {
                    "type": 0,
                    "id": 1285040
                },
                {
                    "type": 0,
                    "id": 1677180
                },
                {
                    "type": 0,
                    "id": 1563700
                },
                {
                    "type": 0,
                    "id": 856110
                },
                {
                    "type": 0,
                    "id": 1733960
                },
                {
                    "type": 0,
                    "id": 1131530
                },
                {
                    "type": 0,
                    "id": 1746630
                },
                {
                    "type": 0,
                    "id": 1585700
                },
                {
                    "type": 0,
                    "id": 1667240
                },
                {
                    "type": 0,
                    "id": 1227690
                },
                {
                    "type": 0,
                    "id": 1713190
                },
                {
                    "type": 0,
                    "id": 1307580
                },
                {
                    "type": 0,
                    "id": 1283410
                },
                {
                    "type": 0,
                    "id": 1664910
                },
                {
                    "type": 0,
                    "id": 1710290
                },
                {
                    "type": 0,
                    "id": 1158370
                },
                {
                    "type": 0,
                    "id": 1558510
                },
                {
                    "type": 0,
                    "id": 1738610
                },
                {
                    "type": 0,
                    "id": 1627630
                },
                {
                    "type": 0,
                    "id": 1281400
                },
                {
                    "type": 0,
                    "id": 1676710
                },
                {
                    "type": 0,
                    "id": 1580800
                },
                {
                    "type": 0,
                    "id": 1735420
                },
                {
                    "type": 0,
                    "id": 1528550
                },
                {
                    "type": 0,
                    "id": 1415320
                }
            ]
        },
        "under_ten": {
            "name": "Under $10",
            "total_item_count": 25642,
            "items": [
                {
                    "type": 0,
                    "id": 1727040
                },
                {
                    "type": 0,
                    "id": 1394540
                },
                {
                    "type": 0,
                    "id": 1747080
                },
                {
                    "type": 0,
                    "id": 1686500
                },
                {
                    "type": 0,
                    "id": 1759530
                },
                {
                    "type": 0,
                    "id": 1693050
                },
                {
                    "type": 0,
                    "id": 1743260
                },
                {
                    "type": 0,
                    "id": 1520610
                },
                {
                    "type": 0,
                    "id": 1625110
                },
                {
                    "type": 0,
                    "id": 1152120
                },
                {
                    "type": 0,
                    "id": 1741730
                },
                {
                    "type": 0,
                    "id": 1719830
                },
                {
                    "type": 0,
                    "id": 1597480
                },
                {
                    "type": 0,
                    "id": 1751220
                },
                {
                    "type": 0,
                    "id": 1714680
                },
                {
                    "type": 0,
                    "id": 1713710
                },
                {
                    "type": 0,
                    "id": 1737240
                },
                {
                    "type": 0,
                    "id": 1755420
                },
                {
                    "type": 0,
                    "id": 938860
                },
                {
                    "type": 0,
                    "id": 1251090
                },
                {
                    "type": 0,
                    "id": 1642600
                },
                {
                    "type": 0,
                    "id": 1647940
                },
                {
                    "type": 0,
                    "id": 1581010
                },
                {
                    "type": 0,
                    "id": 1641880
                },
                {
                    "type": 0,
                    "id": 1603980
                },
                {
                    "type": 0,
                    "id": 1706710
                },
                {
                    "type": 0,
                    "id": 1718650
                },
                {
                    "type": 0,
                    "id": 1577670
                },
                {
                    "type": 0,
                    "id": 1734560
                },
                {
                    "type": 0,
                    "id": 1720600
                }
            ]
        },
        "dlc": {
            "name": "DLC",
            "total_item_count": 6706,
            "items": [
                {
                    "type": 0,
                    "id": 1705820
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
                    "id": 1746580
                },
                {
                    "type": 0,
                    "id": 1733360
                },
                {
                    "type": 0,
                    "id": 1711030
                },
                {
                    "type": 0,
                    "id": 1753522
                },
                {
                    "type": 0,
                    "id": 1753528
                },
                {
                    "type": 0,
                    "id": 1753529
                },
                {
                    "type": 0,
                    "id": 1753520
                },
                {
                    "type": 0,
                    "id": 1753524
                },
                {
                    "type": 0,
                    "id": 1753526
                },
                {
                    "type": 0,
                    "id": 1753527
                },
                {
                    "type": 0,
                    "id": 1753521
                },
                {
                    "type": 0,
                    "id": 1753525
                },
                {
                    "type": 0,
                    "id": 1753523
                },
                {
                    "type": 0,
                    "id": 1708020
                },
                {
                    "type": 0,
                    "id": 1640650
                },
                {
                    "type": 0,
                    "id": 1656540
                },
                {
                    "type": 0,
                    "id": 1660900
                },
                {
                    "type": 0,
                    "id": 1741180
                },
                {
                    "type": 0,
                    "id": 1724230
                },
                {
                    "type": 0,
                    "id": 1714330
                },
                {
                    "type": 0,
                    "id": 1751050
                },
                {
                    "type": 0,
                    "id": 1751040
                },
                {
                    "type": 0,
                    "id": 1715910
                },
                {
                    "type": 0,
                    "id": 1567290
                }
            ]
        }
    },
    "status": 1
}
```