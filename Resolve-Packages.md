# GET /actions/ajaxresolvepackages

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/actions/ajaxresolvepackages`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `packageids` | string | Yes | CSV of package ids (max 200) |
> | `cc` | string | Yes | The country code of the region (e.g. `US`) |
> | `l` | string | Yes | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[]packageid` | number | The Steam package ID |
> | `[]name` | string | The name |
> | `[]formatted_orig_price` | string | The original price (formatted) |
> | `[]orig_price_cents` | number | `TODO` |
> | `[]formatted_final_price` | string | The final price (formatted) |
> | `[]release_date` | string | The release date |
> | `[]available_windows` | boolean | Whether it is available on Windows |
> | `[]available_mac` | boolean | Whether it is available on macOS |
> | `[]available_linux` | boolean | Whether it is available on Linux |
> | `[]support_vrhmd` | boolean | Whether it supports VR headsets |
> | `[]support_vrhmd_only` | boolean | Whether it only supports VR headsets |
> | `[]creator_clan_ids[]` | array | The account IDs of the creator groups |
> | `[]localized_langs[]` | array | The localized languages |
> | `[]final_price_cents` | number | `TODO` |
> | `[]coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `[]no_main_cap` | boolean | Whether the main capsule is missing |
> | `[]deck_compatibility_category` | number | The Deck compatibility category |
> | `[]discount_percent` | number | The discount percentage |
> | `[]header_image_url` | string | URL of the header image |
> | `[]main_capsule` | string | URL of the main capsule image |
> | `[]library_asset` | string | URL of the library asset |

## Example
```
GET https://store.steampowered.com/actions/ajaxresolvepackages?packageids=469&cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
[
    {
        "appids": [
            220,
            320,
            380,
            420,
            340,
            400,
            440
        ],
        "packageid": 469,
        "name": "The Orange Box",
        "formatted_orig_price": "",
        "orig_price_cents": 1949,
        "formatted_final_price": "19,49€",
        "release_date": "1191999840",
        "available_windows": true,
        "available_mac": false,
        "available_linux": true,
        "support_vrhmd": false,
        "support_vrhmd_only": false,
        "creator_clan_ids": [
            4,
            33078398
        ],
        "localized_langs": [],
        "final_price_cents": 1949,
        "coming_soon": false,
        "no_main_cap": false,
        "deck_compatibility_category": 2,
        "discount_percent": 0,
        "header_image_url": "https://shared.fastly.steamstatic.com/store_item_assets/steam/subs/469/header_ratio.jpg?t=1731708472",
        "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/subs/469/capsule_616x353.jpg?t=1731708472",
        "library_asset": "https://shared.fastly.steamstatic.com/store_item_assets/steam/subs/469/library_600x900.jpg?t=1731708472"
    }
]
```