# GET /dynamicstore/userdata

## Request
> **Authenticated**: yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/dynamicstore/userdata`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `id` | number | no | The Steam account number (["W"-part in SteamID3](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID)) |
> | `cc` | string | no | The country code of the region (e.g. `US`) |
> | `v` | number | no | Version, used for cache-control (any other key name would suffice too) |

## Response
### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgWishlist` | object | `TODO` |
> | `rgOwnedPackages` | object | `TODO` |
> | `rgOwnedApps` | object | `TODO` |
> | `rgFollowedApps` | object | `TODO` |
> | `rgMasterSubApps` | object | `TODO` |
> | `rgPackagesInCart` | object | `TODO` |
> | `rgAppsInCart` | object | `TODO` |
> | `rgRecommendedTags` | object | `TODO` |
> | `rgIgnoredApps` | object | `TODO` |
> | `rgIgnoredPackages` | object | `TODO` |
> | `rgCurators` | object | `TODO` |
> | `rgCuratorsIgnored` | object | `TODO` |
> | `rgCurations` | object | `TODO` |
> | `bShowFilteredUserReviewScores` | boolean | `TODO` |
> | `rgCreatorsFollowed` | object | `TODO` |
> | `rgCreatorsIgnored` | object | `TODO` |
> | `rgExcludedTags` | object | `TODO` |
> | `rgExcludedContentDescriptorIDs` | object | `TODO` |
> | `rgAutoGrantApps` | object | `TODO` |
> | `rgRecommendedApps` | object | `TODO` |
> | `rgPreferredPlatforms` | object | `TODO` |
> | `rgPrimaryLanguage` | number | `TODO` |
> | `rgSecondaryLanguages` | object | `TODO` |
> | `bAllowAppImpressions` | boolean | `TODO` |
> | `nRemainingCartDiscount` | number | `TODO` |
> | `nTotalCartDiscount` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/dynamicstore/userdata
```
```json
VM214:1 {
    "rgWishlist": [],
    "rgOwnedPackages": [],
    "rgOwnedApps": [],
    "rgFollowedApps": [],
    "rgMasterSubApps": [],
    "rgPackagesInCart": [],
    "rgAppsInCart": [],
    "rgRecommendedTags": [
        {
            "tagid": 492,
            "name": "Indie"
        },
        {
            "tagid": 19,
            "name": "Action"
        },
        {
            "tagid": 21,
            "name": "Adventure"
        },
        {
            "tagid": 597,
            "name": "Casual"
        },
        {
            "tagid": 599,
            "name": "Simulation"
        },
        {
            "tagid": 9,
            "name": "Strategy"
        },
        {
            "tagid": 122,
            "name": "RPG"
        },
        {
            "tagid": 493,
            "name": "Early Access"
        },
        {
            "tagid": 4182,
            "name": "Singleplayer"
        },
        {
            "tagid": 113,
            "name": "Free to Play"
        }
    ],
    "rgIgnoredApps": [],
    "rgIgnoredPackages": [],
    "rgCurators": [],
    "rgCuratorsIgnored": [],
    "rgCurations": [],
    "bShowFilteredUserReviewScores": true,
    "rgCreatorsFollowed": [],
    "rgCreatorsIgnored": [],
    "rgExcludedTags": [],
    "rgExcludedContentDescriptorIDs": [
        3,
        4
    ],
    "rgAutoGrantApps": [],
    "rgRecommendedApps": [],
    "rgPreferredPlatforms": [],
    "rgPrimaryLanguage": null,
    "rgSecondaryLanguages": [],
    "bAllowAppImpressions": false,
    "nRemainingCartDiscount": 0,
    "nTotalCartDiscount": 0
}
```