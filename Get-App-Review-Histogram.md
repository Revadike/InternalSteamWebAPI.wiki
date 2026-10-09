# GET /appreviewhistogram/431240

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/appreviewhistogram/431240`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `review_score_preference` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `results` | object | The results |
> | `results.start_date` | number | The start date |
> | `results.end_date` | number | The end date |
> | `results.weeks[]` | array | The weeks |
> | `results.rollups[]` | array | The rollups |
> | `results.rollups[].date` | number | The date |
> | `results.rollups[].recommendations_up` | number | The number of positive recommendations |
> | `results.rollups[].recommendations_down` | number | The number of negative recommendations |
> | `results.rollup_type` | string | The rollup type |
> | `results.recent[]` | array | The recent reviews |
> | `results.recent[].date` | number | The date |
> | `results.recent[].recommendations_up` | number | The number of positive recommendations |
> | `results.recent[].recommendations_down` | number | The number of negative recommendations |
> | `count_all_reviews` | boolean | Whether all reviews are counted |
> | `expand_graph` | boolean | Whether the graph is expanded |

## Example
```
GET https://store.steampowered.com/appreviewhistogram/431240?l=english&review_score_preference=1
```
```json
{
    "success": 1,
    "results": {
        "start_date": 1454112000,
        "end_date": 1791504000,
        "weeks": [],
        "rollups": [
            {
                "date": 1451606400,
                "recommendations_up": 16,
                "recommendations_down": 1
            },
            {
                "date": 1454284800,
                "recommendations_up": 158,
                "recommendations_down": 4
            },
            {
                "date": 1456790400,
                "recommendations_up": 184,
                "recommendations_down": 4
            },
            {
                "date": 1459468800,
                "recommendations_up": 212,
                "recommendations_down": 14
            },
            {
                "date": 1462060800,
                "recommendations_up": 257,
                "recommendations_down": 17
            },
            {
                "date": 1464739200,
                "recommendations_up": 563,
                "recommendations_down": 45
            },
            {
                "date": 1467331200,
                "recommendations_up": 505,
                "recommendations_down": 35
            },
            {
                "date": 1470009600,
                "recommendations_up": 384,
                "recommendations_down": 34
            },
            {
                "date": 1472688000,
                "recommendations_up": 264,
                "recommendations_down": 18
            },
            {
                "date": 1475280000,
                "recommendations_up": 206,
                "recommendations_down": 20
            },
            {
                "date": 1477958400,
                "recommendations_up": 552,
                "recommendations_down": 22
            },
            {
                "date": 1480550400,
                "recommendations_up": 287,
                "recommendations_down": 37
            },
            {
                "date": 1483228800,
                "recommendations_up": 380,
                "recommendations_down": 51
            },
            {
                "date": 1485907200,
                "recommendations_up": 413,
                "recommendations_down": 38
            },
            {
                "date": 1488326400,
                "recommendations_up": 277,
                "recommendations_down": 25
            },
            {
                "date": 1491004800,
                "recommendations_up": 355,
                "recommendations_down": 35
            },
            {
                "date": 1493596800,
                "recommendations_up": 291,
                "recommendations_down": 28
            },
            {
                "date": 1496275200,
                "recommendations_up": 483,
                "recommendations_down": 54
            },
            {
                "date": 1498867200,
                "recommendations_up": 486,
                "recommendations_down": 53
            },
            {
                "date": 1501545600,
                "recommendations_up": 311,
                "recommendations_down": 44
            },
            {
                "date": 1504224000,
                "recommendations_up": 294,
                "recommendations_down": 43
            },
            {
                "date": 1506816000,
                "recommendations_up": 255,
                "recommendations_down": 48
            },
            {
                "date": 1509494400,
                "recommendations_up": 849,
                "recommendations_down": 36
            },
            {
                "date": 1512086400,
                "recommendations_up": 338,
                "recommendations_down": 37
            },
            {
                "date": 1514764800,
                "recommendations_up": 288,
                "recommendations_down": 49
            },
            {
                "date": 1517443200,
                "recommendations_up": 199,
                "recommendations_down": 39
            },
            {
                "date": 1519862400,
                "recommendations_up": 135,
                "recommendations_down": 28
            },
            {
                "date": 1522540800,
                "recommendations_up": 143,
                "recommendations_down": 22
            },
            {
                "date": 1525132800,
                "recommendations_up": 110,
                "recommendations_down": 20
            },
            {
                "date": 1527811200,
                "recommendations_up": 175,
                "recommendations_down": 33
            },
            {
                "date": 1530403200,
                "recommendations_up": 197,
                "recommendations_down": 40
            },
            {
                "date": 1533081600,
                "recommendations_up": 147,
                "recommendations_down": 13
            },
            {
                "date": 1535760000,
                "recommendations_up": 107,
                "recommendations_down": 21
            },
            {
                "date": 1538352000,
                "recommendations_up": 101,
                "recommendations_down": 19
            },
            {
                "date": 1541030400,
                "recommendations_up": 750,
                "recommendations_down": 23
            },
            {
                "date": 1543622400,
                "recommendations_up": 165,
                "recommendations_down": 38
            },
            {
                "date": 1546300800,
                "recommendations_up": 201,
                "recommendations_down": 46
            },
            {
                "date": 1548979200,
                "recommendations_up": 106,
                "recommendations_down": 23
            },
            {
                "date": 1551398400,
                "recommendations_up": 97,
                "recommendations_down": 20
            },
            {
                "date": 1554076800,
                "recommendations_up": 80,
                "recommendations_down": 14
            },
            {
                "date": 1556668800,
                "recommendations_up": 113,
                "recommendations_down": 28
            },
            {
                "date": 1559347200,
                "recommendations_up": 763,
                "recommendations_down": 53
            },
            {
                "date": 1561939200,
                "recommendations_up": 947,
                "recommendations_down": 45
            },
            {
                "date": 1564617600,
                "recommendations_up": 65,
                "recommendations_down": 15
            },
            {
                "date": 1567296000,
                "recommendations_up": 73,
                "recommendations_down": 14
            },
            {
                "date": 1569888000,
                "recommendations_up": 118,
                "recommendations_down": 20
            },
            {
                "date": 1572566400,
                "recommendations_up": 669,
                "recommendations_down": 48
            },
            {
                "date": 1575158400,
                "recommendations_up": 626,
                "recommendations_down": 87
            },
            {
                "date": 1577836800,
                "recommendations_up": 523,
                "recommendations_down": 82
            },
            {
                "date": 1580515200,
                "recommendations_up": 372,
                "recommendations_down": 45
            },
            {
                "date": 1583020800,
                "recommendations_up": 535,
                "recommendations_down": 75
            },
            {
                "date": 1585699200,
                "recommendations_up": 935,
                "recommendations_down": 126
            },
            {
                "date": 1588291200,
                "recommendations_up": 886,
                "recommendations_down": 151
            },
            {
                "date": 1590969600,
                "recommendations_up": 503,
                "recommendations_down": 87
            },
            {
                "date": 1593561600,
                "recommendations_up": 469,
                "recommendations_down": 71
            },
            {
                "date": 1596240000,
                "recommendations_up": 400,
                "recommendations_down": 49
            },
            {
                "date": 1598918400,
                "recommendations_up": 328,
                "recommendations_down": 34
            },
            {
                "date": 1601510400,
                "recommendations_up": 296,
                "recommendations_down": 44
            },
            {
                "date": 1604188800,
                "recommendations_up": 2630,
                "recommendations_down": 71
            },
            {
                "date": 1606780800,
                "recommendations_up": 601,
                "recommendations_down": 48
            },
            {
                "date": 1609459200,
                "recommendations_up": 554,
                "recommendations_down": 61
            },
            {
                "date": 1612137600,
                "recommendations_up": 344,
                "recommendations_down": 30
            },
            {
                "date": 1614556800,
                "recommendations_up": 391,
                "recommendations_down": 45
            },
            {
                "date": 1617235200,
                "recommendations_up": 409,
                "recommendations_down": 58
            },
            {
                "date": 1619827200,
                "recommendations_up": 414,
                "recommendations_down": 46
            },
            {
                "date": 1622505600,
                "recommendations_up": 315,
                "recommendations_down": 48
            },
            {
                "date": 1625097600,
                "recommendations_up": 441,
                "recommendations_down": 63
            },
            {
                "date": 1627776000,
                "recommendations_up": 525,
                "recommendations_down": 72
            },
            {
                "date": 1630454400,
                "recommendations_up": 378,
                "recommendations_down": 55
            },
            {
                "date": 1633046400,
                "recommendations_up": 305,
                "recommendations_down": 41
            },
            {
                "date": 1635724800,
                "recommendations_up": 430,
                "recommendations_down": 61
            },
            {
                "date": 1638316800,
                "recommendations_up": 619,
                "recommendations_down": 100
            },
            {
                "date": 1640995200,
                "recommendations_up": 689,
                "recommendations_down": 87
            },
            {
                "date": 1643673600,
                "recommendations_up": 648,
                "recommendations_down": 91
            },
            {
                "date": 1646092800,
                "recommendations_up": 545,
                "recommendations_down": 59
            },
            {
                "date": 1648771200,
                "recommendations_up": 426,
                "recommendations_down": 70
            },
            {
                "date": 1651363200,
                "recommendations_up": 465,
                "recommendations_down": 49
            },
            {
                "date": 1654041600,
                "recommendations_up": 422,
                "recommendations_down": 56
            },
            {
                "date": 1656633600,
                "recommendations_up": 499,
                "recommendations_down": 74
            },
            {
                "date": 1659312000,
                "recommendations_up": 376,
                "recommendations_down": 77
            },
            {
                "date": 1661990400,
                "recommendations_up": 415,
                "recommendations_down": 72
            },
            {
                "date": 1664582400,
                "recommendations_up": 304,
                "recommendations_down": 43
            },
            {
                "date": 1667260800,
                "recommendations_up": 379,
                "recommendations_down": 49
            },
            {
                "date": 1669852800,
                "recommendations_up": 377,
                "recommendations_down": 46
            },
            {
                "date": 1672531200,
                "recommendations_up": 342,
                "recommendations_down": 55
            },
            {
                "date": 1675209600,
                "recommendations_up": 209,
                "recommendations_down": 28
            },
            {
                "date": 1677628800,
                "recommendations_up": 273,
                "recommendations_down": 36
            },
            {
                "date": 1680307200,
                "recommendations_up": 336,
                "recommendations_down": 38
            },
            {
                "date": 1682899200,
                "recommendations_up": 334,
                "recommendations_down": 62
            },
            {
                "date": 1685577600,
                "recommendations_up": 258,
                "recommendations_down": 47
            },
            {
                "date": 1688169600,
                "recommendations_up": 318,
                "recommendations_down": 71
            },
            {
                "date": 1690848000,
                "recommendations_up": 260,
                "recommendations_down": 52
            },
            {
                "date": 1693526400,
                "recommendations_up": 193,
                "recommendations_down": 81
            },
            {
                "date": 1696118400,
                "recommendations_up": 328,
                "recommendations_down": 51
            },
            {
                "date": 1698796800,
                "recommendations_up": 334,
                "recommendations_down": 64
            },
            {
                "date": 1701388800,
                "recommendations_up": 274,
                "recommendations_down": 38
            },
            {
                "date": 1704067200,
                "recommendations_up": 240,
                "recommendations_down": 39
            },
            {
                "date": 1706745600,
                "recommendations_up": 223,
                "recommendations_down": 39
            },
            {
                "date": 1709251200,
                "recommendations_up": 262,
                "recommendations_down": 51
            },
            {
                "date": 1711929600,
                "recommendations_up": 348,
                "recommendations_down": 48
            },
            {
                "date": 1714521600,
                "recommendations_up": 250,
                "recommendations_down": 47
            },
            {
                "date": 1717200000,
                "recommendations_up": 303,
                "recommendations_down": 68
            },
            {
                "date": 1719792000,
                "recommendations_up": 270,
                "recommendations_down": 53
            },
            {
                "date": 1722470400,
                "recommendations_up": 261,
                "recommendations_down": 50
            },
            {
                "date": 1725148800,
                "recommendations_up": 261,
                "recommendations_down": 53
            },
            {
                "date": 1727740800,
                "recommendations_up": 193,
                "recommendations_down": 29
            },
            {
                "date": 1730419200,
                "recommendations_up": 194,
                "recommendations_down": 48
            },
            {
                "date": 1733011200,
                "recommendations_up": 237,
                "recommendations_down": 54
            },
            {
                "date": 1735689600,
                "recommendations_up": 232,
                "recommendations_down": 55
            },
            {
                "date": 1738368000,
                "recommendations_up": 212,
                "recommendations_down": 37
            },
            {
                "date": 1740787200,
                "recommendations_up": 213,
                "recommendations_down": 29
            },
            {
                "date": 1743465600,
                "recommendations_up": 175,
                "recommendations_down": 40
            },
            {
                "date": 1746057600,
                "recommendations_up": 188,
                "recommendations_down": 41
            },
            {
                "date": 1748736000,
                "recommendations_up": 233,
                "recommendations_down": 53
            },
            {
                "date": 1751328000,
                "recommendations_up": 230,
                "recommendations_down": 44
            },
            {
                "date": 1754006400,
                "recommendations_up": 201,
                "recommendations_down": 47
            },
            {
                "date": 1756684800,
                "recommendations_up": 162,
                "recommendations_down": 22
            },
            {
                "date": 1759276800,
                "recommendations_up": 209,
                "recommendations_down": 51
            },
            {
                "date": 1761955200,
                "recommendations_up": 168,
                "recommendations_down": 35
            },
            {
                "date": 1764547200,
                "recommendations_up": 595,
                "recommendations_down": 192
            },
            {
                "date": 1767225600,
                "recommendations_up": 1153,
                "recommendations_down": 296
            },
            {
                "date": 1769904000,
                "recommendations_up": 386,
                "recommendations_down": 85
            },
            {
                "date": 1772323200,
                "recommendations_up": 309,
                "recommendations_down": 47
            },
            {
                "date": 1775001600,
                "recommendations_up": 351,
                "recommendations_down": 99
            },
            {
                "date": 1777593600,
                "recommendations_up": 364,
                "recommendations_down": 82
            },
            {
                "date": 1780272000,
                "recommendations_up": 437,
                "recommendations_down": 119
            },
            {
                "date": 1782864000,
                "recommendations_up": 383,
                "recommendations_down": 100
            },
            {
                "date": 1785542400,
                "recommendations_up": 402,
                "recommendations_down": 127
            },
            {
                "date": 1788220800,
                "recommendations_up": 288,
                "recommendations_down": 61
            },
            {
                "date": 1790812800,
                "recommendations_up": 74,
                "recommendations_down": 17
            }
        ],
        "rollup_type": "month",
        "recent": [
            {
                "date": 1788998400,
                "recommendations_up": 8,
                "recommendations_down": 1
            },
            {
                "date": 1789084800,
                "recommendations_up": 11,
                "recommendations_down": 4
            },
            {
                "date": 1789171200,
                "recommendations_up": 8,
                "recommendations_down": 2
            },
            {
                "date": 1789257600,
                "recommendations_up": 10,
                "recommendations_down": 3
            },
            {
                "date": 1789344000,
                "recommendations_up": 10,
                "recommendations_down": 2
            },
            {
                "date": 1789430400,
                "recommendations_up": 6,
                "recommendations_down": 3
            },
            {
                "date": 1789516800,
                "recommendations_up": 7,
                "recommendations_down": 1
            },
            {
                "date": 1789603200,
                "recommendations_up": 15,
                "recommendations_down": 2
            },
            {
                "date": 1789689600,
                "recommendations_up": 8,
                "recommendations_down": 3
            },
            {
                "date": 1789776000,
                "recommendations_up": 12,
                "recommendations_down": 5
            },
            {
                "date": 1789862400,
                "recommendations_up": 17,
                "recommendations_down": 1
            },
            {
                "date": 1789948800,
                "recommendations_up": 8,
                "recommendations_down": 5
            },
            {
                "date": 1790035200,
                "recommendations_up": 9,
                "recommendations_down": 1
            },
            {
                "date": 1790121600,
                "recommendations_up": 8,
                "recommendations_down": 1
            },
            {
                "date": 1790208000,
                "recommendations_up": 8,
                "recommendations_down": 0
            },
            {
                "date": 1790294400,
                "recommendations_up": 13,
                "recommendations_down": 3
            },
            {
                "date": 1790380800,
                "recommendations_up": 9,
                "recommendations_down": 1
            },
            {
                "date": 1790467200,
                "recommendations_up": 6,
                "recommendations_down": 3
            },
            {
                "date": 1790553600,
                "recommendations_up": 11,
                "recommendations_down": 3
            },
            {
                "date": 1790640000,
                "recommendations_up": 12,
                "recommendations_down": 0
            },
            {
                "date": 1790726400,
                "recommendations_up": 5,
                "recommendations_down": 1
            },
            {
                "date": 1790812800,
                "recommendations_up": 7,
                "recommendations_down": 2
            },
            {
                "date": 1790899200,
                "recommendations_up": 6,
                "recommendations_down": 0
            },
            {
                "date": 1790985600,
                "recommendations_up": 6,
                "recommendations_down": 3
            },
            {
                "date": 1791072000,
                "recommendations_up": 13,
                "recommendations_down": 2
            },
            {
                "date": 1791158400,
                "recommendations_up": 10,
                "recommendations_down": 2
            },
            {
                "date": 1791244800,
                "recommendations_up": 11,
                "recommendations_down": 1
            },
            {
                "date": 1791331200,
                "recommendations_up": 9,
                "recommendations_down": 3
            },
            {
                "date": 1791417600,
                "recommendations_up": 12,
                "recommendations_down": 3
            },
            {
                "date": 1791504000,
                "recommendations_up": 0,
                "recommendations_down": 1
            }
        ]
    },
    "count_all_reviews": false,
    "expand_graph": false
}
```