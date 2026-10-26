# GET /market/appfilters/:appid

Returns the item filters for a game on the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/appfilters/:appid`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `facets` | object | The item filters, keyed by `:facet` (e.g. `440_Class`) |
> | `facets.:facet.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `facets.:facet.name` | string | The name |
> | `facets.:facet.localized_name` | string | The localized name |
> | `facets.:facet.tags` | object | The filter values, keyed by `:tag` |
> | `facets.:facet.tags.:tag.localized_name` | string | The localized name |
> | `facets.:facet.tags.:tag.matches` | string | The number of matching items, formatted with thousands separators |
> | `facets.:facet.tags.:tag.color` | string | The hex color of the tag |

## Example
```
GET https://steamcommunity.com/market/appfilters/440
```
```json
{
    "success": true,
    "facets": {
        "440_Class": {
            "appid": 440,
            "name": "Class",
            "localized_name": "Class",
            "tags": {
                "Pyro": {
                    "localized_name": "Pyro",
                    "matches": "181,362"
                },
                "Soldier": {
                    "localized_name": "Soldier",
                    "matches": "177,893"
                },
                "Scout": {
                    "localized_name": "Scout",
                    "matches": "177,511"
                }
            }
        },
        "440_Quality": {
            "appid": 440,
            "name": "Quality",
            "localized_name": "Quality",
            "tags": {
                "Unique": {
                    "color": "7D6D00",
                    "localized_name": "Unique",
                    "matches": "352,585"
                },
                "paintkitweapon": {
                    "color": "FAFAFA",
                    "localized_name": "Decorated Weapon",
                    "matches": "95,228"
                },
                "strange": {
                    "color": "CF6A32",
                    "localized_name": "Strange",
                    "matches": "70,295"
                }
            }
        }
    }
}
```
