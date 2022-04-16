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
> | `cc` | string | Yes | Country code |
> | `l` | string | Yes | Language |
> | `origin` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | `TODO` |
> | `[]appids[]` | array | `TODO` |
> | `[]packageid` | number | `TODO` |
> | `[]name` | string | `TODO` |
> | `[]formatted_orig_price` | string | `TODO` |
> | `[]orig_price_cents` | number | `TODO` |
> | `[]formatted_final_price` | string | `TODO` |
> | `[]release_date` | string | `TODO` |
> | `[]available_windows` | boolean | `TODO` |
> | `[]available_mac` | boolean | `TODO` |
> | `[]available_linux` | boolean | `TODO` |
> | `[]support_vrhmd` | boolean | `TODO` |
> | `[]support_vrhmd_only` | boolean | `TODO` |
> | `[]creator_clan_ids[]` | array | `TODO` |
> | `[]localized_langs[]` | array | `TODO` |
> | `[]final_price_cents` | number | `TODO` |
> | `[]coming_soon` | boolean | `TODO` |
> | `[]no_main_cap` | boolean | `TODO` |
> | `[]deck_compatibility_category` | number | `TODO` |
> | `[]discount_percent` | number | `TODO` |
> | `[]header_image_url` | string | `TODO` |
> | `[]main_capsule` | string | `TODO` |
> | `[]library_asset` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/actions/ajaxresolvepackages?packageids=469&cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
[
    {
        "appids": [
            220,
            380,
            420,
            400,
            440
        ],
        "packageid": 469,
        "name": "The Orange Box",
        "formatted_orig_price": "",
        "orig_price_cents": 1679,
        "formatted_final_price": "16,79€",
        "release_date": "1191999840",
        "available_windows": true,
        "available_mac": true,
        "available_linux": true,
        "support_vrhmd": false,
        "support_vrhmd_only": false,
        "creator_clan_ids": [
            4,
            33078398
        ],
        "localized_langs": [
            0
        ],
        "final_price_cents": 1679,
        "coming_soon": false,
        "no_main_cap": false,
        "deck_compatibility_category": 0,
        "discount_percent": 0,
        "header_image_url": "",
        "main_capsule": "https://cdn.cloudflare.steamstatic.com/steam/subs/469/capsule_616x353.jpg?t=1577609887",
        "library_asset": "https://cdn.cloudflare.steamstatic.com/steam/subs/469/library_600x900.jpg?t=1577609887"
    }
]
```