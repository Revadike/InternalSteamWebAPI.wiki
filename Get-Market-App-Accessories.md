# GET /market/appaccessories/:appid

Returns the market accessory filters of a game on the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/appaccessories/:appid`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `facets` | array | The accessory filters |
> | `facets[].internal_type` | string | The internal identifier of the accessory type |
> | `facets[].localized_type` | string | The localized name of the accessory type |
> | `facets[].facets` | array | The filter values of the accessory type |
> | `facets[].facets[].localized_facet` | string | The localized name of the filter value |
> | `facets[].facets[].matches` | number | The number of matching items |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | An empty array |

## Example
```
GET https://steamcommunity.com/market/appaccessories/730
```
```json
{
    "success": true,
    "facets": [
        {
            "internal_type": "CSGO_Tool_Keychain",
            "localized_type": "Charm",
            "facets": [
                {"localized_facet":"Charm | Backsplash","matches":2855},
                {"localized_facet":"Charm | Stitch-Loaded","matches":2557},
                {"localized_facet":"Charm | Baby's AK","matches":2303},
                // ...
            ]
        },
        {
            "internal_type": "CSGO_Tool_Sticker",
            "localized_type": "Sticker",
            "facets": [
                {"localized_facet":"Sticker | Mirage (Gold)","matches":51606},
                {"localized_facet":"Sticker | Dust II (Gold)","matches":32123},
                {"localized_facet":"Sticker | BLAST.tv (Gold) | Paris 2023","matches":29953},
                // ...
            ]
        }
    ]
}
```
