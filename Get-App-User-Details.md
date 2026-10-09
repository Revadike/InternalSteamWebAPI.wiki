# GET /api/appuserdetails

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/appuserdetails`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | string | Yes | CSV of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) to return details of. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | object | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `:appid.success` | boolean | `true` if successful, else `false` |
> | `:appid.data` | object | Information about apps & users in the context of the Steam account logged in to storefront. |
> | `:appid.data.friendswant[]` | array | Array of friends who want it, and their playtimes. |
> | `:appid.data.friendswant[].steamid` | string | The friend's [SteamID64](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID) |
> | `:appid.data.friendswant[].playtime_twoweeks` | number |  The total number of minutes played in the last 2 weeks. |
> | `:appid.data.friendswant[].playtime_total` | number | The total number of minutes played "on record", since Steam began tracking total playtime in early 2009. |
> | `:appid.data.friendsown[]` | array | Array of friends who own it, and their playtimes. |
> | `:appid.data.friendsown[].steamid` | string | The friend's [SteamID64](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID) |
> | `:appid.data.friendsown[].playtime_twoweeks` | number |  The total number of minutes played in the last 2 weeks. |
> | `:appid.data.friendsown[].playtime_total` | number | The total number of minutes played "on record", since Steam began tracking total playtime in early 2009. |
> | `:appid.data.recommendations` | object | The friend recommendations |
> | `:appid.data.recommendations.totalfriends` | number | Amount of friends who recommended it. |
> | `:appid.data.recommendations.friends[]` | array | Array of friends who recommended it. |
> | `:appid.data.recommendations.friends[].steamid` | string | The friend's [SteamID64](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID) |
> | `:appid.data.recommendations.friends[].timestamp` | number | The creation timestamp (UNIX) of the worded recommendation. |
> | `:appid.data.recommendations.friends[].recommendation` | string | The content/text of the worded recommendation. |
> | `:appid.data.recommendations.friends[].commentcount` | number | The amount of comments left on the worded recommendation. |
> | `:appid.data.added_to_wishlist` | boolean | Indicates inclusion in wishlist. |
> | `:appid.data.is_owned` | boolean | Indicates ownership. Omitted when `false`. |

## Example
```
GET https://store.steampowered.com/api/appuserdetails?appids=440
```
```json
{
    "440": {
        "success": true,
        "data": {
            "friendsown": [
                {
                    "steamid": "76561198102767019",
                    "playtime_twoweeks": 1,
                    "playtime_total": 7608
                },
                {
                    "steamid": "76561198110487681",
                    "playtime_twoweeks": 133,
                    "playtime_total": 4431
                },
                {
                    "steamid": "76561197963550511",
                    "playtime_twoweeks": 107,
                    "playtime_total": 14406
                },
                {
                    "steamid": "76561198025858988",
                    "playtime_twoweeks": 186,
                    "playtime_total": 18313
                },
                {
                    "steamid": "76561198026221141",
                    "playtime_twoweeks": 191,
                    "playtime_total": 15751
                },
                {
                    "steamid": "76561198041335496",
                    "playtime_twoweeks": 6475,
                    "playtime_total": 2014109
                },
                {
                    "steamid": "76561198073355162",
                    "playtime_twoweeks": 1,
                    "playtime_total": 725
                },
                {
                    "steamid": "76561198105279930",
                    "playtime_twoweeks": 241,
                    "playtime_total": 4919
                },
                {
                    "steamid": "76561198219343843",
                    "playtime_twoweeks": 3,
                    "playtime_total": 2646
                },
                {
                    "steamid": "76561198003100316",
                    "playtime_twoweeks": 1,
                    "playtime_total": 3120
                },
                {
                    "steamid": "76561198020746864",
                    "playtime_twoweeks": 1,
                    "playtime_total": 1113
                },
                {
                    "steamid": "76561198031053036",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1
                },
                {
                    "steamid": "76561198031911492",
                    "playtime_twoweeks": 0,
                    "playtime_total": 5259
                },
                {
                    "steamid": "76561198037492730",
                    "playtime_twoweeks": 0,
                    "playtime_total": 224
                },
                {
                    "steamid": "76561198044235331",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3177
                },
                {
                    "steamid": "76561198048034942",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1209
                },
                {
                    "steamid": "76561198074021520",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7801
                },
                {
                    "steamid": "76561198081241236",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7940
                },
                {
                    "steamid": "76561198093753361",
                    "playtime_twoweeks": 0,
                    "playtime_total": 12677
                },
                {
                    "steamid": "76561198124648739",
                    "playtime_twoweeks": 0,
                    "playtime_total": 11667
                },
                {
                    "steamid": "76561198129608431",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3019
                },
                {
                    "steamid": "76561198130681041",
                    "playtime_twoweeks": 0,
                    "playtime_total": 10171
                },
                {
                    "steamid": "76561198134044398",
                    "playtime_twoweeks": 0,
                    "playtime_total": 441
                },
                {
                    "steamid": "76561198140270411",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3115
                },
                {
                    "steamid": "76561198152760885",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1472
                },
                {
                    "steamid": "76561198154832318",
                    "playtime_twoweeks": 0,
                    "playtime_total": 44113
                },
                {
                    "steamid": "76561198186188403",
                    "playtime_twoweeks": 0,
                    "playtime_total": 280
                },
                {
                    "steamid": "76561198192399786",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7707
                },
                {
                    "steamid": "76561197993698981",
                    "playtime_twoweeks": 0,
                    "playtime_total": 4907
                },
                {
                    "steamid": "76561197996136170",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1106
                },
                {
                    "steamid": "76561197997135457",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6895
                },
                {
                    "steamid": "76561197997896525",
                    "playtime_twoweeks": 0,
                    "playtime_total": 50796
                },
                {
                    "steamid": "76561198001197660",
                    "playtime_twoweeks": 0,
                    "playtime_total": 409
                },
                {
                    "steamid": "76561198001221571",
                    "playtime_twoweeks": 0,
                    "playtime_total": 17
                },
                {
                    "steamid": "76561198001468649",
                    "playtime_twoweeks": 0,
                    "playtime_total": 4792
                },
                {
                    "steamid": "76561198002422713",
                    "playtime_twoweeks": 0,
                    "playtime_total": 15155
                },
                {
                    "steamid": "76561198003041763",
                    "playtime_twoweeks": 0,
                    "playtime_total": 81
                },
                {
                    "steamid": "76561198006204984",
                    "playtime_twoweeks": 0,
                    "playtime_total": 228
                },
                {
                    "steamid": "76561198012606177",
                    "playtime_twoweeks": 0,
                    "playtime_total": 13453
                },
                {
                    "steamid": "76561198013317302",
                    "playtime_twoweeks": 0,
                    "playtime_total": 651
                },
                {
                    "steamid": "76561198013720263",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1114
                },
                {
                    "steamid": "76561198015276558",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1
                },
                {
                    "steamid": "76561198021086723",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2351
                },
                {
                    "steamid": "76561198026039547",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6953
                },
                {
                    "steamid": "76561198029314576",
                    "playtime_twoweeks": 0,
                    "playtime_total": 10583
                },
                {
                    "steamid": "76561198030559414",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2015
                },
                {
                    "steamid": "76561198196902306",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8
                },
                {
                    "steamid": "76561198214248189",
                    "playtime_twoweeks": 0,
                    "playtime_total": 13120
                },
                {
                    "steamid": "76561198248053954",
                    "playtime_twoweeks": 0,
                    "playtime_total": 22543
                },
                {
                    "steamid": "76561198324914302",
                    "playtime_twoweeks": 0,
                    "playtime_total": 31
                },
                {
                    "steamid": "76561198846208086",
                    "playtime_twoweeks": 0,
                    "playtime_total": 87
                },
                {
                    "steamid": "76561199022331961",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1470
                },
                {
                    "steamid": "76561197979911851",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7753
                },
                {
                    "steamid": "76561197980638659",
                    "playtime_twoweeks": 0,
                    "playtime_total": 18941
                },
                {
                    "steamid": "76561197981111953",
                    "playtime_twoweeks": 0,
                    "playtime_total": 187
                },
                {
                    "steamid": "76561197990087627",
                    "playtime_twoweeks": 0,
                    "playtime_total": 15865
                },
                {
                    "steamid": "76561197993102536",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1923
                },
                {
                    "steamid": "76561197967139303",
                    "playtime_twoweeks": 0,
                    "playtime_total": 893
                },
                {
                    "steamid": "76561197968343257",
                    "playtime_twoweeks": 0,
                    "playtime_total": 21372
                },
                {
                    "steamid": "76561197969050296",
                    "playtime_twoweeks": 0,
                    "playtime_total": 646
                },
                {
                    "steamid": "76561197969548941",
                    "playtime_twoweeks": 0,
                    "playtime_total": 22638
                },
                {
                    "steamid": "76561199062272600",
                    "playtime_twoweeks": 0,
                    "playtime_total": 835
                },
                {
                    "steamid": "76561199340037810",
                    "playtime_twoweeks": 0,
                    "playtime_total": 186
                },
                {
                    "steamid": "76561197962357486",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1228
                },
                {
                    "steamid": "76561197962630138",
                    "playtime_twoweeks": 0,
                    "playtime_total": 276
                },
                {
                    "steamid": "76561197963251851",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3819
                },
                {
                    "steamid": "76561197960468849",
                    "playtime_twoweeks": 0,
                    "playtime_total": 426
                },
                {
                    "steamid": "76561198025061331",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3
                },
                {
                    "steamid": "76561198025136057",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6465
                },
                {
                    "steamid": "76561198025391492",
                    "playtime_twoweeks": 0,
                    "playtime_total": 13954
                },
                {
                    "steamid": "76561198025455318",
                    "playtime_twoweeks": 0,
                    "playtime_total": 16106
                },
                {
                    "steamid": "76561198026949703",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2265
                },
                {
                    "steamid": "76561198029770579",
                    "playtime_twoweeks": 0,
                    "playtime_total": 11056
                },
                {
                    "steamid": "76561198034072369",
                    "playtime_twoweeks": 0,
                    "playtime_total": 38348
                },
                {
                    "steamid": "76561198034957967",
                    "playtime_twoweeks": 0,
                    "playtime_total": 831
                },
                {
                    "steamid": "76561198036629241",
                    "playtime_twoweeks": 0,
                    "playtime_total": 92062
                },
                {
                    "steamid": "76561198037867621",
                    "playtime_twoweeks": 0,
                    "playtime_total": 730
                },
                {
                    "steamid": "76561198039782130",
                    "playtime_twoweeks": 0,
                    "playtime_total": 30698
                },
                {
                    "steamid": "76561198041196449",
                    "playtime_twoweeks": 0,
                    "playtime_total": 4893
                },
                {
                    "steamid": "76561198043968215",
                    "playtime_twoweeks": 0,
                    "playtime_total": 38823
                },
                {
                    "steamid": "76561198044387084",
                    "playtime_twoweeks": 0,
                    "playtime_total": 57134
                },
                {
                    "steamid": "76561198046147685",
                    "playtime_twoweeks": 0,
                    "playtime_total": 18016
                },
                {
                    "steamid": "76561198054913674",
                    "playtime_twoweeks": 0,
                    "playtime_total": 19047
                },
                {
                    "steamid": "76561198060918057",
                    "playtime_twoweeks": 0,
                    "playtime_total": 566
                },
                {
                    "steamid": "76561198062104460",
                    "playtime_twoweeks": 0,
                    "playtime_total": 10882
                },
                {
                    "steamid": "76561198064569539",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2452
                },
                {
                    "steamid": "76561198068996662",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2104
                },
                {
                    "steamid": "76561198072726781",
                    "playtime_twoweeks": 0,
                    "playtime_total": 105
                },
                {
                    "steamid": "76561198073028592",
                    "playtime_twoweeks": 0,
                    "playtime_total": 565
                },
                {
                    "steamid": "76561198077060964",
                    "playtime_twoweeks": 0,
                    "playtime_total": 4831
                },
                {
                    "steamid": "76561198077381445",
                    "playtime_twoweeks": 0,
                    "playtime_total": 222
                },
                {
                    "steamid": "76561198078176255",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2078
                },
                {
                    "steamid": "76561198078444091",
                    "playtime_twoweeks": 0,
                    "playtime_total": 17171
                },
                {
                    "steamid": "76561198079023012",
                    "playtime_twoweeks": 0,
                    "playtime_total": 410
                },
                {
                    "steamid": "76561198080713530",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8
                },
                {
                    "steamid": "76561198087549902",
                    "playtime_twoweeks": 0,
                    "playtime_total": 95
                },
                {
                    "steamid": "76561198088144433",
                    "playtime_twoweeks": 0,
                    "playtime_total": 13267
                },
                {
                    "steamid": "76561198095707471",
                    "playtime_twoweeks": 0,
                    "playtime_total": 44
                },
                {
                    "steamid": "76561198101523563",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6324
                },
                {
                    "steamid": "76561198103654291",
                    "playtime_twoweeks": 0,
                    "playtime_total": 205
                },
                {
                    "steamid": "76561198106145311",
                    "playtime_twoweeks": 0,
                    "playtime_total": 10
                },
                {
                    "steamid": "76561198107212373",
                    "playtime_twoweeks": 0,
                    "playtime_total": 526
                },
                {
                    "steamid": "76561198107827378",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1565
                },
                {
                    "steamid": "76561198108151492",
                    "playtime_twoweeks": 0,
                    "playtime_total": 5580
                },
                {
                    "steamid": "76561198109083829",
                    "playtime_twoweeks": 0,
                    "playtime_total": 105
                },
                {
                    "steamid": "76561198114805885",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1466
                },
                {
                    "steamid": "76561198114864980",
                    "playtime_twoweeks": 0,
                    "playtime_total": 94952
                },
                {
                    "steamid": "76561198117967228",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8
                },
                {
                    "steamid": "76561198120053766",
                    "playtime_twoweeks": 0,
                    "playtime_total": 756
                },
                {
                    "steamid": "76561198127829609",
                    "playtime_twoweeks": 0,
                    "playtime_total": 10337
                },
                {
                    "steamid": "76561198130545082",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8457
                },
                {
                    "steamid": "76561198139364786",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2579
                },
                {
                    "steamid": "76561198143976801",
                    "playtime_twoweeks": 0,
                    "playtime_total": 49
                },
                {
                    "steamid": "76561198150126284",
                    "playtime_twoweeks": 0,
                    "playtime_total": 145
                },
                {
                    "steamid": "76561198154274745",
                    "playtime_twoweeks": 0,
                    "playtime_total": 174456
                },
                {
                    "steamid": "76561198155124847",
                    "playtime_twoweeks": 0,
                    "playtime_total": 12707
                },
                {
                    "steamid": "76561198158905982",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1732
                },
                {
                    "steamid": "76561198164997231",
                    "playtime_twoweeks": 0,
                    "playtime_total": 18
                },
                {
                    "steamid": "76561198175896083",
                    "playtime_twoweeks": 0,
                    "playtime_total": 259
                },
                {
                    "steamid": "76561198186971774",
                    "playtime_twoweeks": 0,
                    "playtime_total": 828
                },
                {
                    "steamid": "76561198215054327",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2378
                },
                {
                    "steamid": "76561198217979953",
                    "playtime_twoweeks": 0,
                    "playtime_total": 15513
                },
                {
                    "steamid": "76561198253895669",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1034
                },
                {
                    "steamid": "76561198271959043",
                    "playtime_twoweeks": 0,
                    "playtime_total": 23
                },
                {
                    "steamid": "76561198294303838",
                    "playtime_twoweeks": 0,
                    "playtime_total": 5941
                },
                {
                    "steamid": "76561198295203109",
                    "playtime_twoweeks": 0,
                    "playtime_total": 946050
                },
                {
                    "steamid": "76561198326304215",
                    "playtime_twoweeks": 0,
                    "playtime_total": 978
                },
                {
                    "steamid": "76561198358214162",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1
                },
                {
                    "steamid": "76561198359568326",
                    "playtime_twoweeks": 0,
                    "playtime_total": 4
                },
                {
                    "steamid": "76561197993544755",
                    "playtime_twoweeks": 0,
                    "playtime_total": 44
                },
                {
                    "steamid": "76561197994153029",
                    "playtime_twoweeks": 0,
                    "playtime_total": 26679
                },
                {
                    "steamid": "76561197994552478",
                    "playtime_twoweeks": 0,
                    "playtime_total": 192867
                },
                {
                    "steamid": "76561197999993521",
                    "playtime_twoweeks": 0,
                    "playtime_total": 144
                },
                {
                    "steamid": "76561198000076279",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3478
                },
                {
                    "steamid": "76561198001518866",
                    "playtime_twoweeks": 0,
                    "playtime_total": 38631
                },
                {
                    "steamid": "76561198001581508",
                    "playtime_twoweeks": 0,
                    "playtime_total": 16705
                },
                {
                    "steamid": "76561198001678750",
                    "playtime_twoweeks": 0,
                    "playtime_total": 725
                },
                {
                    "steamid": "76561198003115494",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2
                },
                {
                    "steamid": "76561198004872096",
                    "playtime_twoweeks": 0,
                    "playtime_total": 303
                },
                {
                    "steamid": "76561198005725460",
                    "playtime_twoweeks": 0,
                    "playtime_total": 98
                },
                {
                    "steamid": "76561198006325591",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2266
                },
                {
                    "steamid": "76561198006409530",
                    "playtime_twoweeks": 0,
                    "playtime_total": 185289
                },
                {
                    "steamid": "76561198006666606",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8319
                },
                {
                    "steamid": "76561198008593454",
                    "playtime_twoweeks": 0,
                    "playtime_total": 957
                },
                {
                    "steamid": "76561198011161619",
                    "playtime_twoweeks": 0,
                    "playtime_total": 100
                },
                {
                    "steamid": "76561198014470876",
                    "playtime_twoweeks": 0,
                    "playtime_total": 11067
                },
                {
                    "steamid": "76561198018006511",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1988
                },
                {
                    "steamid": "76561198021245859",
                    "playtime_twoweeks": 0,
                    "playtime_total": 8694
                },
                {
                    "steamid": "76561198023455525",
                    "playtime_twoweeks": 0,
                    "playtime_total": 21316
                },
                {
                    "steamid": "76561198024576537",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2119
                },
                {
                    "steamid": "76561197971026489",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1542
                },
                {
                    "steamid": "76561197971703525",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1218
                },
                {
                    "steamid": "76561197973009892",
                    "playtime_twoweeks": 0,
                    "playtime_total": 29587
                },
                {
                    "steamid": "76561197976597747",
                    "playtime_twoweeks": 0,
                    "playtime_total": 103
                },
                {
                    "steamid": "76561197978364983",
                    "playtime_twoweeks": 0,
                    "playtime_total": 36
                },
                {
                    "steamid": "76561197978799639",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1019
                },
                {
                    "steamid": "76561197979571632",
                    "playtime_twoweeks": 0,
                    "playtime_total": 130
                },
                {
                    "steamid": "76561197992105918",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6729
                },
                {
                    "steamid": "76561197992578567",
                    "playtime_twoweeks": 0,
                    "playtime_total": 53
                },
                {
                    "steamid": "76561198802744181",
                    "playtime_twoweeks": 0,
                    "playtime_total": 90
                },
                {
                    "steamid": "76561198831993242",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3704
                },
                {
                    "steamid": "76561199014028512",
                    "playtime_twoweeks": 0,
                    "playtime_total": 348
                },
                {
                    "steamid": "76561199086891359",
                    "playtime_twoweeks": 0,
                    "playtime_total": 6
                },
                {
                    "steamid": "76561197968410781",
                    "playtime_twoweeks": 0,
                    "playtime_total": 261
                },
                {
                    "steamid": "76561197970366868",
                    "playtime_twoweeks": 0,
                    "playtime_total": 315
                },
                {
                    "steamid": "76561197970560724",
                    "playtime_twoweeks": 0,
                    "playtime_total": 904
                },
                {
                    "steamid": "76561197970898415",
                    "playtime_twoweeks": 0,
                    "playtime_total": 109756
                },
                {
                    "steamid": "76561197963259080",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2615136
                },
                {
                    "steamid": "76561197967370369",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2246
                },
                {
                    "steamid": "76561199107657137",
                    "playtime_twoweeks": 0,
                    "playtime_total": 3
                },
                {
                    "steamid": "76561199243575962",
                    "playtime_twoweeks": 0,
                    "playtime_total": 244
                },
                {
                    "steamid": "76561199384441931",
                    "playtime_twoweeks": 0,
                    "playtime_total": 218
                },
                {
                    "steamid": "76561199411802606",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1837
                },
                {
                    "steamid": "76561197960371132",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1492
                },
                {
                    "steamid": "76561197961723476",
                    "playtime_twoweeks": 0,
                    "playtime_total": 744
                },
                {
                    "steamid": "76561197960366517",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7887
                },
                {
                    "steamid": "76561198035579015",
                    "playtime_twoweeks": 0,
                    "playtime_total": 5057
                },
                {
                    "steamid": "76561198037011996",
                    "playtime_twoweeks": 0,
                    "playtime_total": 49
                },
                {
                    "steamid": "76561198045540632",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1466
                },
                {
                    "steamid": "76561198050301839",
                    "playtime_twoweeks": 0,
                    "playtime_total": 7838
                },
                {
                    "steamid": "76561198054929360",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2762
                },
                {
                    "steamid": "76561198077667123",
                    "playtime_twoweeks": 0,
                    "playtime_total": 12
                },
                {
                    "steamid": "76561198100071684",
                    "playtime_twoweeks": 0,
                    "playtime_total": 9
                },
                {
                    "steamid": "76561198104323854",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2832
                },
                {
                    "steamid": "76561198167173433",
                    "playtime_twoweeks": 0,
                    "playtime_total": 68
                },
                {
                    "steamid": "76561197996865446",
                    "playtime_twoweeks": 0,
                    "playtime_total": 58
                },
                {
                    "steamid": "76561198017975643",
                    "playtime_twoweeks": 0,
                    "playtime_total": 935
                },
                {
                    "steamid": "76561198026489031",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1680
                },
                {
                    "steamid": "76561198032439242",
                    "playtime_twoweeks": 0,
                    "playtime_total": 634
                },
                {
                    "steamid": "76561197971098803",
                    "playtime_twoweeks": 0,
                    "playtime_total": 765
                },
                {
                    "steamid": "76561197989221414",
                    "playtime_twoweeks": 0,
                    "playtime_total": 1014
                },
                {
                    "steamid": "76561198256917957",
                    "playtime_twoweeks": 0,
                    "playtime_total": 382
                },
                {
                    "steamid": "76561198339545040",
                    "playtime_twoweeks": 0,
                    "playtime_total": 551
                },
                {
                    "steamid": "76561197995243992",
                    "playtime_twoweeks": 0,
                    "playtime_total": 13653
                },
                {
                    "steamid": "76561198027668357",
                    "playtime_twoweeks": 0,
                    "playtime_total": 35
                },
                {
                    "steamid": "76561198107654171",
                    "playtime_twoweeks": 0,
                    "playtime_total": 198451
                },
                {
                    "steamid": "76561198029532782",
                    "playtime_twoweeks": 0,
                    "playtime_total": 2260
                }
            ],
            "recommendations": {
                "totalfriends": 29,
                "friends": [
                    {
                        "steamid": "76561198300555293",
                        "timestamp": 1659864601,
                        "recommendation": "poggers",
                        "commentcount": 0
                    }
                ]
            },
            "added_to_wishlist": false
        }
    }
}
```