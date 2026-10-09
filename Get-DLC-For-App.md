# GET /api/dlcforapp

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/dlcforapp/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `status` | number | The status code |
> | `appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `name` | string | The name |
> | `dlc[]` | array | Array of DLC Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `dlc[].id` | number | The unique identifier |
> | `dlc[].name` | string | The name |
> | `dlc[].header_image` | string | URL of the header image |
> | `dlc[].price_overview` | object | The price information |
> | `dlc[].price_overview.currency` | string | The currency code |
> | `dlc[].price_overview.initial` | number | The pre-discount price |
> | `dlc[].price_overview.final` | number | The post-discount price |
> | `dlc[].price_overview.discount_percent` | number | The discount percentage |
> | `dlc[].platforms` | object | The supported platforms |
> | `dlc[].platforms.windows` | boolean | Whether it supports Windows |
> | `dlc[].platforms.mac` | boolean | Whether it supports macOS |
> | `dlc[].platforms.linux` | boolean | Whether it supports Linux |
> | `dlc[].release_date` | object | The release date |
> | `dlc[].release_date.steam` | string | `TODO` |
> | `dlc[].release_date.mac` | string | Whether it supports macOS |
> | `dlc[].release_date.linux` | string | Whether it supports Linux |

## Example
```
GET https://store.steampowered.com/api/dlcforapp/?appid=440&cc=us&l=english
```
```json
{
    "status": 1,
    "appid": "440",
    "name": "Team Fortress 2",
    "dlc": [
        {
            "id": 629330,
            "name": "Fight Songs: The Music Of Team Fortress 2",
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/629330/header.jpg?t=1675287876",
            "price_overview": {
                "currency": "USD",
                "initial": 1299,
                "final": 1299,
                "discount_percent": 0
            },
            "platforms": {
                "windows": true,
                "mac": true,
                "linux": true
            },
            "release_date": {
                "steam": "1493937689",
                "mac": "1493937660",
                "linux": "1493937660"
            }
        }
    ]
}
```