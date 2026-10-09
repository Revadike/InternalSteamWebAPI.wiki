# GET /market/itemordersactivity

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/itemordersactivity`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `country` | string | No | The country code of the region (e.g. `US`) |
> | `language` | string | Yes | The language in which the response will be displayed |
> | `currency` | string | Yes | The currency in which the response will be displayed |
> | `item_nameid` | string | Yes | The NameId of the item |
> | `two_factor` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether or not the request was successful |
> | `activity[]` | array | The activity |
> | `timestamp` | number | Epoch timestamp |

## Example
```
GET https://steamcommunity.com/market/itemordersactivity?country=NL&language=english&currency=3&item_nameid=176042493&two_factor=0
```
```json
{
  "success": 1,
  "activity": [
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1c0b5c37a442a2d39f32902ec42f2e26ba6a142e.jpg\"></span><span class=\"market_ticker_name\">猪油仔张世通</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/59c6b624416737f96284f140df88facff5929e7b.jpg\"></span><span class=\"market_ticker_name\">CJ</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1c0b5c37a442a2d39f32902ec42f2e26ba6a142e.jpg\"></span><span class=\"market_ticker_name\">猪油仔张世通</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/59c6b624416737f96284f140df88facff5929e7b.jpg\"></span><span class=\"market_ticker_name\">CJ</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1cb2f12a6387e921e2c4dbad4ddeced55d7f3ac6.jpg\"></span><span class=\"market_ticker_name\">Bratishka_Michael</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/8637c2ec93ce4c21c51943d859da8eb97412d9ab.jpg\"></span><span class=\"market_ticker_name\">KarTuX</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1c0b5c37a442a2d39f32902ec42f2e26ba6a142e.jpg\"></span><span class=\"market_ticker_name\">猪油仔张世通</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/59c6b624416737f96284f140df88facff5929e7b.jpg\"></span><span class=\"market_ticker_name\">CJ</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1c0b5c37a442a2d39f32902ec42f2e26ba6a142e.jpg\"></span><span class=\"market_ticker_name\">猪油仔张世通</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/59c6b624416737f96284f140df88facff5929e7b.jpg\"></span><span class=\"market_ticker_name\">CJ</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1c0b5c37a442a2d39f32902ec42f2e26ba6a142e.jpg\"></span><span class=\"market_ticker_name\">猪油仔张世通</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/59c6b624416737f96284f140df88facff5929e7b.jpg\"></span><span class=\"market_ticker_name\">CJ</span> for $1.17</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/07935eb58c5b48279c863aa7f909bfbf4990ad00.jpg\"></span><span class=\"market_ticker_name\">MacieQGG_PL</span> created 2 buy orders for $1.15</span>\r\n</div>\r\n",
    "<div class=\"market_activity_line_item ellipsis\">\r\n\t<span><span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/53f0b9266bb33fead29956dff728d94c6dc62247.jpg\"></span><span class=\"market_ticker_name\">潘文东</span> purchased this item from <span class=\"market_ticker_avatar\"><img src=\"https://avatars.cloudflare.steamstatic.com/1867aba836ff505ea72487490b754a103da40456.jpg\"></span><span class=\"market_ticker_name\">SwIzZ|Made</span> for $1.16</span>\r\n</div>\r\n"
  ],
  "timestamp": 1681576662
}
```