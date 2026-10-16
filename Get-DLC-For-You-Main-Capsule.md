# GET /contenthub/ajaxgetdlcforyoumaincapsule

Returns the DLC-for-you main capsule: base games and their recommended DLC, keyed by base-game AppID.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxgetdlcforyoumaincapsule`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `dlc_appids` | object | The DLC recommendations keyed by base-game AppID |
> | `dlc_appids.:appid[]` | array | The recommended DLC Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) for the base game |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetdlcforyoumaincapsule
```
```json
{
    "success": 1,
    "dlc_appids": {
        "8930": [
            235580,
            16870
        ],
        "24010": [
            4518500,
            4518580,
            325971
        ],
        "39210": [
            2649240
        ],
        "47890": [
            47893,
            47898,
            47894
        ]
    }
}
```
