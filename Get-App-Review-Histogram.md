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
> | `l` | string | `TODO` | Language |
> | `review_score_preference` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `results` | object | `TODO` |
> | `results.start_date` | number | `TODO` |
> | `results.end_date` | number | `TODO` |
> | `results.weeks[]` | array | `TODO` |
> | `results.rollups[]` | array | `TODO` |
> | `results.rollups[].date` | number | `TODO` |
> | `results.rollups[].recommendations_up` | number | `TODO` |
> | `results.rollups[].recommendations_down` | number | `TODO` |
> | `results.rollup_type` | string | `TODO` |
> | `results.recent[]` | array | `TODO` |
> | `results.recent[].date` | number | `TODO` |
> | `results.recent[].recommendations_up` | number | `TODO` |
> | `results.recent[].recommendations_down` | number | `TODO` |
> | `count_all_reviews` | boolean | `TODO` |
> | `expand_graph` | boolean | `TODO` |

## Example
```
GET https://store.steampowered.com/appreviewhistogram/431240?l=english&review_score_preference=1
```
```json
{
    "success": 1,
    "results": {
        "start_date": 1454112000,
        "end_date": 1630022400,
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
                "recommendations_up": 475,
                "recommendations_down": 67
            }
        ],
        "rollup_type": "month",
        "recent": [
            {
                "date": 1627516800,
                "recommendations_up": 10,
                "recommendations_down": 1
            },
            {
                "date": 1627603200,
                "recommendations_up": 26,
                "recommendations_down": 3
            },
            {
                "date": 1627689600,
                "recommendations_up": 38,
                "recommendations_down": 5
            },
            {
                "date": 1627776000,
                "recommendations_up": 46,
                "recommendations_down": 9
            },
            {
                "date": 1627862400,
                "recommendations_up": 64,
                "recommendations_down": 5
            },
            {
                "date": 1627948800,
                "recommendations_up": 23,
                "recommendations_down": 1
            },
            {
                "date": 1628035200,
                "recommendations_up": 28,
                "recommendations_down": 3
            },
            {
                "date": 1628121600,
                "recommendations_up": 19,
                "recommendations_down": 3
            },
            {
                "date": 1628208000,
                "recommendations_up": 15,
                "recommendations_down": 7
            },
            {
                "date": 1628294400,
                "recommendations_up": 21,
                "recommendations_down": 4
            },
            {
                "date": 1628380800,
                "recommendations_up": 15,
                "recommendations_down": 2
            },
            {
                "date": 1628467200,
                "recommendations_up": 10,
                "recommendations_down": 1
            },
            {
                "date": 1628553600,
                "recommendations_up": 17,
                "recommendations_down": 1
            },
            {
                "date": 1628640000,
                "recommendations_up": 15,
                "recommendations_down": 0
            },
            {
                "date": 1628726400,
                "recommendations_up": 14,
                "recommendations_down": 2
            },
            {
                "date": 1628812800,
                "recommendations_up": 6,
                "recommendations_down": 3
            },
            {
                "date": 1628899200,
                "recommendations_up": 13,
                "recommendations_down": 5
            },
            {
                "date": 1628985600,
                "recommendations_up": 21,
                "recommendations_down": 2
            },
            {
                "date": 1629072000,
                "recommendations_up": 13,
                "recommendations_down": 3
            },
            {
                "date": 1629158400,
                "recommendations_up": 6,
                "recommendations_down": 4
            },
            {
                "date": 1629244800,
                "recommendations_up": 21,
                "recommendations_down": 1
            },
            {
                "date": 1629331200,
                "recommendations_up": 12,
                "recommendations_down": 1
            },
            {
                "date": 1629417600,
                "recommendations_up": 9,
                "recommendations_down": 1
            },
            {
                "date": 1629504000,
                "recommendations_up": 16,
                "recommendations_down": 1
            },
            {
                "date": 1629590400,
                "recommendations_up": 11,
                "recommendations_down": 1
            },
            {
                "date": 1629676800,
                "recommendations_up": 8,
                "recommendations_down": 4
            },
            {
                "date": 1629763200,
                "recommendations_up": 15,
                "recommendations_down": 0
            },
            {
                "date": 1629849600,
                "recommendations_up": 13,
                "recommendations_down": 2
            },
            {
                "date": 1629936000,
                "recommendations_up": 12,
                "recommendations_down": 0
            },
            {
                "date": 1630022400,
                "recommendations_up": 12,
                "recommendations_down": 1
            }
        ]
    },
    "count_all_reviews": false,
    "expand_graph": false
}
```