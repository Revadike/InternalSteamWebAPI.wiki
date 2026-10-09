# GET /api/featuredcategories

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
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
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:index` | object | The featured category, keyed by index |
> | `:index.id` | string | The unique identifier |
> | `:index.name` | string | The name |
> | `:index.items[]` | array | The items |
> | `:index.items[].name` | string | The name |
> | `:index.items[].header_image` | string | URL of the header image |
> | `:index.items[].body` | string | The body text |
> | `:index.items[].url` | string | The URL |
> | `:index.items[].id` | number | The unique identifier |
> | `:index.items[].type` | number | The type |
> | `:index.items[].discounted` | boolean | Whether the item is discounted |
> | `:index.items[].currency` | string | The currency code |
> | `:index.items[].original_price` | number | The original price |
> | `:index.items[].final_price` | number | The final price |
> | `:index.items[].discount_percent` | number | The discount percentage |
> | `:index.items[].purchase_package` | number | `TODO` |
> | `specials` | object | The specials |
> | `specials.id` | string | The unique identifier |
> | `specials.name` | string | The name |
> | `specials.items[]` | array | The items |
> | `specials.items[].id` | number | The unique identifier |
> | `specials.items[].type` | number | The type |
> | `specials.items[].name` | string | The name |
> | `specials.items[].discounted` | boolean | Whether the item is discounted |
> | `specials.items[].discount_percent` | number | The discount percentage |
> | `specials.items[].original_price` | number | The original price |
> | `specials.items[].final_price` | number | The final price |
> | `specials.items[].currency` | string | The currency code |
> | `specials.items[].large_capsule_image` | string | URL of the large capsule image |
> | `specials.items[].small_capsule_image` | string | URL of the small capsule image |
> | `specials.items[].windows_available` | boolean | Whether it is available on Windows |
> | `specials.items[].mac_available` | boolean | Whether it is available on macOS |
> | `specials.items[].linux_available` | boolean | Whether it is available on Linux |
> | `specials.items[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `specials.items[].discount_expiration` | number | The discount expiration |
> | `specials.items[].header_image` | string | URL of the header image |
> | `specials.items[].controller_support` | string | The controller support level |
> | `coming_soon` | object | `true` if unreleased, `false` if released |
> | `coming_soon.id` | string | The unique identifier |
> | `coming_soon.name` | string | The name |
> | `coming_soon.items[]` | array | The items |
> | `coming_soon.items[].id` | number | The unique identifier |
> | `coming_soon.items[].type` | number | The type |
> | `coming_soon.items[].name` | string | The name |
> | `coming_soon.items[].discounted` | boolean | Whether the item is discounted |
> | `coming_soon.items[].discount_percent` | number | The discount percentage |
> | `coming_soon.items[].original_price` | object | The original price |
> | `coming_soon.items[].final_price` | number | The final price |
> | `coming_soon.items[].currency` | string | The currency code |
> | `coming_soon.items[].large_capsule_image` | string | URL of the large capsule image |
> | `coming_soon.items[].small_capsule_image` | string | URL of the small capsule image |
> | `coming_soon.items[].windows_available` | boolean | Whether it is available on Windows |
> | `coming_soon.items[].mac_available` | boolean | Whether it is available on macOS |
> | `coming_soon.items[].linux_available` | boolean | Whether it is available on Linux |
> | `coming_soon.items[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `coming_soon.items[].header_image` | string | URL of the header image |
> | `top_sellers` | object | `TODO` |
> | `top_sellers.id` | string | The unique identifier |
> | `top_sellers.name` | string | The name |
> | `top_sellers.items[]` | array | The items |
> | `top_sellers.items[].id` | number | The unique identifier |
> | `top_sellers.items[].type` | number | The type |
> | `top_sellers.items[].name` | string | The name |
> | `top_sellers.items[].discounted` | boolean | Whether the item is discounted |
> | `top_sellers.items[].discount_percent` | number | The discount percentage |
> | `top_sellers.items[].original_price` | number | The original price |
> | `top_sellers.items[].final_price` | number | The final price |
> | `top_sellers.items[].currency` | string | The currency code |
> | `top_sellers.items[].large_capsule_image` | string | URL of the large capsule image |
> | `top_sellers.items[].small_capsule_image` | string | URL of the small capsule image |
> | `top_sellers.items[].windows_available` | boolean | Whether it is available on Windows |
> | `top_sellers.items[].mac_available` | boolean | Whether it is available on macOS |
> | `top_sellers.items[].linux_available` | boolean | Whether it is available on Linux |
> | `top_sellers.items[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `top_sellers.items[].header_image` | string | URL of the header image |
> | `new_releases` | object | `TODO` |
> | `new_releases.id` | string | The unique identifier |
> | `new_releases.name` | string | The name |
> | `new_releases.items[]` | array | The items |
> | `new_releases.items[].id` | number | The unique identifier |
> | `new_releases.items[].type` | number | The type |
> | `new_releases.items[].name` | string | The name |
> | `new_releases.items[].discounted` | boolean | Whether the item is discounted |
> | `new_releases.items[].discount_percent` | number | The discount percentage |
> | `new_releases.items[].original_price` | number | The original price |
> | `new_releases.items[].final_price` | number | The final price |
> | `new_releases.items[].currency` | string | The currency code |
> | `new_releases.items[].large_capsule_image` | string | URL of the large capsule image |
> | `new_releases.items[].small_capsule_image` | string | URL of the small capsule image |
> | `new_releases.items[].windows_available` | boolean | Whether it is available on Windows |
> | `new_releases.items[].mac_available` | boolean | Whether it is available on macOS |
> | `new_releases.items[].linux_available` | boolean | Whether it is available on Linux |
> | `new_releases.items[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `new_releases.items[].header_image` | string | URL of the header image |
> | `new_releases.items[].controller_support` | string | The controller support level |
> | `genres` | object | The genres |
> | `genres.id` | string | The unique identifier |
> | `genres.name` | string | The name |
> | `trailerslideshow` | object | `TODO` |
> | `trailerslideshow.id` | string | The unique identifier |
> | `trailerslideshow.name` | string | The name |
> | `status` | number | The status code |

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
                "name": "WEEKEND DEAL",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/b46ef0a6ea5e317092be259f/95671242bbb94f202f8faf54171b1f9b06790b7c/vertical_capsule_english.png?t=1789678694",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/305620"
            }
        ]
    },
    "1": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Free Weekend",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/075e62689debb7eb3f0724e6/beefa4fcb21ce29ba09796e663569821859f07d4/vertical_capsule_english.png?t=1790795571",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/1621690"
            }
        ]
    },
    "2": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "WEEKEND DEAL",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/87d9a199c620c80804f57029/282256772191753f77143d68111cb63dc66de803/vertical_capsule_english.png?t=1790701917",
                "body": "WEEKEND DEAL",
                "url": "https://store.steampowered.com/app/2138710"
            }
        ]
    },
    "3": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "Free Weekend",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/174519d1acb65eae05e2f808/73e9ece7e1ef7306ad27a208810e393c7ca3c623/vertical_capsule_english.png?t=1790875240",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/app/1808500"
            }
        ]
    },
    "4": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "WEEKEND DEAL",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/765c5885aa6345c710439471/1b82e9535d8a63e27fb86aa5b509cee45c90ba38/vertical_capsule_english.jpg?t=1791234400",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/sale/MachineGamesDevSale"
            }
        ]
    },
    "5": {
        "id": "cat_spotlight",
        "name": "Spotlights",
        "items": [
            {
                "name": "FRANCHISE SALE",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/11d8d1fd61f44266f9240564/5acb897d6c99ecea1286edc7840564719a1b0520/vertical_capsule_english.jpg?t=1790694663",
                "body": "Offer ends %1$s.",
                "url": "https://store.steampowered.com/sale/TwoPointFranchiseSale2026"
            }
        ]
    },
    "6": {
        "id": "cat_dailydeal",
        "name": "Daily Deal",
        "items": [
            {
                "id": 436780,
                "type": 0,
                "discounted": true,
                "currency": "USD",
                "original_price": 2999,
                "final_price": 2099,
                "discount_percent": 30,
                "name": "Tavern Keeper 🍻",
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/436780/55f4b5f3e37fca3624a966699eaf196692eb715b/header_alt_assets_1.jpg?t=1791434713",
                "purchase_package": 91778
            }
        ]
    },
    "specials": {
        "id": "cat_specials",
        "name": "Specials",
        "items": [
            {
                "id": 3031880,
                "type": 0,
                "name": "Car Park Capital",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1699,
                "final_price": 1529,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3031880/5748eac86be693281914e39faca24a68f16bcaf4/capsule_616x353.jpg?t=1791566111",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3031880/8416d25fdaea7768497e09b3e741b7f92024b9df/capsule_184x69.jpg?t=1791566111",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1792774834,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3031880/960c0affe982b417e12a77e78b24bdb6b615c5c5/header.jpg?t=1791566111"
            },
            {
                "id": 1808500,
                "type": 0,
                "name": "ARC Raiders",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 3999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1808500/0a1858e0ad97504cbaa70a931d870756de63c34c/capsule_616x353_alt_assets_8.jpg?t=1791401542",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1808500/542a243d39bd7ed791359be9e96c82f419b81475/capsule_184x69.jpg?t=1791401542",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792083600,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1808500/29e8af9fbf06833558758f94cfb406746f338c45/header_alt_assets_8.jpg?t=1791401542",
                "controller_support": "full"
            },
            {
                "id": 4968640,
                "type": 0,
                "name": "Japanese Ramen Simulator",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 1499,
                "final_price": 1274,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4968640/307166efa12d7b776a606c66440a989fae5be1c4/capsule_616x353.jpg?t=1791536897",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4968640/c87a37a5d10a2ac11bf2ab4aded25ca9bc657e12/capsule_184x69.jpg?t=1791536897",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774835,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4968640/f271f45d7475a5270df309f6b7634d0a56a8055d/header.jpg?t=1791536897"
            },
            {
                "id": 3883570,
                "type": 0,
                "name": "Invokyr",
                "discounted": true,
                "discount_percent": 25,
                "original_price": 1299,
                "final_price": 974,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3883570/01f83e02e38a2162e84f8cf02645a425ea1e410e/capsule_616x353.jpg?t=1791547174",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3883570/5af07df8afce5c9e5feb755c2b47a277f679399a/capsule_184x69.jpg?t=1791547174",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792688422,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3883570/a1d37fb2bf0de54d1746d1aa4b83fb7ca81700d8/header.jpg?t=1791547174"
            },
            {
                "id": 2781620,
                "type": 0,
                "name": "Risk of Rain 2: Alloyed Collective",
                "discounted": true,
                "discount_percent": 35,
                "original_price": 1499,
                "final_price": 974,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2781620/8f89fb3295095806721ba90d3452f991379bb9e9/capsule_616x353.jpg?t=1763508164",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2781620/182e8dfd04fd1c8ab5693d1defebf4647cd261ed/capsule_184x69.jpg?t=1763508164",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792688400,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2781620/bc21dbd883483c2d2bc440ca2e89f091f43914be/header.jpg?t=1763508164",
                "controller_support": "full"
            },
            {
                "id": 3240220,
                "type": 0,
                "name": "Grand Theft Auto V Enhanced",
                "discounted": true,
                "discount_percent": 56,
                "original_price": 4499,
                "final_price": 1979,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3240220/4c8d7ce5142a528bdac68c093bd1bcc720e2baee/capsule_616x353.jpg?t=1781187782",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3240220/a318bd9affe8eee32984b18794b273c256e9b2d6/capsule_184x69.jpg?t=1781187782",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792688400,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3240220/header.jpg?t=1781187782"
            },
            {
                "id": 2333000,
                "type": 0,
                "name": "Silver Pines",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2499,
                "final_price": 2249,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2333000/54a0117dda5fac439f661805447788724ceb535e/capsule_616x353.jpg?t=1791483390",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2333000/1d876833b58e192d06e6067a84da77c2768c30e4/capsule_184x69.jpg?t=1791483390",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792688400,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2333000/2ce661be5b6e60b8fcc92ecdf3f9dc2dca2a9037/header.jpg?t=1791483390",
                "controller_support": "full"
            },
            {
                "id": 1623730,
                "type": 0,
                "name": "Palworld",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 2999,
                "final_price": 2099,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1623730/57df7aed61d65c9012a11d58e812aff275b7daed/capsule_616x353.jpg?t=1790336367",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1623730/0703d5a0658c7aedaa3be4391d6f5cccc1bb6d7a/capsule_184x69.jpg?t=1790336367",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792688400,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1623730/6912f19c43a95ff5fe514eedd35e68bf12335459/header.jpg?t=1790336367",
                "controller_support": "full"
            },
            {
                "id": 1478500,
                "type": 0,
                "name": "Big Walk",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 1999,
                "final_price": 1599,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1478500/fdcb59d7679058d65e9d5200ef696ffa6070c9a2/capsule_616x353.jpg?t=1785911674",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1478500/44da9fb07ebe477387355d7fce29560b55125cce/capsule_184x69.jpg?t=1785911674",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792083600,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1478500/62eeee1507dbac905e128a62f2ce690550238db0/header.jpg?t=1785911674",
                "controller_support": "full"
            },
            {
                "id": 2138710,
                "type": 0,
                "name": "Sifu",
                "discounted": true,
                "discount_percent": 75,
                "original_price": 3999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2138710/capsule_616x353.jpg?t=1782742326",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2138710/capsule_184x69.jpg?t=1782742326",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792083600,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2138710/header.jpg?t=1782742326",
                "controller_support": "full"
            }
        ]
    },
    "coming_soon": {
        "id": "cat_comingsoon",
        "name": "Coming Soon",
        "items": [
            {
                "id": 5322030,
                "type": 0,
                "name": "DEVILS : THE BORUTA REVENGE Demo",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5322030/a462cabd5d05876e043827e00ec4867de3936959/capsule_616x353.jpg?t=1791406521",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5322030/4e225d7ddf498cb1bb56eea990cc9e2b342d815e/capsule_184x69.jpg?t=1791406521",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5322030/d19fc4d446eeaa87e88a36cc71c5ef1b85eed3a9/header.jpg?t=1791406521"
            },
            {
                "id": 5072920,
                "type": 0,
                "name": "Labyrinth of Reverie",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5072920/36b1515c349ca502bb7384e2daec4d5be73c4ba7/capsule_616x353.jpg?t=1790693296",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5072920/1dfa4dbb4483eaadacb8f281c03eb36230991b03/capsule_184x69.jpg?t=1790693296",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5072920/0553d5cd1e135ddc5cd2fec02c01af3af9c0a414/header.jpg?t=1790693296"
            },
            {
                "id": 5372930,
                "type": 0,
                "name": "Orion Blue Demo",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5372930/deeb7542bead060454106d8d4133c34fe6011666/capsule_616x353.jpg?t=1791386142",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5372930/14a95164e86fba46ac6c8e1f89d89bb92764d06f/capsule_184x69.jpg?t=1791386142",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5372930/62d758d13b1e090df5ae96d9cc67e57b05f6f226/header.jpg?t=1791386142",
                "controller_support": "full"
            },
            {
                "id": 5296050,
                "type": 0,
                "name": "Coloring Pixels - Halloween 8 Pack",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5296050/0ff1f4a2e66102cd9112f041e8773a21562882da/capsule_616x353.jpg?t=1791461750",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5296050/feabdc3b3b8bbc14168063864bf933ec1cc2edb1/capsule_184x69.jpg?t=1791461750",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5296050/0078a4379a2016fba76ec3c68cc00098451c1437/header.jpg?t=1791461750"
            },
            {
                "id": 5170320,
                "type": 0,
                "name": "BumpBall",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5170320/35d985858920fdc4232839acc90543bf79ccde8c/capsule_616x353.jpg?t=1791404970",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5170320/007e7fd82bfdc98e9ea48fa505602d08d9157818/capsule_184x69.jpg?t=1791404970",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5170320/8435b937b71c72e6199c2aff57c1f7017abba4ed/header.jpg?t=1791404970"
            },
            {
                "id": 4841390,
                "type": 0,
                "name": "Curse of Baghdad",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4841390/725c2b6334762cc1d86d5723c3714e4e7943af9f/capsule_616x353.jpg?t=1791143723",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4841390/f30cd7fa1254e2db8690da28167951a68ace303a/capsule_184x69.jpg?t=1791143723",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4841390/52bb773bd400c9c915f2bccbfae2e3ba8df17d30/header.jpg?t=1791143723"
            },
            {
                "id": 5226810,
                "type": 0,
                "name": "Cybernetic Strategy",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5226810/4ffc5fd3904361229301a221fde89bfb6a35a464/capsule_616x353.jpg?t=1791436770",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5226810/e95e652170bed01f430fdc570f0912f89de729c4/capsule_184x69.jpg?t=1791436770",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5226810/75d318b4a1f9f1a85da881faaef3193d6a44a050/header.jpg?t=1791436770"
            },
            {
                "id": 4908210,
                "type": 0,
                "name": "Hero, Demon and Me 3P",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4908210/b15d499faad779f26c78f253925df7404198426f/capsule_616x353.jpg?t=1791430560",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4908210/8e8d81df85f5a08d525a3c87ca885b22d58e2097/capsule_184x69.jpg?t=1791430560",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4908210/33cd177241117692458c24124ffd329bfdd3ddaf/header.jpg?t=1791430560"
            },
            {
                "id": 4979300,
                "type": 0,
                "name": "Doamari",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4979300/55f46b6a19ffbff3a760ee5381cb1f28c36ddc55/capsule_616x353.jpg?t=1791495278",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4979300/38074df51d82dee1bc511ea5447644312b296088/capsule_184x69.jpg?t=1791495278",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4979300/5684f5cf5688a33ccf01d53ed054a5980751ffe6/header.jpg?t=1791495278"
            },
            {
                "id": 5237950,
                "type": 0,
                "name": "Bloom Inc Demo",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5237950/ee046057ceb22113c778d36a1353540c0ec7d5f9/capsule_616x353.jpg?t=1789744178",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5237950/d1ba2be376fe75c90e1d1fddc9e4d138a9aa6a02/capsule_184x69.jpg?t=1789744178",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5237950/cdf1e5bceadfae4d72adf809b695e717003d2ba3/header.jpg?t=1789744178"
            }
        ]
    },
    "top_sellers": {
        "id": "cat_topsellers",
        "name": "Top Sellers",
        "items": [
            {
                "id": 4165910,
                "type": 0,
                "name": "Steam Machine",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 104900,
                "final_price": 104900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/63912f6b25ab1403d7eed3eb49484c71a8520501/capsule_616x353.jpg?t=1789424191",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/078827d20191ceda1d7e205f34510095fb1b1fda/capsule_184x69.jpg?t=1789424191",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/6e3f2fedcd1e7faa80fe3b5c349a62a73dde5d10/header.jpg?t=1789424191"
            },
            {
                "id": 4165910,
                "type": 0,
                "name": "Steam Machine",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 104900,
                "final_price": 104900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/63912f6b25ab1403d7eed3eb49484c71a8520501/capsule_616x353.jpg?t=1789424191",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/078827d20191ceda1d7e205f34510095fb1b1fda/capsule_184x69.jpg?t=1789424191",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165910/6e3f2fedcd1e7faa80fe3b5c349a62a73dde5d10/header.jpg?t=1789424191"
            },
            {
                "id": 3055670,
                "type": 0,
                "name": "Risk of Rain 2: Hallowed Concepts",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1499,
                "final_price": 1499,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3055670/9220991d3c4cf7a71617439e3a800488cd6b5ced/capsule_616x353.jpg?t=1791531426",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3055670/f3e7c3a12cbf2790adacd346c1f01cf3e06a3ad4/capsule_184x69.jpg?t=1791531426",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3055670/3bf4b68ad7af9933602ecd2fc26f588f047e09e7/header.jpg?t=1791531426",
                "controller_support": "full"
            },
            {
                "id": 4165890,
                "type": 0,
                "name": "Steam Frame",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 105900,
                "final_price": 105900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/6bd6853f3271dd0c2ed557d7cc9c04506711462f/capsule_616x353.jpg?t=1789408623",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/ff419e630df3ddfb340afe92faa5db512e7ea56b/capsule_184x69.jpg?t=1789408623",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/866449b5fb3696b4c869e954c1e98d1e19df0721/header.jpg?t=1789408623"
            },
            {
                "id": 4165890,
                "type": 0,
                "name": "Steam Frame",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 105900,
                "final_price": 105900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/6bd6853f3271dd0c2ed557d7cc9c04506711462f/capsule_616x353.jpg?t=1789408623",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/ff419e630df3ddfb340afe92faa5db512e7ea56b/capsule_184x69.jpg?t=1789408623",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4165890/866449b5fb3696b4c869e954c1e98d1e19df0721/header.jpg?t=1789408623"
            },
            {
                "id": 4078430,
                "type": 0,
                "name": "STAR WARS: Galactic Racer™",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 5999,
                "final_price": 5999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/3c44afd74567d593c23049525c1b0376ae80e287/capsule_616x353.jpg?t=1791388584",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/13ac6002a7cd1c867f8bf2f650101fe9d91ce4f9/capsule_184x69.jpg?t=1791388584",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/97215eb609882139ce6a28419116be23fcf5ac86/header.jpg?t=1791388584",
                "controller_support": "full"
            },
            {
                "id": 3010850,
                "type": 0,
                "name": "Gears of War: E-Day",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 6999,
                "final_price": 6999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3010850/976e1a03f1dd94a80d962fdd734efe0d79b407f4/capsule_616x353.jpg?t=1791488050",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3010850/d0917fcdbf27faffb3380f6f67e71e90f84b7ed5/capsule_184x69.jpg?t=1791488050",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3010850/1abb0c5ef76c14f463dd6e3964adb64f984237d2/header.jpg?t=1791488050",
                "controller_support": "full"
            },
            {
                "id": 2593290,
                "type": 0,
                "name": "Dragon's Dogma 2: Dark Arisen Expansion",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 2999,
                "final_price": 2999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/32c0344788eaed60230633db5fcf9ee4c9132ad9/capsule_616x353.jpg?t=1791505231",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/a435e9998c19a773d933eebdbe7c76ed161adef9/capsule_184x69.jpg?t=1791505231",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/f0224a5ef749d5211a09e6daede81d5b428faf2a/header.jpg?t=1791505231"
            },
            {
                "id": 1675200,
                "type": 0,
                "name": "Steam Deck",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 39900,
                "final_price": 39900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/ce93cfd12a888ecfbb5428b11bcc15e4352a21d0/capsule_616x353.jpg?t=1781214136",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/0f9e2ea28cf0382479618500fc527b7ccf251b8f/capsule_184x69.jpg?t=1781214136",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/4c51ecfd17183d45c466ad78f5fdb92920e6224d/header.jpg?t=1781214136",
                "headline": "Now Shipping"
            },
            {
                "id": 1675200,
                "type": 0,
                "name": "Steam Deck",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 39900,
                "final_price": 39900,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/ce93cfd12a888ecfbb5428b11bcc15e4352a21d0/capsule_616x353.jpg?t=1781214136",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/0f9e2ea28cf0382479618500fc527b7ccf251b8f/capsule_184x69.jpg?t=1781214136",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1675200/4c51ecfd17183d45c466ad78f5fdb92920e6224d/header.jpg?t=1781214136",
                "headline": "Now Shipping"
            }
        ]
    },
    "new_releases": {
        "id": "cat_newreleases",
        "name": "New Releases",
        "items": [
            {
                "id": 4235370,
                "type": 0,
                "name": "Pussy Island",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4235370/7a7e5a2b4666d4b734fa4a64b3a80f048ebc0b91/capsule_616x353_alt_assets_1.jpg?t=1791569565",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4235370/0ec2d9c2d99c392cfd47cc06eb58cfc4b0367ee7/capsule_184x69_alt_assets_1.jpg?t=1791569565",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4235370/1adc5e12a74ce78e610aafa03853ac7c7739d48b/header_alt_assets_1.jpg?t=1791569565"
            },
            {
                "id": 2680280,
                "type": 0,
                "name": "PAPERHEAD",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 1999,
                "final_price": 1599,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2680280/f93ccde6925db30342fb9c3fe28dd8068778f829/capsule_616x353.jpg?t=1791569660",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2680280/4a08d4a6600124188c5f34e261cfb71905beaa0f/capsule_184x69.jpg?t=1791569660",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774818,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2680280/0b30058f0a9d5ad4ed698367b19bad97001faa02/header.jpg?t=1791569660",
                "controller_support": "full"
            },
            {
                "id": 5249390,
                "type": 0,
                "name": "Wood Watch",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5249390/9f3a26574a7490ab54951dbffb680a63ebbcb571/capsule_616x353.jpg?t=1791568933",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5249390/ad51945a6ef6fe5461a182cbe69f9f84218eed0a/capsule_184x69.jpg?t=1791568933",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5249390/aa52a44e345f93081a3d60555aa4d22a649deeda/header.jpg?t=1791568933"
            },
            {
                "id": 4761360,
                "type": 0,
                "name": "OBSESSED",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 499,
                "final_price": 424,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4761360/2b6b4ee1f8b9f616f80618f267a385384bc0b61b/capsule_616x353.jpg?t=1791568830",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4761360/2c1790b4c20f2d918ae3e804406c967020853c86/capsule_184x69.jpg?t=1791568830",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774828,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4761360/753999dbdfb08bd9b6ead4e7103f19097af143ff/header.jpg?t=1791568830"
            },
            {
                "id": 3358360,
                "type": 0,
                "name": "Motorcycle Night Ride",
                "discounted": true,
                "discount_percent": 25,
                "original_price": 599,
                "final_price": 449,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3358360/d0d37d600135fa04d71c26a6c771c49a3e7593e7/capsule_616x353_alt_assets_0.jpg?t=1791566416",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3358360/31f83a8dc2b71ec210dc85ef8f2ee2c93db0dc01/capsule_184x69_alt_assets_0.jpg?t=1791566416",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774814,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3358360/3a2f0bc8142efc76499f9efc08ead6b467090a93/header_alt_assets_0.jpg?t=1791566416",
                "controller_support": "full"
            },
            {
                "id": 4975240,
                "type": 0,
                "name": "Space Pads",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 299,
                "final_price": 299,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4975240/a78ed0fdb3705867300ecb8116e4ba353beb5e1a/capsule_616x353.jpg?t=1791566383",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4975240/1628d3e32ba9e31cff2627a240927adbce54b49d/capsule_184x69.jpg?t=1791566383",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4975240/4ada5493599cb3f08b2726710fa4c2a3277104ef/header.jpg?t=1791566383"
            },
            {
                "id": 5083730,
                "type": 0,
                "name": "Capitalize",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1099,
                "final_price": 989,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5083730/d364a180a161dffad1e18575c9fea53d56d4a6b3/capsule_616x353.jpg?t=1791565482",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5083730/2d1d392174ecaa5930d2b0c57af3aa318d225839/capsule_184x69.jpg?t=1791565482",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170041,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5083730/8b6ccb5724775ff2d6e68f7c59a9d034b844d3ad/header.jpg?t=1791565482"
            },
            {
                "id": 3151660,
                "type": 0,
                "name": "Uppercute",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 1200,
                "final_price": 960,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3151660/47f6f089c5b1f4410715d4f5a3337b629e272750/capsule_616x353.jpg?t=1791565294",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3151660/005af0d37c5c84236b5a9516eccfd19d0a077435/capsule_184x69.jpg?t=1791565294",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774830,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3151660/d2c37080d4d98d4c574be561001392529b9df0e0/header.jpg?t=1791565294",
                "controller_support": "full"
            },
            {
                "id": 2010030,
                "type": 0,
                "name": "Denizen",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 1999,
                "final_price": 1699,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2010030/7e43407902b59887fc1a2e12a0450191a8e4adb9/capsule_616x353.jpg?t=1791566506",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2010030/e07b1c5bb86cf18ae5c3ba35279bf9af098a6caf/capsule_184x69.jpg?t=1791566506",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774819,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2010030/8476751f42bd175389ff4371d8fca37624d8abb7/header.jpg?t=1791566506",
                "controller_support": "full"
            },
            {
                "id": 4347270,
                "type": 0,
                "name": "The Hat Man",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4347270/dce2076120e880a0bc5ba00856c2d6f6a430ceca/capsule_616x353.jpg?t=1791565222",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4347270/4faf5bc54bae01059d09499abeca4755a923c048/capsule_184x69.jpg?t=1791565222",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4347270/1cfbc59287ce69413fff5cb2e7bb212ab9896748/header.jpg?t=1791565222"
            },
            {
                "id": 4190960,
                "type": 0,
                "name": "LOST & FOUND",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4190960/360ec11b9ea4676f3da417512b6b6e79f449ecd4/capsule_616x353.jpg?t=1791568824",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4190960/08a01811eca6a45188700aec2bc09e528777965a/capsule_184x69.jpg?t=1791568824",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4190960/3ed327ef7847b7d44ab9f6331c92d360e7f0d541/header.jpg?t=1791568824"
            },
            {
                "id": 5202720,
                "type": 0,
                "name": "Hack Faster",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 499,
                "final_price": 449,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5202720/4d148af03ae95f1c8451f2eff6140bd8eee1628a/capsule_616x353.jpg?t=1791565160",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5202720/3785a46d98d3803d3934842e17ee2f95c050379a/capsule_184x69.jpg?t=1791565160",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1792774818,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5202720/3190eea95e3f5b4c61ce21f5455917e7b9135754/header.jpg?t=1791565160",
                "controller_support": "full"
            },
            {
                "id": 5259810,
                "type": 0,
                "name": "Shopping Center Simulator",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 999,
                "final_price": 849,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5259810/1aba5160b62f6cc5c36ef98de95cc2429401d853/capsule_616x353.jpg?t=1791565107",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5259810/4e4359d64870bb58acc62766f52ee963c8558999/capsule_184x69.jpg?t=1791565107",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170018,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5259810/7be52fa4f064ca69da16a584a639c9b42c104a07/header.jpg?t=1791565107"
            },
            {
                "id": 5102980,
                "type": 0,
                "name": "Penis Bird",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 399,
                "final_price": 359,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5102980/01b5d80172710d94dc26a914cc941bbaa5ca0730/capsule_616x353.jpg?t=1791564621",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5102980/0b34529192c3651249312c5495c4503ba8f6b11b/capsule_184x69.jpg?t=1791564621",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170019,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5102980/35a47546a08ee4172c8ef941bbd0e8f9b877746d/header.jpg?t=1791564621",
                "controller_support": "full"
            },
            {
                "id": 5234450,
                "type": 0,
                "name": "Shape Up!",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234450/68b612f8ed8dc3466a29a6ccd9ce336736f0e8b9/capsule_616x353.jpg?t=1791564343",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234450/39c1f42c05624c0700d6d3a45b054926489070db/capsule_184x69.jpg?t=1791564343",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234450/952215bd3c702d87f33a49a4ba0e73dbf3531406/header.jpg?t=1791564343"
            },
            {
                "id": 5234850,
                "type": 0,
                "name": "Cozy Wallpaper",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 337,
                "final_price": 337,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234850/65385a5af8c5edeae34c9ecf4bfb15e39fc54c9a/capsule_616x353.jpg?t=1791564218",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234850/d3686da912cd46a61b01c7d71714cf4c8104d5b9/capsule_184x69.jpg?t=1791564218",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5234850/ddd55095fd41390f16d8d8e000ac7d325ea2c372/header.jpg?t=1791564218"
            },
            {
                "id": 2287050,
                "type": 0,
                "name": "Wilgold's Playground",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1699,
                "final_price": 1529,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2287050/42b56a3de287cb53350b67702785414b0b9fd2a7/capsule_616x353.jpg?t=1791563404",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2287050/3372d942cc0197699a1cd59eea9f9f7e2621beda/capsule_184x69.jpg?t=1791563404",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170000,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2287050/dbd70821b6a349c1188899517b824d0b9353aa07/header.jpg?t=1791563404",
                "controller_support": "full"
            },
            {
                "id": 2830780,
                "type": 0,
                "name": "The Candyman: Legacy",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 399,
                "final_price": 339,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2830780/7e9c76d7e83d69b13a7e4bf6995a67d4147b7afe/capsule_616x353.jpg?t=1791563313",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2830780/4c24d45104a32e1a340ca6a2b01cccd4d4d52548/capsule_184x69.jpg?t=1791563313",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774831,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2830780/9efdce29a63a9e6310bff6217091981c805eee13/header.jpg?t=1791563313"
            },
            {
                "id": 3775510,
                "type": 0,
                "name": "Duckoleon",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3775510/fd60cb178eebf31a7a387c3009507170a14eebaf/capsule_616x353.jpg?t=1791562273",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3775510/6ff2ec06a562620502eefaee805c0ad22629ca3a/capsule_184x69.jpg?t=1791562273",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3775510/8cc5649d4ec9601f2491dc3a3d742002601e06c3/header.jpg?t=1791562273"
            },
            {
                "id": 4642120,
                "type": 0,
                "name": "It Hears You: Together",
                "discounted": true,
                "discount_percent": 20,
                "original_price": 399,
                "final_price": 319,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4642120/f617a0185af2dee374807ad6a5900a8a2ff508e4/capsule_616x353.jpg?t=1791561887",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4642120/8691570ff8567d7609ebef461404c9295e232ef4/capsule_184x69.jpg?t=1791561887",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170037,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4642120/e616fe0373fc2c319924069385641442c6621711/header.jpg?t=1791561887"
            },
            {
                "id": 5252510,
                "type": 0,
                "name": "Kenomas",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5252510/e1cf025cdd0ec9d2e24427f71d08599e2e139c7f/capsule_616x353.jpg?t=1791564509",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5252510/ff3804715cc3ac82083c1f5054f8f7f4798837b9/capsule_184x69.jpg?t=1791564509",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5252510/3f7fb371789f5cfe457a3b487a951bb0b5bfe1c8/header.jpg?t=1791564509"
            },
            {
                "id": 4764780,
                "type": 0,
                "name": "Another Tavern Simulator",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 999,
                "final_price": 849,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4764780/632c498c8f86611f1ca06028d82096923cea1846/capsule_616x353.jpg?t=1791561702",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4764780/6c5f1bad8824cf63f199a81645b35c26c5387496/capsule_184x69.jpg?t=1791561702",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792170034,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4764780/7942e430d1447a4316abff5b55749d8b949cd545/header.jpg?t=1791561702"
            },
            {
                "id": 3948100,
                "type": 0,
                "name": "Towerfolk",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 1099,
                "final_price": 659,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3948100/c21a4ddaa9814943cbf72ab213afa99fc2486dd2/capsule_616x353.jpg?t=1791561384",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3948100/5be88f126dd95bb73c0ef365f902f582abe59255/capsule_184x69.jpg?t=1791561384",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774823,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3948100/4e55b2870a2638bcf410ed7ff429bd06c57e0e72/header.jpg?t=1791561384"
            },
            {
                "id": 3090810,
                "type": 0,
                "name": "Truckful",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1999,
                "final_price": 1799,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3090810/689f586d9d6c5fd442426721d553cd062f0b44d1/capsule_616x353.jpg?t=1791562218",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3090810/814001e754af9c29da141835c0802d750795707a/capsule_184x69.jpg?t=1791562218",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1792774856,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3090810/84527335c4107d4ad2e459e97f0af3b0343ffbc2/header.jpg?t=1791562218",
                "controller_support": "full"
            },
            {
                "id": 5091950,
                "type": 0,
                "name": "10000 Rats: The Simulation",
                "discounted": true,
                "discount_percent": 15,
                "original_price": 499,
                "final_price": 424,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5091950/7e9027c0d561a33ba152779c1e911356143207f7/capsule_616x353.jpg?t=1791560547",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5091950/6431cb60cad86e75945ca6520f9b8b9787d261ab/capsule_184x69.jpg?t=1791560547",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774825,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5091950/1c279378a3cbe36c138499220f8d6847103405ea/header.jpg?t=1791560547",
                "controller_support": "full"
            },
            {
                "id": 4682330,
                "type": 0,
                "name": "Fister",
                "discounted": true,
                "discount_percent": 23,
                "original_price": 899,
                "final_price": 692,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4682330/e8b72fb2915728b307725d72c2104ae2912597c7/capsule_616x353.jpg?t=1791558526",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4682330/99bb783a1bee0f9c5767b3ba71d3face1a4e1719/capsule_184x69.jpg?t=1791558526",
                "windows_available": true,
                "mac_available": true,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1792170043,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4682330/f28f6de443e2573d724c699cf8b17a8f71ffb6e3/header.jpg?t=1791558526"
            },
            {
                "id": 4529700,
                "type": 0,
                "name": "Aquilon: Lust Guild",
                "discounted": true,
                "discount_percent": 22,
                "original_price": 899,
                "final_price": 701,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4529700/07336a53d2dd65eff2bff181fd1f6189041948ff/capsule_616x353.jpg?t=1791558017",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4529700/e101311f156ad17c53a4c5df8e9b8a4b92d201a5/capsule_184x69.jpg?t=1791558017",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1792774815,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4529700/0c35b87b4c72c05a6220806840a70601227ccbc4/header.jpg?t=1791558017"
            },
            {
                "id": 5166730,
                "type": 0,
                "name": "Words of Power: Logos",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5166730/16aa1c2511cb8871292f98fff2277f4032e60666/capsule_616x353.jpg?t=1791557979",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5166730/f2c6a5d7b0e259589bad464b10b6fe3acadbb8c5/capsule_184x69.jpg?t=1791557979",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5166730/2426a94d34d3ea98175c96eccb777a0c44ab18da/header.jpg?t=1791557979"
            },
            {
                "id": 5314960,
                "type": 0,
                "name": "Ghost Clicker: Ethereal Idle",
                "discounted": false,
                "discount_percent": 0,
                "original_price": null,
                "final_price": 0,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5314960/7bce0022d2deb94e566c7b47d9a2cf4b05145e75/capsule_616x353.jpg?t=1791561019",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5314960/a70debe5c7b623c78ddb2192a9082d8adc1a26fd/capsule_184x69.jpg?t=1791561019",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5314960/548e50dde38d8bd51609239a6797011e4168fc26/header.jpg?t=1791561019"
            },
            {
                "id": 4884070,
                "type": 0,
                "name": "Asobi Premium",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 999,
                "final_price": 899,
                "currency": "USD",
                "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4884070/e12f5a1f5b9e9bc1e6f4808356bfbf9153b13e6c/capsule_616x353.jpg?t=1791557757",
                "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4884070/38dee1c6afdd268f25b1d73cc706edc1fd0b7157/capsule_184x69.jpg?t=1791557757",
                "windows_available": true,
                "mac_available": false,
                "linux_available": true,
                "streamingvideo_available": false,
                "discount_expiration": 1792774856,
                "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4884070/2db578b1777537200131fbe0c9e14e40ea77f1ed/header.jpg?t=1791557757",
                "controller_support": "full"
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