# GET /actions/GameAvatars/

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/GameAvatars/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `json` | string | No | Whether to return JSON (`1`) instead of HTML |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `baseAvaLink` | string | `TODO` |
> | `rgRecentGames[]` | array | `TODO` |
> | `rgRecentGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgRecentGames[].name` | string | The name |
> | `rgRecentGames[].avatar_count` | number | The number of avatars |
> | `rgRecentGames[].avatars[]` | array | The avatars |
> | `rgRecentGames[].avatars[].ordinal` | number | The ordinal |
> | `rgRecentGames[].avatars[].avatar_hash` | string | The avatar hash |
> | `rgOwnedGames[]` | array | `TODO` |
> | `rgOwnedGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgOwnedGames[].name` | string | The name |
> | `rgOwnedGames[].avatar_count` | number | The number of avatars |
> | `rgOwnedGames[].avatars[]` | array | The avatars |
> | `rgOwnedGames[].avatars[].ordinal` | number | The ordinal |
> | `rgOwnedGames[].avatars[].avatar_hash` | string | The avatar hash |
> | `rgOtherGames[]` | array | `TODO` |
> | `rgOtherGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgOtherGames[].name` | string | The name |
> | `rgOtherGames[].avatar_count` | number | The number of avatars |
> | `rgOtherGames[].avatars[]` | array | The avatars |
> | `rgOtherGames[].avatars[].ordinal` | number | The ordinal |
> | `rgOtherGames[].avatars[].avatar_hash` | string | The avatar hash |

## Example
```
GET https://steamcommunity.com/actions/GameAvatars/?json=1
```
```json
{
    "baseAvaLink": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/avatars/",
    "rgRecentGames": [
        {
            "appid": 1545560,
            "name": "Shadow Gambit: The Cursed Crew",
            "avatar_count": 14,
            "avatars": [
                {
                    "ordinal": 1,
                    "avatar_hash": "cecd257c209569f2f61efa6c28c3f0f7b3f5b9d8"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "bcdda0a12593a03a1e6326b1499511d17a2ded1e"
                },
                {
                    "ordinal": 5,
                    "avatar_hash": "e201cd3f6213caac94f8b85c5b6d79e0fcaeac19"
                },
                {
                    "ordinal": 6,
                    "avatar_hash": "d5887c82676e5818ff9fe5c7bcfb00299f69377a"
                },
                {
                    "ordinal": 8,
                    "avatar_hash": "dc69b7b4548fb06ff3e062976e0bcedc26e250db"
                },
                {
                    "ordinal": 9,
                    "avatar_hash": "22701c058a1399c70ab8f118c4edeb36f75e1788"
                }
            ]
        }
    ],
    "rgOwnedGames": [
        {
            "appid": 604590,
            "name": " Build & Battle",
            "avatar_count": 4,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "15480e1ca1abecb2bdde8fb3d5e36f4c4d8f1112"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "fda77408b39a0309a873112b662b61b247396809"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "24442dbfaa6fe470cf7fcec3da09637257eca17f"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "410891fc285d9b736e248d7982d8f4f21f685443"
                }
            ]
        },
        // ...
    ],
    "rgOtherGames": [
        {
            "appid": 3909430,
            "name": "\"217\" A Psychological Survival Thriller",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "b078086455a19e3587df126ca71ac9a139cde3bf"
                }
            ]
        },
        // ...
    ]
}
```