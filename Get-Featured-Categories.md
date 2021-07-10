# GET /api/featuredcategories
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/featuredcategories`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `trailer` | string | No | `TODO` |
> | `extra` | string | No | `TODO` |
> | `cc` | string | No | The country code |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `0` | object | `TODO` |
> | `0.id` | string | `TODO` |
> | `0.name` | string | `TODO` |
> | `0.items[]` | array | `TODO` |
> | `0.items[].name` | string | `TODO` |
> | `0.items[].header_image` | string | `TODO` |
> | `0.items[].body` | string | `TODO` |
> | `0.items[].url` | string | `TODO` |
> | `1` | object | `TODO` |
> | `1.id` | string | `TODO` |
> | `1.name` | string | `TODO` |
> | `1.items[]` | array | `TODO` |
> | `1.items[].name` | string | `TODO` |
> | `1.items[].header_image` | string | `TODO` |
> | `1.items[].body` | string | `TODO` |
> | `1.items[].url` | string | `TODO` |
> | `2` | object | `TODO` |
> | `2.id` | string | `TODO` |
> | `2.name` | string | `TODO` |
> | `2.items[]` | array | `TODO` |
> | `2.items[].name` | string | `TODO` |
> | `2.items[].header_image` | string | `TODO` |
> | `2.items[].body` | string | `TODO` |
> | `2.items[].url` | string | `TODO` |
> | `3` | object | `TODO` |
> | `3.id` | string | `TODO` |
> | `3.name` | string | `TODO` |
> | `3.items[]` | array | `TODO` |
> | `3.items[].name` | string | `TODO` |
> | `3.items[].header_image` | string | `TODO` |
> | `3.items[].body` | string | `TODO` |
> | `3.items[].url` | string | `TODO` |
> | `4` | object | `TODO` |
> | `4.id` | string | `TODO` |
> | `4.name` | string | `TODO` |
> | `4.items[]` | array | `TODO` |
> | `4.items[].name` | string | `TODO` |
> | `4.items[].header_image` | string | `TODO` |
> | `4.items[].body` | string | `TODO` |
> | `4.items[].url` | string | `TODO` |
> | `5` | object | `TODO` |
> | `5.id` | string | `TODO` |
> | `5.name` | string | `TODO` |
> | `5.items[]` | array | `TODO` |
> | `5.items[].id` | number | `TODO` |
> | `5.items[].type` | number | `TODO` |
> | `5.items[].discounted` | boolean | `TODO` |
> | `5.items[].currency` | string | `TODO` |
> | `5.items[].original_price` | number | `TODO` |
> | `5.items[].final_price` | number | `TODO` |
> | `5.items[].discount_percent` | number | `TODO` |
> | `5.items[].name` | string | `TODO` |
> | `5.items[].header_image` | string | `TODO` |
> | `5.items[].purchase_package` | number | `TODO` |
> | `specials` | object | `TODO` |
> | `specials.id` | string | `TODO` |
> | `specials.name` | string | `TODO` |
> | `specials.items[]` | array | `TODO` |
> | `specials.items[].id` | number | `TODO` |
> | `specials.items[].type` | number | `TODO` |
> | `specials.items[].name` | string | `TODO` |
> | `specials.items[].discounted` | boolean | `TODO` |
> | `specials.items[].discount_percent` | number | `TODO` |
> | `specials.items[].original_price` | number | `TODO` |
> | `specials.items[].final_price` | number | `TODO` |
> | `specials.items[].currency` | string | `TODO` |
> | `specials.items[].large_capsule_image` | string | `TODO` |
> | `specials.items[].small_capsule_image` | string | `TODO` |
> | `specials.items[].windows_available` | boolean | `TODO` |
> | `specials.items[].mac_available` | boolean | `TODO` |
> | `specials.items[].linux_available` | boolean | `TODO` |
> | `specials.items[].streamingvideo_available` | boolean | `TODO` |
> | `specials.items[].discount_expiration` | number | `TODO` |
> | `specials.items[].header_image` | string | `TODO` |
> | `specials.items[].controller_support` | string | `TODO` |
> | `coming_soon` | object | `TODO` |
> | `coming_soon.id` | string | `TODO` |
> | `coming_soon.name` | string | `TODO` |
> | `coming_soon.items[]` | array | `TODO` |
> | `coming_soon.items[].id` | number | `TODO` |
> | `coming_soon.items[].type` | number | `TODO` |
> | `coming_soon.items[].name` | string | `TODO` |
> | `coming_soon.items[].discounted` | boolean | `TODO` |
> | `coming_soon.items[].discount_percent` | number | `TODO` |
> | `coming_soon.items[].original_price` | object | `TODO` |
> | `coming_soon.items[].final_price` | number | `TODO` |
> | `coming_soon.items[].currency` | string | `TODO` |
> | `coming_soon.items[].large_capsule_image` | string | `TODO` |
> | `coming_soon.items[].small_capsule_image` | string | `TODO` |
> | `coming_soon.items[].windows_available` | boolean | `TODO` |
> | `coming_soon.items[].mac_available` | boolean | `TODO` |
> | `coming_soon.items[].linux_available` | boolean | `TODO` |
> | `coming_soon.items[].streamingvideo_available` | boolean | `TODO` |
> | `coming_soon.items[].header_image` | string | `TODO` |
> | `top_sellers` | object | `TODO` |
> | `top_sellers.id` | string | `TODO` |
> | `top_sellers.name` | string | `TODO` |
> | `top_sellers.items[]` | array | `TODO` |
> | `top_sellers.items[].id` | number | `TODO` |
> | `top_sellers.items[].type` | number | `TODO` |
> | `top_sellers.items[].name` | string | `TODO` |
> | `top_sellers.items[].discounted` | boolean | `TODO` |
> | `top_sellers.items[].discount_percent` | number | `TODO` |
> | `top_sellers.items[].original_price` | number | `TODO` |
> | `top_sellers.items[].final_price` | number | `TODO` |
> | `top_sellers.items[].currency` | string | `TODO` |
> | `top_sellers.items[].large_capsule_image` | string | `TODO` |
> | `top_sellers.items[].small_capsule_image` | string | `TODO` |
> | `top_sellers.items[].windows_available` | boolean | `TODO` |
> | `top_sellers.items[].mac_available` | boolean | `TODO` |
> | `top_sellers.items[].linux_available` | boolean | `TODO` |
> | `top_sellers.items[].streamingvideo_available` | boolean | `TODO` |
> | `top_sellers.items[].header_image` | string | `TODO` |
> | `new_releases` | object | `TODO` |
> | `new_releases.id` | string | `TODO` |
> | `new_releases.name` | string | `TODO` |
> | `new_releases.items[]` | array | `TODO` |
> | `new_releases.items[].id` | number | `TODO` |
> | `new_releases.items[].type` | number | `TODO` |
> | `new_releases.items[].name` | string | `TODO` |
> | `new_releases.items[].discounted` | boolean | `TODO` |
> | `new_releases.items[].discount_percent` | number | `TODO` |
> | `new_releases.items[].original_price` | number | `TODO` |
> | `new_releases.items[].final_price` | number | `TODO` |
> | `new_releases.items[].currency` | string | `TODO` |
> | `new_releases.items[].large_capsule_image` | string | `TODO` |
> | `new_releases.items[].small_capsule_image` | string | `TODO` |
> | `new_releases.items[].windows_available` | boolean | `TODO` |
> | `new_releases.items[].mac_available` | boolean | `TODO` |
> | `new_releases.items[].linux_available` | boolean | `TODO` |
> | `new_releases.items[].streamingvideo_available` | boolean | `TODO` |
> | `new_releases.items[].header_image` | string | `TODO` |
> | `new_releases.items[].controller_support` | string | `TODO` |
> | `genres` | object | `TODO` |
> | `genres.id` | string | `TODO` |
> | `genres.name` | string | `TODO` |
> | `trailerslideshow` | object | `TODO` |
> | `trailerslideshow.id` | string | `TODO` |
> | `trailerslideshow.name` | string | `TODO` |
> | `status` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/api/featuredcategories
```
```json
{
    "0": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Weekend Deal",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/spotlights/ea411689502ed4d7f59a87b6/spotlight_image_english.jpg?t=1625165793",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/1066780/Transport_Fever_2/"
            }
        ]
    },
    "1": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Free Weekend",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/spotlights/ae34cb2cf2bac20fcb7170b6/spotlight_image_english.jpg?t=1625091565",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/381210/Dead_by_Daylight/"
            }
        ]
    },
    "2": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Weekend Deal",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/spotlights/c6fedc9815a158f93f671380/spotlight_image_english.jpg?t=1625240710",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/sale/resident-evil"
            }
        ]
    },
    "3": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Free Weekend",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/spotlights/f767f6f90766aba81e9327e4/spotlight_image_english.jpg?t=1625691109",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/646910/The_Crew_2/"
            }
        ]
    },
    "4": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Weekend Deal",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/spotlights/5e8991ec5dda398987ec434b/spotlight_image_english.jpg?t=1625664815",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/578080/PLAYERUNKNOWNS_BATTLEGROUNDS/"
            }
        ]
    },
    "5": {
        "id": "cat_dailydeal",
        "name": "Daily Deal",
        "items": [
            {
                "id": 803050,
                "type": 0,
                "discounted": true,
                "currency": "EUR",
                "original_price": 2999,
                "final_price": 2009,
                "discount_percent": 33,
                "name": "Per Aspera",
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/803050/header.jpg?t=1625871234",
                "purchase_package": 244484
            }
        ]
    },
    "specials": {
        "id": "cat_specials",
        "name": "Specials",
        "items": [
            {
                "id": 124923,
                "type": 1,
                "name": "The Witcher 3: Wild Hunt - Game of the Year Edition",
                "discounted": true,
                "discount_percent": 80,
                "original_price": 4999,
                "final_price": 999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/subs/124923/capsule_616x353.jpg?t=1622084756",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/subs/124923/capsule_184x69.jpg?t=1622084756",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1625940000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/subs/124923/header_ratio.jpg?t=1622084756",
                "controller_support": "full"
            },
            {
                "id": 1263850,
                "type": 0,
                "name": "Football Manager 2021",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 5499,
                "final_price": 2749,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/capsule_616x353.jpg?t=1612352842",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/capsule_184x69.jpg?t=1612352842",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626109200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/header.jpg?t=1612352842"
            },
            {
                "id": 1143810,
                "type": 0,
                "name": "Black Skylands",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1679,
                "final_price": 1511,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_616x353.jpg?t=1625848437",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_184x69.jpg?t=1625848437",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454828,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/header.jpg?t=1625848437",
                "controller_support": "full"
            },
            {
                "id": 1066780,
                "type": 0,
                "name": "Transport Fever 2",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 3999,
                "final_price": 1999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1066780/capsule_616x353.jpg?t=1614103491",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1066780/capsule_184x69.jpg?t=1614103491",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626109200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1066780/header.jpg?t=1614103491"
            },
            {
                "id": 883710,
                "type": 0,
                "name": "Resident Evil 2",
                "discounted": true,
                "discount_percent": 60,
                "original_price": 3999,
                "final_price": 1599,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/883710/capsule_616x353.jpg?t=1608602727",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/883710/capsule_184x69.jpg?t=1608602727",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626886800,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/883710/header.jpg?t=1608602727",
                "controller_support": "full"
            },
            {
                "id": 952060,
                "type": 0,
                "name": "Resident Evil 3",
                "discounted": true,
                "discount_percent": 67,
                "original_price": 5999,
                "final_price": 1979,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/952060/capsule_616x353.jpg?t=1614737794",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/952060/capsule_184x69.jpg?t=1614737794",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626886800,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/952060/header.jpg?t=1614737794",
                "controller_support": "full"
            },
            {
                "id": 381210,
                "type": 0,
                "name": "Dead by Daylight",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 1999,
                "final_price": 1199,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/381210/capsule_616x353.jpg?t=1625785823",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/381210/capsule_184x69.jpg?t=1625785823",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626282000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/381210/header.jpg?t=1625785823",
                "controller_support": "full"
            },
            {
                "id": 646910,
                "type": 0,
                "name": "The Crew™ 2",
                "discounted": true,
                "discount_percent": 80,
                "original_price": 4999,
                "final_price": 999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/646910/capsule_616x353.jpg?t=1625824717",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/646910/capsule_184x69.jpg?t=1625824717",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626109200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/646910/header.jpg?t=1625824717"
            },
            {
                "id": 1366540,
                "type": 0,
                "name": "Dyson Sphere Program",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1679,
                "final_price": 1511,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1366540/capsule_616x353.jpg?t=1625570661",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1366540/capsule_184x69.jpg?t=1625570661",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626368400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1366540/header.jpg?t=1625570661"
            },
            {
                "id": 686810,
                "type": 0,
                "name": "Hell Let Loose",
                "discounted": true,
                "discount_percent": 25,
                "original_price": 2999,
                "final_price": 2249,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/686810/capsule_616x353.jpg?t=1625046836",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/686810/capsule_184x69.jpg?t=1625046836",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626368400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/686810/header.jpg?t=1625046836"
            }
        ]
    },
    "coming_soon": {
        "id": "cat_comingsoon",
        "name": "Coming Soon",
        "items": [
            {
                "id": 1689860,
                "type": 0,
                "name": "代号608&lt;CODE 608&gt; Demo",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1689860/capsule_616x353.jpg?t=1625923079",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1689860/capsule_184x69.jpg?t=1625923079",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1689860/header.jpg?t=1625923079"
            },
            {
                "id": 1525810,
                "type": 0,
                "name": "BoomXR",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1525810/capsule_616x353.jpg?t=1625867838",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1525810/capsule_184x69.jpg?t=1625867838",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1525810/header.jpg?t=1625867838"
            },
            {
                "id": 1673620,
                "type": 0,
                "name": "Rhythmetallic",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1673620/capsule_616x353.jpg?t=1625650069",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1673620/capsule_184x69.jpg?t=1625650069",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1673620/header.jpg?t=1625650069"
            },
            {
                "id": 1675430,
                "type": 0,
                "name": "Kensei",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675430/capsule_616x353.jpg?t=1624815913",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675430/capsule_184x69.jpg?t=1624815913",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675430/header.jpg?t=1624815913"
            },
            {
                "id": 1674100,
                "type": 0,
                "name": "Subject 95",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1674100/capsule_616x353.jpg?t=1624652941",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1674100/capsule_184x69.jpg?t=1624652941",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1674100/header.jpg?t=1624652941"
            },
            {
                "id": 1680300,
                "type": 0,
                "name": "Spades",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1680300/capsule_616x353.jpg?t=1625692937",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1680300/capsule_184x69.jpg?t=1625692937",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1680300/header.jpg?t=1625692937"
            },
            {
                "id": 1662690,
                "type": 0,
                "name": "Twin Stones: The Journey of Bukka",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1662690/capsule_616x353.jpg?t=1625060175",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1662690/capsule_184x69.jpg?t=1625060175",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1662690/header.jpg?t=1625060175"
            },
            {
                "id": 1630880,
                "type": 0,
                "name": "Sweeping the Ruins",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630880/capsule_616x353.jpg?t=1625198589",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630880/capsule_184x69.jpg?t=1625198589",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630880/header.jpg?t=1625198589",
                "controller_support": "full"
            },
            {
                "id": 1591500,
                "type": 0,
                "name": "猫头鹰和灯塔",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1591500/capsule_616x353.jpg?t=1625541210",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1591500/capsule_184x69.jpg?t=1625541210",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1591500/header.jpg?t=1625541210"
            },
            {
                "id": 1675140,
                "type": 0,
                "name": "Reminiscence",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675140/capsule_616x353.jpg?t=1624679178",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675140/capsule_184x69.jpg?t=1624679178",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1675140/header.jpg?t=1624679178"
            }
        ]
    },
    "top_sellers": {
        "id": "cat_topsellers",
        "name": "Top Sellers",
        "items": [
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
                "id": 1134570,
                "type": 0,
                "name": "F1® 2021",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 5999,
                "final_price": 5999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1134570/capsule_616x353.jpg?t=1625849641",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1134570/capsule_184x69.jpg?t=1625849641",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1134570/header.jpg?t=1625849641",
                "controller_support": "full"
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
                "id": 354231,
                "type": 1,
                "name": "Valve Index VR Kit",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 107900,
                "final_price": 107900,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/subs/354231/capsule_616x353.jpg?t=1623444641",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/subs/354231/capsule_184x69.jpg?t=1623444641",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/subs/354231/header_ratio.jpg?t=1623444641",
                "headline": "Get it now!"
            },
            {
                "id": 12218,
                "type": 2,
                "name": "Sid Meier's Civilization VI : Platinum Edition",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 16791,
                "final_price": 7896,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/12218/7cg856d5iyp2m6b2/capsule_616x353.jpg?t=1570208553",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/12218/7cg856d5iyp2m6b2/capsule_184x69.jpg?t=1570208553",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/bundles/12218/7cg856d5iyp2m6b2/header_ratio.jpg?t=1570208553"
            },
            {
                "id": 1143810,
                "type": 0,
                "name": "Black Skylands",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1679,
                "final_price": 1511,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_616x353.jpg?t=1625848437",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/capsule_184x69.jpg?t=1625848437",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454828,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1143810/header.jpg?t=1625848437",
                "controller_support": "full"
            },
            {
                "id": 1172620,
                "type": 0,
                "name": "Sea of Thieves",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 3999,
                "final_price": 3999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1172620/capsule_616x353.jpg?t=1624888981",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1172620/capsule_184x69.jpg?t=1624888981",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1172620/header.jpg?t=1624888981"
            },
            {
                "id": 18656,
                "type": 2,
                "name": "Swords of Legends Online - Collector's Edition",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 9999,
                "final_price": 9999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/18656/fr2p13kihosv09ds/capsule_616x353.jpg?t=1625843278",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/bundles/18656/fr2p13kihosv09ds/capsule_184x69.jpg?t=1625843278",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/bundles/18656/fr2p13kihosv09ds/header_ratio.jpg?t=1625843278"
            },
            {
                "id": 1263850,
                "type": 0,
                "name": "Football Manager 2021",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 5499,
                "final_price": 2749,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/capsule_616x353.jpg?t=1612352842",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/capsule_184x69.jpg?t=1612352842",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626109200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1263850/header.jpg?t=1612352842"
            },
            {
                "id": 1556110,
                "type": 0,
                "name": "Total War: WARHAMMER II - The Silence & The Fury",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 999,
                "final_price": 899,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1556110/capsule_616x353.jpg?t=1625225713",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1556110/capsule_184x69.jpg?t=1625225713",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626271200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1556110/header.jpg?t=1625225713"
            }
        ]
    },
    "new_releases": {
        "id": "cat_newreleases",
        "name": "New Releases",
        "items": [
            {
                "id": 1589380,
                "type": 0,
                "name": "Horatio Goes Snowboarding",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 399,
                "final_price": 399,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/capsule_616x353.jpg?t=1625921132",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/capsule_184x69.jpg?t=1625921132",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/header.jpg?t=1625921132",
                "controller_support": "full"
            },
            {
                "id": 1589380,
                "type": 0,
                "name": "Horatio Goes Snowboarding",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 399,
                "final_price": 399,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/capsule_616x353.jpg?t=1625921132",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/capsule_184x69.jpg?t=1625921132",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1589380/header.jpg?t=1625921132",
                "controller_support": "full"
            },
            {
                "id": 1551990,
                "type": 0,
                "name": "Home Creator",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 79,
                "final_price": 55,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1551990/capsule_616x353.jpg?t=1625904114",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1551990/capsule_184x69.jpg?t=1625904114",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454819,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1551990/header.jpg?t=1625904114"
            },
            {
                "id": 1562740,
                "type": 0,
                "name": "Helix",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 819,
                "final_price": 655,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1562740/capsule_616x353.jpg?t=1625891578",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1562740/capsule_184x69.jpg?t=1625891578",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454850,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1562740/header.jpg?t=1625891578"
            },
            {
                "id": 1627830,
                "type": 0,
                "name": "Glass Heart - Glass Girl's K-POP Collection",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 329,
                "final_price": 197,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1627830/capsule_616x353.jpg?t=1625923797",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1627830/capsule_184x69.jpg?t=1625923797",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626454847,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1627830/header.jpg?t=1625923797"
            },
            {
                "id": 1648590,
                "type": 0,
                "name": "UndercoverAgent",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 659,
                "final_price": 593,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1648590/capsule_616x353.jpg?t=1625890667",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1648590/capsule_184x69.jpg?t=1625890667",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454836,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1648590/header.jpg?t=1625890667"
            },
            {
                "id": 1654730,
                "type": 0,
                "name": "DAMA GALLERY",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1654730/capsule_616x353.jpg?t=1625882346",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1654730/capsule_184x69.jpg?t=1625882346",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1654730/header.jpg?t=1625882346"
            },
            {
                "id": 1636730,
                "type": 0,
                "name": "functional",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 569,
                "final_price": 512,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1636730/capsule_616x353.jpg?t=1625916595",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1636730/capsule_184x69.jpg?t=1625916595",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626454850,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1636730/header.jpg?t=1625916595"
            },
            {
                "id": 1547290,
                "type": 0,
                "name": "Nina Aquila: Legal Eagle, Season One",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 739,
                "final_price": 628,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1547290/capsule_616x353.jpg?t=1625857211",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1547290/capsule_184x69.jpg?t=1625857211",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454848,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1547290/header.jpg?t=1625857211",
                "controller_support": "full"
            },
            {
                "id": 1485030,
                "type": 0,
                "name": "Tobari 2: Nightmare",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 569,
                "final_price": 512,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1485030/capsule_616x353.jpg?t=1625856702",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1485030/capsule_184x69.jpg?t=1625856702",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454834,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1485030/header.jpg?t=1625856702"
            },
            {
                "id": 1524930,
                "type": 0,
                "name": "To Be With You",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 239,
                "final_price": 239,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1524930/capsule_616x353.jpg?t=1625856020",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1524930/capsule_184x69.jpg?t=1625856020",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1524930/header.jpg?t=1625856020"
            },
            {
                "id": 1630760,
                "type": 0,
                "name": "Infinity Valley",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 159,
                "final_price": 111,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630760/capsule_616x353.jpg?t=1625857482",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630760/capsule_184x69.jpg?t=1625857482",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454852,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1630760/header.jpg?t=1625857482"
            },
            {
                "id": 1639490,
                "type": 0,
                "name": "Brick Breaker Heart Collector",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 329,
                "final_price": 329,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1639490/capsule_616x353.jpg?t=1625852561",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1639490/capsule_184x69.jpg?t=1625852561",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1639490/header.jpg?t=1625852561"
            },
            {
                "id": 1443450,
                "type": 0,
                "name": "NEO: Commanders",
                "discounted": true,
                "discount_percent": 35,
                "original_price": 399,
                "final_price": 259,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1443450/capsule_616x353.jpg?t=1625850754",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1443450/capsule_184x69.jpg?t=1625850754",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454826,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1443450/header.jpg?t=1625850754"
            },
            {
                "id": 1657130,
                "type": 0,
                "name": "Twig & Flipper",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 159,
                "final_price": 95,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1657130/capsule_616x353.jpg?t=1625849965",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1657130/capsule_184x69.jpg?t=1625849965",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454817,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1657130/header.jpg?t=1625849965"
            },
            {
                "id": 1455110,
                "type": 0,
                "name": "Tower Arena",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455110/capsule_616x353.jpg?t=1625848483",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455110/capsule_184x69.jpg?t=1625848483",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1455110/header.jpg?t=1625848483"
            },
            {
                "id": 1629710,
                "type": 0,
                "name": "Red Embrace: Mezzanine",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1629710/capsule_616x353.jpg?t=1625849147",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1629710/capsule_184x69.jpg?t=1625849147",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1629710/header.jpg?t=1625849147"
            },
            {
                "id": 1537010,
                "type": 0,
                "name": "Player City",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 819,
                "final_price": 737,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1537010/capsule_616x353.jpg?t=1625846924",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1537010/capsule_184x69.jpg?t=1625846924",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626454837,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1537010/header.jpg?t=1625846924"
            },
            {
                "id": 1676320,
                "type": 0,
                "name": "A Week in the Office -Under the Table-",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 399,
                "final_price": 399,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1676320/capsule_616x353.jpg?t=1625844958",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1676320/capsule_184x69.jpg?t=1625844958",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1676320/header.jpg?t=1625844958"
            },
            {
                "id": 1497530,
                "type": 0,
                "name": "StarPicker",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1679,
                "final_price": 1679,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1497530/capsule_616x353.jpg?t=1625913997",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1497530/capsule_184x69.jpg?t=1625913997",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1497530/header.jpg?t=1625913997",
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
                "id": 1451880,
                "type": 0,
                "name": "Color Breakers",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 1249,
                "final_price": 999,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1451880/capsule_616x353.jpg?t=1625842914",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1451880/capsule_184x69.jpg?t=1625842914",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626454847,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1451880/header.jpg?t=1625842914",
                "controller_support": "full"
            },
            {
                "id": 1380660,
                "type": 0,
                "name": "Soulpath: the final journey",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 900,
                "final_price": 810,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1380660/capsule_616x353.jpg?t=1625842713",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1380660/capsule_184x69.jpg?t=1625842713",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454826,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1380660/header.jpg?t=1625842713"
            },
            {
                "id": 508710,
                "type": 0,
                "name": "Project Lounge",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 599,
                "final_price": 539,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/capsule_616x353.jpg?t=1625839051",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/capsule_184x69.jpg?t=1625839051",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454820,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/header.jpg?t=1625839051"
            },
            {
                "id": 508710,
                "type": 0,
                "name": "Project Lounge",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 599,
                "final_price": 539,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/capsule_616x353.jpg?t=1625839051",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/capsule_184x69.jpg?t=1625839051",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454820,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/508710/header.jpg?t=1625839051"
            },
            {
                "id": 1536190,
                "type": 0,
                "name": "FIREFIGHTER",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 659,
                "final_price": 560,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536190/capsule_616x353.jpg?t=1625838209",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536190/capsule_184x69.jpg?t=1625838209",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454821,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1536190/header.jpg?t=1625838209"
            },
            {
                "id": 1596810,
                "type": 0,
                "name": "ArtPuzzle VR",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 819,
                "final_price": 737,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596810/capsule_616x353.jpg?t=1625832985",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596810/capsule_184x69.jpg?t=1625832985",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454818,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1596810/header.jpg?t=1625832985"
            },
            {
                "id": 1667840,
                "type": 0,
                "name": "Slime Story",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 89,
                "final_price": 89,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1667840/capsule_616x353.jpg?t=1625832071",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1667840/capsule_184x69.jpg?t=1625832071",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1667840/header.jpg?t=1625832071"
            },
            {
                "id": 1653700,
                "type": 0,
                "name": "Lona: Realm Of Colors",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 1079,
                "final_price": 917,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1653700/capsule_616x353.jpg?t=1625832142",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1653700/capsule_184x69.jpg?t=1625832142",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1626454818,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1653700/header.jpg?t=1625832142"
            },
            {
                "id": 1258900,
                "type": 0,
                "name": "Arcade Redemption",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1399,
                "final_price": 1259,
                "currency": "EUR",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1258900/capsule_616x353.jpg?t=1625823101",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1258900/capsule_184x69.jpg?t=1625823101",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1626454833,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1258900/header.jpg?t=1625823101"
            }
        ]
    },
    "genres": {
        "id": "cat_genres",
        "name": "Genres"
    },
    "trailerslideshow": {
        "id": "cat_trailerslideshow",
        "name": "Trailer TV"
    },
    "status": 1
}
```