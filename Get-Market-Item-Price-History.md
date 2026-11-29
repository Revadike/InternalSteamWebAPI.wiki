# GET /market/actions (QueryPriceHistory)

Returns the daily median price and purchase count for an item.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | Always `QueryPriceHistory` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[1]` | string | Yes | The market hash name or bucket ID of the item |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.ecurrency` | number | The currency code |
> | `data.prices[]` | array | The price history |
> | `data.prices[].time` | number | Unix timestamp of the day |
> | `data.prices[].price_median` | number | The median sale price |
> | `data.prices[].purchases` | number | The number of purchases |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryPriceHistory&qp=%5B5045040%2C%22Mythic%20Egg%22%5D
```
```json
{
    "data": {
        "ecurrency": 1,
        "prices": [
            {
                "time": 1795676400,
                "price_median": 3.0526862144470215,
                "purchases": 10
            },
            {
                "time": 1795680000,
                "price_median": 2.74074649810791,
                "purchases": 8
            },
            {
                "time": 1795683600,
                "price_median": 4.661503314971924,
                "purchases": 2
            },
            {
                "time": 1795694400,
                "price_median": 3.276979446411133,
                "purchases": 1
            },
            {
                "time": 1795701600,
                "price_median": 3.1292788982391357,
                "purchases": 5
            },
            {
                "time": 1795705200,
                "price_median": 3.7238402366638184,
                "purchases": 3
            },
            {
                "time": 1795708800,
                "price_median": 4.973633289337158,
                "purchases": 4
            },
            {
                "time": 1795719600,
                "price_median": 5.840000152587891,
                "purchases": 1
            },
            {
                "time": 1795726800,
                "price_median": 5.031652927398682,
                "purchases": 1
            },
            {
                "time": 1795730400,
                "price_median": 5.746874809265137,
                "purchases": 2
            },
            {
                "time": 1795734000,
                "price_median": 4.526700019836426,
                "purchases": 2
            },
            {
                "time": 1795737600,
                "price_median": 4.467118740081787,
                "purchases": 1
            },
            {
                "time": 1795741200,
                "price_median": 5.585345268249512,
                "purchases": 2
            },
            {
                "time": 1795744800,
                "price_median": 5.344455718994141,
                "purchases": 3
            },
            {
                "time": 1795748400,
                "price_median": 4.474578380584717,
                "purchases": 6
            },
            {
                "time": 1795752000,
                "price_median": 4.015044689178467,
                "purchases": 10
            },
            {
                "time": 1795755600,
                "price_median": 4.207939624786377,
                "purchases": 7
            },
            {
                "time": 1795759200,
                "price_median": 2.8271396160125732,
                "purchases": 10
            },
            {
                "time": 1795762800,
                "price_median": 3.4333808422088623,
                "purchases": 5
            },
            {
                "time": 1795766400,
                "price_median": 2.976093053817749,
                "purchases": 7
            },
            {
                "time": 1795770000,
                "price_median": 3.276979446411133,
                "purchases": 9
            },
            {
                "time": 1795773600,
                "price_median": 2.8301186561584473,
                "purchases": 6
            },
            {
                "time": 1795777200,
                "price_median": 2.502420663833618,
                "purchases": 13
            },
            {
                "time": 1795780800,
                "price_median": 2.812244176864624,
                "purchases": 11
            },
            {
                "time": 1795784400,
                "price_median": 2.2328145503997803,
                "purchases": 11
            },
            {
                "time": 1795788000,
                "price_median": 1.7874433994293213,
                "purchases": 9
            },
            {
                "time": 1795791600,
                "price_median": 1.6355106830596924,
                "purchases": 8
            },
            {
                "time": 1795795200,
                "price_median": 1.7531840801239014,
                "purchases": 11
            },
            {
                "time": 1795798800,
                "price_median": 1.684098482131958,
                "purchases": 6
            },
            {
                "time": 1795802400,
                "price_median": 1.128798007965088,
                "purchases": 3
            },
            {
                "time": 1795806000,
                "price_median": 1.564012885093689,
                "purchases": 1
            },
            {
                "time": 1795809600,
                "price_median": 1.0598158836364746,
                "purchases": 1
            },
            {
                "time": 1795813200,
                "price_median": 1.1974085569381714,
                "purchases": 4
            },
            {
                "time": 1795816800,
                "price_median": 1.4317216873168945,
                "purchases": 7
            },
            {
                "time": 1795820400,
                "price_median": 1.2613085508346558,
                "purchases": 6
            },
            {
                "time": 1795824000,
                "price_median": 1.4602296352386475,
                "purchases": 18
            },
            {
                "time": 1795827600,
                "price_median": 1.558356761932373,
                "purchases": 13
            },
            {
                "time": 1795831200,
                "price_median": 1.7887834310531616,
                "purchases": 7
            },
            {
                "time": 1795834800,
                "price_median": 1.790769338607788,
                "purchases": 5
            },
            {
                "time": 1795838400,
                "price_median": 1.4406605958938599,
                "purchases": 7
            },
            {
                "time": 1795842000,
                "price_median": 1.5330297946929932,
                "purchases": 8
            },
            {
                "time": 1795845600,
                "price_median": 1.46854829788208,
                "purchases": 12
            },
            {
                "time": 1795849200,
                "price_median": 1.308811068534851,
                "purchases": 10
            },
            {
                "time": 1795852800,
                "price_median": 1.080122947692871,
                "purchases": 11
            },
            {
                "time": 1795856400,
                "price_median": 1.132266879081726,
                "purchases": 11
            },
            {
                "time": 1795860000,
                "price_median": 1.0129940509796143,
                "purchases": 10
            },
            {
                "time": 1795863600,
                "price_median": 1.118198037147522,
                "purchases": 6
            },
            {
                "time": 1795867200,
                "price_median": 1.2067581415176392,
                "purchases": 14
            },
            {
                "time": 1795870800,
                "price_median": 1.20432448387146,
                "purchases": 10
            },
            {
                "time": 1795874400,
                "price_median": 1.1516345739364624,
                "purchases": 7
            },
            {
                "time": 1795878000,
                "price_median": 1.1487820148468018,
                "purchases": 7
            },
            {
                "time": 1795881600,
                "price_median": 1.115878701210022,
                "purchases": 6
            },
            {
                "time": 1795885200,
                "price_median": 1.0413875579833984,
                "purchases": 3
            },
            {
                "time": 1795888800,
                "price_median": 0.817913830280304,
                "purchases": 4
            },
            {
                "time": 1795892400,
                "price_median": 0.8894354104995728,
                "purchases": 9
            },
            {
                "time": 1795896000,
                "price_median": 0.7896071672439575,
                "purchases": 6
            },
            {
                "time": 1795899600,
                "price_median": 0.9341201782226562,
                "purchases": 3
            },
            {
                "time": 1795903200,
                "price_median": 0.7821580767631531,
                "purchases": 1
            },
            {
                "time": 1795906800,
                "price_median": 0.8171688914299011,
                "purchases": 12
            },
            {
                "time": 1795910400,
                "price_median": 0.774590015411377,
                "purchases": 14
            },
            {
                "time": 1795914000,
                "price_median": 0.5959299206733704,
                "purchases": 13
            },
            {
                "time": 1795917600,
                "price_median": 0.5616639256477356,
                "purchases": 21
            },
            {
                "time": 1795921200,
                "price_median": 0.6734008193016052,
                "purchases": 19
            },
            {
                "time": 1795924800,
                "price_median": 0.7699999809265137,
                "purchases": 11
            },
            {
                "time": 1795928400,
                "price_median": 0.6406247019767761,
                "purchases": 14
            },
            {
                "time": 1795932000,
                "price_median": 0.6689313650131226,
                "purchases": 15
            },
            {
                "time": 1795935600,
                "price_median": 0.6275767087936401,
                "purchases": 8
            },
            {
                "time": 1795939200,
                "price_median": 0.5817765593528748,
                "purchases": 24
            },
            {
                "time": 1795942800,
                "price_median": 0.4737643003463745,
                "purchases": 23
            },
            {
                "time": 1795946400,
                "price_median": 0.5616639256477356,
                "purchases": 15
            },
            {
                "time": 1795950000,
                "price_median": 0.5542148351669312,
                "purchases": 17
            },
            {
                "time": 1795953600,
                "price_median": 0.4821603298187256,
                "purchases": 12
            },
            {
                "time": 1795957200,
                "price_median": 0.47833260893821716,
                "purchases": 37
            },
            {
                "time": 1795960800,
                "price_median": 0.5214386582374573,
                "purchases": 15
            },
            {
                "time": 1795964400,
                "price_median": 0.5050505995750427,
                "purchases": 24
            },
            {
                "time": 1795968000,
                "price_median": 0.49164217710494995,
                "purchases": 17
            },
            {
                "time": 1795971600,
                "price_median": 0.440988153219223,
                "purchases": 7
            },
            {
                "time": 1795975200,
                "price_median": 0.41566112637519836,
                "purchases": 8
            },
            {
                "time": 1795978800,
                "price_median": 0.41572320461273193,
                "purchases": 8
            },
            {
                "time": 1795982400,
                "price_median": 0.41864079236984253,
                "purchases": 14
            }
        ]
    }
}
```
