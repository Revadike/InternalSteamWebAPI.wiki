# GET /api/storesearch

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/storesearch/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `term` | string | No | The Search Term |
> | `l` | string | No | Language |
> | `cc` | string | Yes | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `total` | number | The total |
> | `items[]` | array | The items |
> | `items[].type` | string | The type |
> | `items[].name` | string | The name |
> | `items[].id` | number | The unique identifier |
> | `items[].price` | object | The price |
> | `items[].price.currency` | string | The currency code |
> | `items[].price.initial` | number | The pre-discount price |
> | `items[].price.final` | number | The post-discount price |
> | `items[].tiny_image` | string | `TODO` |
> | `items[].metascore` | string | `TODO` |
> | `items[].platforms` | object | The supported platforms |
> | `items[].platforms.windows` | boolean | Whether it supports Windows |
> | `items[].platforms.mac` | boolean | Whether it supports macOS |
> | `items[].platforms.linux` | boolean | Whether it supports Linux |
> | `items[].streamingvideo` | boolean | `TODO` |

## Example
```
GET https://store.steampowered.com/api/storesearch/?term=bundle&l=english&cc=NL
```
```json
{
    "total": 10,
    "items": [
        {
            "type": "app",
            "name": "Fallout 76 - Deathclaw Pet Bundle",
            "id": 4712160,
            "price": {
                "currency": "EUR",
                "initial": 2999,
                "final": 2999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4712160/6919d42f4f991da6803673e98bdfa0f3e3262c40/capsule_231x87.jpg?t=1780927286",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        },
        {
            "type": "app",
            "name": "Fallout 76: Mojave Bundle",
            "id": 4250650,
            "price": {
                "currency": "EUR",
                "initial": 2999,
                "final": 2999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4250650/3b806931feb5c4df2a84c70681746277caf7d80f/capsule_231x87.jpg?t=1769706028",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        },
        {
            "type": "app",
            "name": "Warframe: The Shadowgrapher Bundle",
            "id": 4447640,
            "price": {
                "currency": "EUR",
                "initial": 1899,
                "final": 1899
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4447640/d4da31f4580caaf79090b2a92becb16c833f1b1d/capsule_231x87.jpg?t=1774452023",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false,
            "controller_support": "full"
        },
        {
            "type": "app",
            "name": "Destiny 2: Triumphant Rewards Silver Bundle",
            "id": 3952720,
            "price": {
                "currency": "EUR",
                "initial": 999,
                "final": 999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3952720/c995cf56d73179cb42a5f4d990e0f93159686063/capsule_231x87.jpg?t=1781194910",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        },
        {
            "type": "app",
            "name": "REMATCH - NV Infrared Bundle",
            "id": 4768770,
            "price": {
                "currency": "EUR",
                "initial": 1999,
                "final": 1999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4768770/5f56a56ebdef586fdaf2224776ece90424ad2234/capsule_231x87.jpg?t=1781104101",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false,
            "controller_support": "full"
        },
        {
            "type": "app",
            "name": "Destiny 2: Triumphant Silver Bundle",
            "id": 1745440,
            "price": {
                "currency": "EUR",
                "initial": 999,
                "final": 999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1745440/capsule_231x87.jpg?t=1729123952",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false,
            "controller_support": "full"
        },
        {
            "type": "sub",
            "name": "Alan Wake Origins Bundle",
            "id": 15407,
            "price": {
                "currency": "EUR",
                "initial": 2450,
                "final": 367
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/subs/15407/1b5cc5eeddcaf62053b4e44a16ea43b457533362/capsule_231x87.jpg?t=1768308500",
            "metascore": 0,
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        },
        {
            "type": "sub",
            "name": "Max Payne Bundle (EU)",
            "id": 604,
            "price": {
                "currency": "EUR",
                "initial": 1499,
                "final": 449
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/subs/604/capsule_231x87.jpg?t=1636055959",
            "metascore": 0,
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        },
        {
            "type": "app",
            "name": "ELDEN RING Shadow of the Erdtree Premium Bundle",
            "id": 2778590,
            "price": {
                "currency": "EUR",
                "initial": 4999,
                "final": 4999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2778590/capsule_231x87.jpg?t=1787676353",
            "metascore": "92",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false,
            "controller_support": "full"
        },
        {
            "type": "app",
            "name": "Marathon Seasonal LUX Fun//Police Bundle",
            "id": 4623170,
            "price": {
                "currency": "EUR",
                "initial": 999,
                "final": 999
            },
            "tiny_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4623170/8d1116063970b54bb02a2f9628f1e521187b0ff7/capsule_231x87.jpg?t=1780720424",
            "metascore": "",
            "platforms": {
                "windows": true,
                "mac": false,
                "linux": false
            },
            "streamingvideo": false
        }
    ]
}
```