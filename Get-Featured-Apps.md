# GET /api/featured

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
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
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `large_capsules[]` | array | `TODO` |
> | `large_capsules[].id` | number | The unique identifier |
> | `large_capsules[].type` | number | The type |
> | `large_capsules[].name` | string | The name |
> | `large_capsules[].discounted` | boolean | Whether the item is discounted |
> | `large_capsules[].discount_percent` | number | The discount percentage |
> | `large_capsules[].original_price` | number | The original price |
> | `large_capsules[].final_price` | number | The final price |
> | `large_capsules[].currency` | string | The currency code |
> | `large_capsules[].large_capsule_image` | string | URL of the large capsule image |
> | `large_capsules[].small_capsule_image` | string | URL of the small capsule image |
> | `large_capsules[].windows_available` | boolean | Whether it is available on Windows |
> | `large_capsules[].mac_available` | boolean | Whether it is available on macOS |
> | `large_capsules[].linux_available` | boolean | Whether it is available on Linux |
> | `large_capsules[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `large_capsules[].header_image` | string | URL of the header image |
> | `large_capsules[].controller_support` | string | The controller support level |
> | `featured_win[]` | array | The featured Windows apps |
> | `featured_win[].id` | number | The unique identifier |
> | `featured_win[].type` | number | The type |
> | `featured_win[].name` | string | The name |
> | `featured_win[].discounted` | boolean | Whether the item is discounted |
> | `featured_win[].discount_percent` | number | The discount percentage |
> | `featured_win[].original_price` | number | The original price |
> | `featured_win[].final_price` | number | The final price |
> | `featured_win[].currency` | string | The currency code |
> | `featured_win[].large_capsule_image` | string | URL of the large capsule image |
> | `featured_win[].small_capsule_image` | string | URL of the small capsule image |
> | `featured_win[].windows_available` | boolean | Whether it is available on Windows |
> | `featured_win[].mac_available` | boolean | Whether it is available on macOS |
> | `featured_win[].linux_available` | boolean | Whether it is available on Linux |
> | `featured_win[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `featured_win[].discount_expiration` | number | The discount expiration |
> | `featured_win[].header_image` | string | URL of the header image |
> | `featured_win[].controller_support` | string | The controller support level |
> | `featured_mac[]` | array | The featured macOS apps |
> | `featured_mac[].id` | number | The unique identifier |
> | `featured_mac[].type` | number | The type |
> | `featured_mac[].name` | string | The name |
> | `featured_mac[].discounted` | boolean | Whether the item is discounted |
> | `featured_mac[].discount_percent` | number | The discount percentage |
> | `featured_mac[].original_price` | number | The original price |
> | `featured_mac[].final_price` | number | The final price |
> | `featured_mac[].currency` | string | The currency code |
> | `featured_mac[].large_capsule_image` | string | URL of the large capsule image |
> | `featured_mac[].small_capsule_image` | string | URL of the small capsule image |
> | `featured_mac[].windows_available` | boolean | Whether it is available on Windows |
> | `featured_mac[].mac_available` | boolean | Whether it is available on macOS |
> | `featured_mac[].linux_available` | boolean | Whether it is available on Linux |
> | `featured_mac[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `featured_mac[].header_image` | string | URL of the header image |
> | `featured_linux[]` | array | The featured Linux apps |
> | `featured_linux[].id` | number | The unique identifier |
> | `featured_linux[].type` | number | The type |
> | `featured_linux[].name` | string | The name |
> | `featured_linux[].discounted` | boolean | Whether the item is discounted |
> | `featured_linux[].discount_percent` | number | The discount percentage |
> | `featured_linux[].original_price` | number | The original price |
> | `featured_linux[].final_price` | number | The final price |
> | `featured_linux[].currency` | string | The currency code |
> | `featured_linux[].large_capsule_image` | string | URL of the large capsule image |
> | `featured_linux[].small_capsule_image` | string | URL of the small capsule image |
> | `featured_linux[].windows_available` | boolean | Whether it is available on Windows |
> | `featured_linux[].mac_available` | boolean | Whether it is available on macOS |
> | `featured_linux[].linux_available` | boolean | Whether it is available on Linux |
> | `featured_linux[].streamingvideo_available` | boolean | Whether streaming video is available |
> | `featured_linux[].header_image` | string | URL of the header image |
> | `featured_linux[].controller_support` | string | The controller support level |
> | `layout` | string | `TODO` |
> | `status` | number | The status code |

## Example
```
GET https://store.steampowered.com/api/featured
```
```json
{
    "large_capsules": [
        {
            "id": 4078430,
            "type": 0,
            "name": "STAR WARS: Galactic Racer™",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 5999,
            "final_price": 5999,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/3c44afd74567d593c23049525c1b0376ae80e287/capsule_616x353.jpg?t=1791388584",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/13ac6002a7cd1c867f8bf2f650101fe9d91ce4f9/capsule_184x69.jpg?t=1791388584",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4078430/97215eb609882139ce6a28419116be23fcf5ac86/header.jpg?t=1791388584",
            "controller_support": "full"
        }
    ],
    "featured_win": [
        {
            "id": 2010030,
            "type": 0,
            "name": "Denizen",
            "discounted": true,
            "discount_percent": 15,
            "original_price": 1950,
            "final_price": 1657,
            "currency": "EUR",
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
            "id": 3090810,
            "type": 0,
            "name": "Truckful",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1949,
            "final_price": 1754,
            "currency": "EUR",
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
            "id": 2254990,
            "type": 0,
            "name": "Permafrost",
            "discounted": true,
            "discount_percent": 20,
            "original_price": 2499,
            "final_price": 1999,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2254990/322d6c88c579a5ebad51c3dba9d1255b9ec3399a/capsule_616x353.jpg?t=1791551921",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2254990/024db5584cd87b23dd37229e049378f2d4828bdb/capsule_184x69.jpg?t=1791551921",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792774837,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2254990/693eff202c061aaecba330b44d76485a672bea97/header.jpg?t=1791551921"
        },
        {
            "id": 2637940,
            "type": 0,
            "name": "Used Cars Simulator",
            "discounted": true,
            "discount_percent": 40,
            "original_price": 1999,
            "final_price": 1199,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2637940/63c300c9275fa041120795476805321df78ff11f/capsule_616x353.jpg?t=1791543776",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2637940/f421c44acbf4484a7786f7310813d93ef0e6ed5d/capsule_184x69.jpg?t=1791543776",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792753200,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2637940/657fa22f73d14b4b5b58bcf265960fd97c5e7139/header_alt_assets_7.jpg?t=1791543776"
        },
        {
            "id": 3031880,
            "type": 0,
            "name": "Car Park Capital",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1649,
            "final_price": 1484,
            "currency": "EUR",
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
            "id": 4718490,
            "type": 0,
            "name": "Much Bigger Than my Boyfriend",
            "discounted": true,
            "discount_percent": 32,
            "original_price": 1349,
            "final_price": 917,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/44a7970ca16ebc3b690d129b541f37afdf45b52d/capsule_616x353.jpg?t=1791538580",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/3f26693f1bcd8eaae0c28d0555582ebe005fe4b5/capsule_184x69.jpg?t=1791538580",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792774818,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/af6ff2406e8bb37ef3188b54078dc2346cbec19e/header.jpg?t=1791538580",
            "controller_support": "full"
        },
        {
            "id": 4968640,
            "type": 0,
            "name": "Japanese Ramen Simulator",
            "discounted": true,
            "discount_percent": 15,
            "original_price": 1549,
            "final_price": 1316,
            "currency": "EUR",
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
            "id": 4233960,
            "type": 0,
            "name": "Do Disciplinary Committee Members Dream of Succubi?",
            "discounted": true,
            "discount_percent": 20,
            "original_price": 1549,
            "final_price": 1239,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4233960/af02a3dfe2d66255a1a68593e9cd7053900c0a0f/capsule_616x353.jpg?t=1791518404",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4233960/6ffb80c885865facc47ab9a815747702d6205f3e/capsule_184x69.jpg?t=1791518404",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792688402,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4233960/d706f01a7c37e3aaa220b69dc5289a399d961e09/header.jpg?t=1791518404"
        },
        {
            "id": 4321030,
            "type": 0,
            "name": "MalO On Camera Deluxxx",
            "discounted": true,
            "discount_percent": 15,
            "original_price": 689,
            "final_price": 585,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4321030/79d87ee20a2159692c3f9dd2cf966ba958cfeec1/capsule_616x353.jpg?t=1791518760",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4321030/37287cfaafdc31851289141dbff4ebd806fea400/capsule_184x69.jpg?t=1791518760",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792083622,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4321030/42b95000344b0e455a5026acb1ceb36dc242fc4d/header.jpg?t=1791518760"
        },
        {
            "id": 2593290,
            "type": 0,
            "name": "Dragon's Dogma 2: Dark Arisen Expansion",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2999,
            "final_price": 2999,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/32c0344788eaed60230633db5fcf9ee4c9132ad9/capsule_616x353.jpg?t=1791505231",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/a435e9998c19a773d933eebdbe7c76ed161adef9/capsule_184x69.jpg?t=1791505231",
            "windows_available": true,
            "mac_available": false,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2593290/f0224a5ef749d5211a09e6daede81d5b428faf2a/header.jpg?t=1791505231"
        }
    ],
    "featured_mac": [
        {
            "id": 3090810,
            "type": 0,
            "name": "Truckful",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1949,
            "final_price": 1754,
            "currency": "EUR",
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
            "id": 4718490,
            "type": 0,
            "name": "Much Bigger Than my Boyfriend",
            "discounted": true,
            "discount_percent": 32,
            "original_price": 1349,
            "final_price": 917,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/44a7970ca16ebc3b690d129b541f37afdf45b52d/capsule_616x353.jpg?t=1791538580",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/3f26693f1bcd8eaae0c28d0555582ebe005fe4b5/capsule_184x69.jpg?t=1791538580",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792774818,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/af6ff2406e8bb37ef3188b54078dc2346cbec19e/header.jpg?t=1791538580",
            "controller_support": "full"
        },
        {
            "id": 1965550,
            "type": 0,
            "name": "Wildaria",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1549,
            "final_price": 1394,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1965550/35ceca8a7932f6794f4ef5471fbfb21d2dca89ae/capsule_616x353.jpg?t=1791508763",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1965550/f65b23d6bd50a5fd8e34cea148615332abae50a2/capsule_184x69.jpg?t=1791508763",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792083658,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1965550/658e05edaf2bc5b2f9db1ab02d22bf309c62b568/header.jpg?t=1791508763",
            "controller_support": "full"
        },
        {
            "id": 2184080,
            "type": 0,
            "name": "Echo Weaver",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1899,
            "final_price": 1709,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2184080/66f2a4bd7fe1a11254b4d149fa3ba854cb3d57df/capsule_616x353_alt_assets_0.jpg?t=1791515078",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2184080/b3e84b1c37a1311a8c12b906e0c198966b9a0bf0/capsule_184x69_alt_assets_0.jpg?t=1791515078",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792688407,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2184080/398c0bbc005fe63ffc0025c1fb4e88e3c0f6af97/header_alt_assets_0.jpg?t=1791515078",
            "controller_support": "full"
        },
        {
            "id": 3155980,
            "type": 0,
            "name": "Stranded & Naked",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1099,
            "final_price": 989,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/4e9df7d32408407a121ee542e62444eb07ad6f2e/capsule_616x353.jpg?t=1791555944",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/2a3c2b32a947504016006d8c0068901995bbd828/capsule_184x69.jpg?t=1791555944",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792688444,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/46d316398000f749a875da8783d0bd3526710e76/header.jpg?t=1791555944"
        },
        {
            "id": 3232690,
            "type": 0,
            "name": "Maid Cafe Simulator",
            "discounted": true,
            "discount_percent": 20,
            "original_price": 2447,
            "final_price": 1957,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3232690/f66109f4933fffa9193b3e4325f7a863dfed3060/capsule_616x353.jpg?t=1791442792",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3232690/06cba72ec019ba6b975813b3779c72d8ef7fbc82/capsule_184x69.jpg?t=1791442792",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1792429250,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3232690/972d98e9f088075e81e205dc8dbd5edebcc876d1/header.jpg?t=1791442792"
        },
        {
            "id": 3917700,
            "type": 0,
            "name": "Dicevaders",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1499,
            "final_price": 1349,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3917700/142caab16eebd265c8af42be2f8e2b990e89eef5/capsule_616x353_alt_assets_2.jpg?t=1791487992",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3917700/d5a967952c550f7f59e188e77a9a4ba0bfe4839d/capsule_184x69_alt_assets_2.jpg?t=1791487992",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "discount_expiration": 1791910856,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3917700/c17c7fcf2494a8e006d4f51809914d4f1ffb09aa/header_alt_assets_2.jpg?t=1791487992",
            "controller_support": "full"
        },
        {
            "id": 3850550,
            "type": 0,
            "name": "Isekai: Waifu Overlord",
            "discounted": false,
            "discount_percent": 0,
            "original_price": null,
            "final_price": 0,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3850550/a44da2f3c1c71f5b8097e404f504128206399ae8/capsule_616x353_alt_assets_3.jpg?t=1791194710",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3850550/026eb679d36b5bdfe93d156d3ed3121b45a49752/capsule_184x69_alt_assets_3.jpg?t=1791194710",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3850550/74947f5e14256d2b9c3a8da5276290274668666b/header_alt_assets_3.jpg?t=1791194710"
        },
        {
            "id": 5064340,
            "type": 0,
            "name": "DinoBones: Tidy Up the Museum",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 615,
            "final_price": 615,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/9f18babb9c24813b3431076faaf7d2938ea14347/capsule_616x353.jpg?t=1791107014",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/24fe74f5d610206d69091b210838e6c0ff3bec5e/capsule_184x69.jpg?t=1791107014",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/0dd27279063d7b37f3e143571c3848bea4502e9b/header.jpg?t=1791107014",
            "controller_support": "full"
        },
        {
            "id": 4019220,
            "type": 0,
            "name": "Dressmaker",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 1547,
            "final_price": 1547,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4019220/dde8e789013d3ff938c10dffa3689e6977b0672c/capsule_616x353.jpg?t=1791464969",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4019220/7f07d1dd7a97e00694481ee7747940989dc5820c/capsule_184x69.jpg?t=1791464969",
            "windows_available": true,
            "mac_available": true,
            "linux_available": false,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4019220/f1cd08127872e60e4c47a4bc3e40d682d94741bf/header.jpg?t=1791464969"
        }
    ],
    "featured_linux": [
        {
            "id": 3090810,
            "type": 0,
            "name": "Truckful",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1949,
            "final_price": 1754,
            "currency": "EUR",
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
            "id": 3031880,
            "type": 0,
            "name": "Car Park Capital",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1649,
            "final_price": 1484,
            "currency": "EUR",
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
            "id": 4718490,
            "type": 0,
            "name": "Much Bigger Than my Boyfriend",
            "discounted": true,
            "discount_percent": 32,
            "original_price": 1349,
            "final_price": 917,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/44a7970ca16ebc3b690d129b541f37afdf45b52d/capsule_616x353.jpg?t=1791538580",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/3f26693f1bcd8eaae0c28d0555582ebe005fe4b5/capsule_184x69.jpg?t=1791538580",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792774818,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4718490/af6ff2406e8bb37ef3188b54078dc2346cbec19e/header.jpg?t=1791538580",
            "controller_support": "full"
        },
        {
            "id": 3155980,
            "type": 0,
            "name": "Stranded & Naked",
            "discounted": true,
            "discount_percent": 10,
            "original_price": 1099,
            "final_price": 989,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/4e9df7d32408407a121ee542e62444eb07ad6f2e/capsule_616x353.jpg?t=1791555944",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/2a3c2b32a947504016006d8c0068901995bbd828/capsule_184x69.jpg?t=1791555944",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792688444,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3155980/46d316398000f749a875da8783d0bd3526710e76/header.jpg?t=1791555944"
        },
        {
            "id": 4699770,
            "type": 0,
            "name": "Babel Legacy",
            "discounted": true,
            "discount_percent": 20,
            "original_price": 519,
            "final_price": 415,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4699770/853dd1ac6e2aa7476386263434cbd2890d3826bf/capsule_616x353.jpg?t=1791558985",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4699770/d1b1768174a679272c1666eb902ab297d73f128d/capsule_184x69.jpg?t=1791558985",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "discount_expiration": 1792602026,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4699770/09c887a8e7c619ef904e5e331479409771eab84b/header.jpg?t=1791558985"
        },
        {
            "id": 5064340,
            "type": 0,
            "name": "DinoBones: Tidy Up the Museum",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 615,
            "final_price": 615,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/9f18babb9c24813b3431076faaf7d2938ea14347/capsule_616x353.jpg?t=1791107014",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/24fe74f5d610206d69091b210838e6c0ff3bec5e/capsule_184x69.jpg?t=1791107014",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/5064340/0dd27279063d7b37f3e143571c3848bea4502e9b/header.jpg?t=1791107014",
            "controller_support": "full"
        },
        {
            "id": 3936270,
            "type": 0,
            "name": "It's Fine",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 999,
            "final_price": 999,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3936270/a28d54c7a162f15da558f310e4a479b516bbed90/capsule_616x353.jpg?t=1790225431",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3936270/469226b6b110174ab34adee91c1413fdd4de7c82/capsule_184x69.jpg?t=1790225431",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3936270/51c36d1ba7b271c68ab3e20c164b55f4a7109459/header.jpg?t=1790225431"
        },
        {
            "id": 4705510,
            "type": 0,
            "name": "Happy Wheels",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 499,
            "final_price": 499,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4705510/a8561b95320fbf49e1c9c045f7acbd55f0513038/capsule_616x353.jpg?t=1791030748",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4705510/c5e87568b6d7a5b000e4641c973fb721db1c4252/capsule_184x69.jpg?t=1791030748",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4705510/acd7fedba57cc1d506f18886ae6c937f754da6c1/header.jpg?t=1791030748"
        },
        {
            "id": 2887580,
            "type": 0,
            "name": "Active Matter",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 2999,
            "final_price": 2999,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2887580/6a450d136d94c19443cccc06dedd553f7f2aa593/capsule_616x353.jpg?t=1790331280",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2887580/252fece2d2d53e0dea48671c13a9d7e3cc4473b2/capsule_184x69.jpg?t=1790331280",
            "windows_available": true,
            "mac_available": false,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/2887580/191801a8de4db48075ef195473a922391cb4c6de/header.jpg?t=1790331280",
            "controller_support": "full"
        },
        {
            "id": 4739660,
            "type": 0,
            "name": "Drag'n Wash",
            "discounted": false,
            "discount_percent": 0,
            "original_price": 1549,
            "final_price": 1549,
            "currency": "EUR",
            "large_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4739660/a1812c31e87957cdbf1840ceffda393d9b437d53/capsule_616x353.jpg?t=1789341978",
            "small_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4739660/bc50d239d78353955d8afdd241ceccaeb92e93d2/capsule_184x69.jpg?t=1789341978",
            "windows_available": true,
            "mac_available": true,
            "linux_available": true,
            "streamingvideo_available": false,
            "header_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/4739660/e837f81aebb36b458512fa562a322c218dde1f7c/header.jpg?t=1789341978",
            "controller_support": "full"
        }
    ],
    "layout": "defcon1",
    "status": 1
}
```