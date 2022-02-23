# GET /saleaction/ajaxgetdeckappcompatibilityreport

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/saleaction/ajaxgetdeckappcompatibilityreport`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `nAppID` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `cc` | string | No | Country code |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Seems always `1`? |
> | `results` | object | Data from the Steam Deck compatibility report |
> | `results.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `results.resolved_category` | number | The compatibility category:<br><ul><li>`1` = ![](https://store.cloudflare.steamstatic.com/public/shared/images/ico/ico-deck-unsupported.svg) Unsupported </li><li>`2` = ![](https://store.cloudflare.steamstatic.com/public/shared/images/ico/ico-deck-playable.svg) Playable </li><li>`3` = ![](https://store.cloudflare.steamstatic.com/public/shared/images/ico/ico-deck-verified.svg) Verified </li></ul>|
> | `results.resolved_items[]` | array | All test results |
> | `results.resolved_items[].display_type` | number | This test's display type:<br><ul><li>`1` = Note</li><li>`2` = Fail</li><li>`3` = Info</li><li>`4` = Checkmark</li></ul> |
> | `results.resolved_items[].loc_token` | string | This test's localization label (E.g. [English](https://github.com/SteamDatabase/SteamTracking/blob/4950239bfebb9599a361991ceebb698c1557b7bd/steamcommunity.com/public/javascript/applications/community/localization/shared_english.json#L1885)) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetdeckappcompatibilityreport?nAppID=440&l=english&cc=US
```
```json
{
    "success": 1,
    "results": {
        "appid": 440,
        "resolved_category": 2,
        "resolved_items": [
            {
                "display_type": 3,
                "loc_token": "#SteamDeckVerified_TestResult_DefaultControllerConfigNotFullyFunctional"
            },
            {
                "display_type": 3,
                "loc_token": "#SteamDeckVerified_TestResult_ControllerGlyphsDoNotMatchDeckDevice"
            },
            {
                "display_type": 3,
                "loc_token": "#SteamDeckVerified_TestResult_InterfaceTextIsNotLegible"
            },
            {
                "display_type": 4,
                "loc_token": "#SteamDeckVerified_TestResult_DefaultConfigurationIsPerformant"
            },
            {
                "display_type": 1,
                "loc_token": "#SteamDeckVerified_TestResult_ExternalControllersNotSupportedPrimaryPlayer"
            }
        ]
    }
}
```