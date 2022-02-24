# GET /api/featured

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/featured`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `f` | string | No | `TODO` |
> | `cc` | string | No | Country code |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `large_capsules[]` | array | `TODO` |
> | `large_capsules[].id` | number | `TODO` |
> | `large_capsules[].type` | number | `TODO` |
> | `large_capsules[].name` | string | `TODO` |
> | `large_capsules[].discounted` | boolean | `TODO` |
> | `large_capsules[].discount_percent` | number | `TODO` |
> | `large_capsules[].original_price` | number | `TODO` |
> | `large_capsules[].final_price` | number | `TODO` |
> | `large_capsules[].currency` | string | `TODO` |
> | `large_capsules[].large_capsule_image` | string | `TODO` |
> | `large_capsules[].small_capsule_image` | string | `TODO` |
> | `large_capsules[].windows_available` | boolean | `TODO` |
> | `large_capsules[].mac_available` | boolean | `TODO` |
> | `large_capsules[].linux_available` | boolean | `TODO` |
> | `large_capsules[].streamingvideo_available` | boolean | `TODO` |
> | `large_capsules[].header_image` | string | `TODO` |
> | `large_capsules[].controller_support` | string | `TODO` |
> | `featured_win[]` | array | `TODO` |
> | `featured_win[].id` | number | `TODO` |
> | `featured_win[].type` | number | `TODO` |
> | `featured_win[].name` | string | `TODO` |
> | `featured_win[].discounted` | boolean | `TODO` |
> | `featured_win[].discount_percent` | number | `TODO` |
> | `featured_win[].original_price` | number | `TODO` |
> | `featured_win[].final_price` | number | `TODO` |
> | `featured_win[].currency` | string | `TODO` |
> | `featured_win[].large_capsule_image` | string | `TODO` |
> | `featured_win[].small_capsule_image` | string | `TODO` |
> | `featured_win[].windows_available` | boolean | `TODO` |
> | `featured_win[].mac_available` | boolean | `TODO` |
> | `featured_win[].linux_available` | boolean | `TODO` |
> | `featured_win[].streamingvideo_available` | boolean | `TODO` |
> | `featured_win[].discount_expiration` | number | `TODO` |
> | `featured_win[].header_image` | string | `TODO` |
> | `featured_win[].controller_support` | string | `TODO` |
> | `featured_mac[]` | array | `TODO` |
> | `featured_mac[].id` | number | `TODO` |
> | `featured_mac[].type` | number | `TODO` |
> | `featured_mac[].name` | string | `TODO` |
> | `featured_mac[].discounted` | boolean | `TODO` |
> | `featured_mac[].discount_percent` | number | `TODO` |
> | `featured_mac[].original_price` | object | `TODO` |
> | `featured_mac[].final_price` | number | `TODO` |
> | `featured_mac[].currency` | string | `TODO` |
> | `featured_mac[].large_capsule_image` | string | `TODO` |
> | `featured_mac[].small_capsule_image` | string | `TODO` |
> | `featured_mac[].windows_available` | boolean | `TODO` |
> | `featured_mac[].mac_available` | boolean | `TODO` |
> | `featured_mac[].linux_available` | boolean | `TODO` |
> | `featured_mac[].streamingvideo_available` | boolean | `TODO` |
> | `featured_mac[].header_image` | string | `TODO` |
> | `featured_linux[]` | array | `TODO` |
> | `featured_linux[].id` | number | `TODO` |
> | `featured_linux[].type` | number | `TODO` |
> | `featured_linux[].name` | string | `TODO` |
> | `featured_linux[].discounted` | boolean | `TODO` |
> | `featured_linux[].discount_percent` | number | `TODO` |
> | `featured_linux[].original_price` | number | `TODO` |
> | `featured_linux[].final_price` | number | `TODO` |
> | `featured_linux[].currency` | string | `TODO` |
> | `featured_linux[].large_capsule_image` | string | `TODO` |
> | `featured_linux[].small_capsule_image` | string | `TODO` |
> | `featured_linux[].windows_available` | boolean | `TODO` |
> | `featured_linux[].mac_available` | boolean | `TODO` |
> | `featured_linux[].linux_available` | boolean | `TODO` |
> | `featured_linux[].streamingvideo_available` | boolean | `TODO` |
> | `featured_linux[].header_image` | string | `TODO` |
> | `featured_linux[].controller_support` | string | `TODO` |
> | `layout` | string | `TODO` |
> | `status` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/api/featured
```
```json
{
    "large_capsules": [
        {
            "id": 21477,
            "type": 2,
            "name": "Zombie Army 4/ Left 4 Dead Bundle",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 5818,
            "final_price": 4654,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/21477/m523y3v9o3bpk2q7/capsule_616x353.jpg?t=1624380677",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/21477/m523y3v9o3bpk2q7/capsule_184x69.jpg?t=1624380677",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/bundles/21477/m523y3v9o3bpk2q7/header_ratio.jpg?t=1624380677",
            "controller_support": "full"
        }
    ],
    "featured_win": [
        {
            "id": 1143810,
            "type": 0,
            "name": "Black Skylands",
            "discounted": true,
            "discount_percent": 20,
            "original_price": 1679,
            "final_price": 1343,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_616x353.jpg?t=1625848437",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_184x69.jpg?t=1625848437",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1626454800,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/header.jpg?t=1625848437",
            "controller_support": "full"
        },
        {
            "id": 1418100,
            "type": 0,
            "name": "Swords of Legends Online",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 3999,
            "final_price": 3999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1418100/capsule_616x353.jpg?t=1625843277",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1418100/capsule_184x69.jpg?t=1625843277",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1418100/header.jpg?t=1625843277"
        },
        {
            "id": 1277400,
            "type": 0,
            "name": "Monster Hunter Stories 2: Wings of Ruin",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 5999,
            "final_price": 5999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1277400/capsule_616x353.jpg?t=1625865344",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1277400/capsule_184x69.jpg?t=1625865344",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1277400/header.jpg?t=1625865344",
            "controller_support": "full"
        },
        {
            "id": 1170060,
            "type": 0,
            "name": "Boomerang X",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 1999,
            "final_price": 1999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1170060/capsule_616x353.jpg?t=1625760233",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1170060/capsule_184x69.jpg?t=1625760233",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1170060/header.jpg?t=1625760233",
            "controller_support": "full"
        },
        {
            "id": 1600530,
            "type": 0,
            "name": "3D Aim Trainer",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1600530/capsule_616x353.jpg?t=1625726746",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1600530/capsule_184x69.jpg?t=1625726746",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1600530/header.jpg?t=1625726746"
        },
        {
            "id": 1596380,
            "type": 0,
            "name": "Norega",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596380/capsule_616x353.jpg?t=1625561145",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596380/capsule_184x69.jpg?t=1625561145",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596380/header.jpg?t=1625561145"
        },
        {
            "id": 1671340,
            "type": 0,
            "name": "Fears to Fathom - Home Alone",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1671340/capsule_616x353.jpg?t=1625679881",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1671340/capsule_184x69.jpg?t=1625679881",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1671340/header.jpg?t=1625679881"
        },
        {
            "id": 1388880,
            "type": 0,
            "name": "Doki Doki Literature Club Plus!",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 1249,
            "final_price": 1249,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1388880/capsule_616x353.jpg?t=1625791345",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1388880/capsule_184x69.jpg?t=1625791345",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1388880/header.jpg?t=1625791345"
        },
        {
            "id": 1463730,
            "type": 0,
            "name": "Arid",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1463730/capsule_616x353.jpg?t=1625410509",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1463730/capsule_184x69.jpg?t=1625410509",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1463730/header.jpg?t=1625410509"
        },
        {
            "id": 1432860,
            "type": 0,
            "name": "Sun Haven",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1432860/capsule_616x353.jpg?t=1625855061",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1432860/capsule_184x69.jpg?t=1625855061",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1432860/header.jpg?t=1625855061"
        }
    ],
    "featured_mac": [
        {
            "id": 1614730,
            "type": 0,
            "name": "TM - Prologue",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1614730/capsule_616x353.jpg?t=1625465425",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1614730/capsule_184x69.jpg?t=1625465425",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1614730/header.jpg?t=1625465425"
        },
        {
            "id": 252870,
            "type": 0,
            "name": "PULSAR: Lost Colony",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/capsule_616x353.jpg?t=1624378806",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/capsule_184x69.jpg?t=1624378806",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/header.jpg?t=1624378806",
            "controller_support": "full"
        },
        {
            "id": 1076200,
            "type": 0,
            "name": "Roguebook",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2499,
            "final_price": 2499,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1076200/capsule_616x353.jpg?t=1625836705",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1076200/capsule_184x69.jpg?t=1625836705",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1076200/header.jpg?t=1625836705"
        },
        {
            "id": 763890,
            "type": 0,
            "name": "Wildermyth",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/capsule_616x353.jpg?t=1624996035",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/capsule_184x69.jpg?t=1624996035",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/header.jpg?t=1624996035"
        },
        {
            "id": 895620,
            "type": 0,
            "name": "Spellcaster University",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/895620/capsule_616x353.jpg?t=1623829039",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/895620/capsule_184x69.jpg?t=1623829039",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/895620/header.jpg?t=1623829039"
        },
        {
            "id": 1647160,
            "type": 0,
            "name": "Deepest Sword",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1647160/capsule_616x353.jpg?t=1624208644",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1647160/capsule_184x69.jpg?t=1624208644",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1647160/header.jpg?t=1624208644"
        },
        {
            "id": 1625450,
            "type": 0,
            "name": "Muck",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/capsule_616x353.jpg?t=1625163481",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/capsule_184x69.jpg?t=1625163481",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/header.jpg?t=1625163481"
        },
        {
            "id": 848450,
            "type": 0,
            "name": "Subnautica: Below Zero",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2999,
            "final_price": 2999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/capsule_616x353.jpg?t=1625546902",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/capsule_184x69.jpg?t=1625546902",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/header.jpg?t=1625546902",
            "controller_support": "full"
        },
        {
            "id": 848450,
            "type": 0,
            "name": "Subnautica: Below Zero",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2999,
            "final_price": 2999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/capsule_616x353.jpg?t=1625546902",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/capsule_184x69.jpg?t=1625546902",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/848450/header.jpg?t=1625546902",
            "controller_support": "full"
        },
        {
            "id": 1568590,
            "type": 0,
            "name": "Goose Goose Duck",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1568590/capsule_616x353.jpg?t=1623806471",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1568590/capsule_184x69.jpg?t=1623806471",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1568590/header.jpg?t=1623806471"
        }
    ],
    "featured_linux": [
        {
            "id": 252870,
            "type": 0,
            "name": "PULSAR: Lost Colony",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/capsule_616x353.jpg?t=1624378806",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/capsule_184x69.jpg?t=1624378806",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/252870/header.jpg?t=1624378806",
            "controller_support": "full"
        },
        {
            "id": 763890,
            "type": 0,
            "name": "Wildermyth",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2099,
            "final_price": 2099,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/capsule_616x353.jpg?t=1624996035",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/capsule_184x69.jpg?t=1624996035",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/763890/header.jpg?t=1624996035"
        },
        {
            "id": 1625450,
            "type": 0,
            "name": "Muck",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/capsule_616x353.jpg?t=1625163481",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/capsule_184x69.jpg?t=1625163481",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1625450/header.jpg?t=1625163481"
        },
        {
            "id": 1502660,
            "type": 0,
            "name": "Untrusted",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1502660/capsule_616x353.jpg?t=1623085152",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1502660/capsule_184x69.jpg?t=1623085152",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1502660/header.jpg?t=1623085152"
        },
        {
            "id": 483330,
            "type": 0,
            "name": "X3: Farnham's Legacy",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/483330/capsule_616x353.jpg?t=1625826334",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/483330/capsule_184x69.jpg?t=1625826334",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/483330/header.jpg?t=1625826334",
            "controller_support": "full"
        },
        {
            "id": 885970,
            "type": 0,
            "name": "Total War: ROME REMASTERED",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2999,
            "final_price": 2999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/885970/capsule_616x353.jpg?t=1622505859",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/885970/capsule_184x69.jpg?t=1622505859",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/885970/header.jpg?t=1622505859"
        },
        {
            "id": 1255980,
            "type": 0,
            "name": "Portal Reloaded",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1255980/capsule_616x353.jpg?t=1620057393",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1255980/capsule_184x69.jpg?t=1620057393",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1255980/header.jpg?t=1620057393"
        },
        {
            "id": 1536610,
            "type": 0,
            "name": "OpenTTD",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536610/capsule_616x353.jpg?t=1619000322",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536610/capsule_184x69.jpg?t=1619000322",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536610/header.jpg?t=1619000322"
        },
        {
            "id": 1574000,
            "type": 0,
            "name": "Industry Idle",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1574000/capsule_616x353.jpg?t=1623002838",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1574000/capsule_184x69.jpg?t=1623002838",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1574000/header.jpg?t=1623002838"
        },
        {
            "id": 1455660,
            "type": 0,
            "name": "Out of the Park Baseball 22",
            "discounted": true,
            "discount_percent": 50,
            "original_price": 3999,
            "final_price": 1999,
            "currency": "EUR",
            "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455660/capsule_616x353.jpg?t=1624588329",
            "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455660/capsule_184x69.jpg?t=1624588329",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1626886800,
            "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455660/header.jpg?t=1624588329"
        }
    ],
    "layout": "defcon1",
    "status": 1
}
```