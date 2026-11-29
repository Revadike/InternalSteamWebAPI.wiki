# GET /market/actions (QueryRecentSales)

Returns the 50 most recent market sales.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | Always `QueryRecentSales` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.rgSales[]` | array | The recent sales |
> | `data.rgSales[].strKey` | string | The unique sale key |
> | `data.rgSales[].listingid` | string | The listing ID |
> | `data.rgSales[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.rgSales[].description` | object | The item description |
> | `data.rgSales[].description.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.rgSales[].description.classid` | string | The class ID of the item |
> | `data.rgSales[].description.icon_url` | string | URL of the icon |
> | `data.rgSales[].description.icon_url_large` | string | URL of the large icon |
> | `data.rgSales[].description.name_color` | string | The name color (hex) |
> | `data.rgSales[].description.background_color` | string | The background color (hex) |
> | `data.rgSales[].description.type` | string | The type |
> | `data.rgSales[].description.market_name` | string | The market name of the item |
> | `data.rgSales[].description.market_hash_name` | string | The market hash name of the item |
> | `data.rgSales[].rtSold` | number | Unix timestamp when the item was sold |
> | `data.rgSales[].strSoldPrice` | string | The formatted sold price |
> | `data.rgSales[].app` | object | The app |
> | `data.rgSales[].app.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.rgSales[].app.strName` | string | The app name |
> | `data.rgSales[].app.strIcon` | string | URL of the app icon |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryRecentSales&qp=%5B%5D
```
```json
{
    "data": {
        "eResult": 1,
        "rgSales": [
            {
                "strKey": "454519257314515059_529897517164988170",
                "listingid": "454519257314515059",
                "appid": 3678970,
                "description": {
                    "appid": 3678970,
                    "classid": "9124763953",
                    "icon_url": "eBLtYAl6ntbtQ8HLU9Nwq_spna9pYjVMElAg-FGKLvMFaUQ2uz-HsIN5YP1KTEs9yUehzqKcH6DnYPOe",
                    "icon_url_large": "eBLtYAl6ntbtQ8HLU9Nwq_spna9pYjVMElAg-FGKLvMFa0o2sTvE1r5oaM8kS0w8yUa-kLyVKwUQF38",
                    "name_color": "FB86FF",
                    "background_color": "",
                    "type": "Offering Material",
                    "market_name": "Contaminated Reliquary (Arcana)",
                    "market_hash_name": "Contaminated Reliquary (Arcana)"
                },
                "rtSold": 1795985656,
                "strSoldPrice": "$0.13",
                "app": {
                    "appid": 3678970,
                    "strName": "TBH: Task Bar Hero",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/3678970/293a05477b85149969a15de321eb0ed066187f51.jpg"
                }
            },
            {
                "strKey": "8941657726105745661_553541415209769074",
                "listingid": "8941657726105745661",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "8800457721",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsPw3YEmD4QPivs0XEwUfdlO8CAyQj6pufQGCSjPGHALSXcSlhqH7VdPTqN-mX0s7zGFj_OE-h_FQhQLPcFp2VBNNfJYUUrhthJr2CqqE1wHxEtL5AfcVy6zCJDNOR3ynJKdZtUmiKhc5Tf01ZnOkA4Wr3mUe_FaIfzky46HUQwCeYXZjJfNb7o",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsPw3YEmD4QPivs0XEwUfdlO8CAyQj6pufQGCSjPGHALSXcSlhqH7VdPTqN-mX0s7zGFj_OE-h_FQhQLPcFp2VBNNfJYUUrhthJr2CqqE1wHxEtL5AfcVy6zCJDNOR3ynJKdZtUmiKhc5Tf01ZnOkA4Wr3mUe_FaIfzky46HUQwCeYXZjJfNb7o",
                    "background_color": "",
                    "type": "STAR WARS Zero Company™ Trading Card",
                    "market_name": "Trick",
                    "market_hash_name": "2075800-Trick",
                    "market_bucket_id": "B2075800-3"
                },
                "rtSold": 1795985656,
                "strSoldPrice": "$0.11",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "651784151146051234_549035912607074498",
                "listingid": "651784151146051234",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "157507689",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NwKxGVIwXpaL3_b1XV_YuB-fsLLwQL-_LPVTyD0P2WVeXiOTl08SuELPTvc-mai57jFQGycFeB6EVpWL6QA-mJXfZfeKUBiltNeuVqxmkV6G0t9K5ZCJQnqziRKYuh9nCJEI80DnHDzcMaLhV9nPRc_DrruUr3EPYWljm96CgwhEqKZP5huAQ",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NwKxGVIwXpaL3_b1XV_YuB-fsLLwQL-_LPVTyD0P2WVeXiOTl08SuELPTvc-mai57jFQGycFeB6EVpWL6QA-mJXfZfeKUBiltNeuVqxmkV6G0t9K5ZCJQnqziRKYuh9nCJEI80DnHDzcMaLhV9nPRc_DrruUr3EPYWljm96CgwhEqKZP5huAQ",
                    "background_color": "",
                    "type": "Left 4 Dead 2 Trading Card",
                    "market_name": "Charger",
                    "market_hash_name": "550-Charger",
                    "market_bucket_id": "B550-3"
                },
                "rtSold": 1795985656,
                "strSoldPrice": "$0.06",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "7738126197451997526_547911915675494914",
                "listingid": "7738126197451997526",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7993060307",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL3n5vh7h1T9veRbq1_JeecHGyv0e9is-lsXBa1lBAmoAKJk4jxNWWUaVN2DsB5Re4D4BLuxoDvP-PmsQffioJFnnqv3y1A7C9r5-tUUPd35OSJ2E5Oe0pX",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Consumer Grade Rifle",
                    "market_name": "FAMAS | Byproduct (Factory New)",
                    "market_hash_name": "FAMAS | Byproduct (Factory New)",
                    "market_bucket_group_name": "FAMAS | Byproduct",
                    "market_bucket_group_id": "G180A20F10A3004",
                    "market_bucket_id": "180A20F10A300438CD99B3EA03"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.04",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "6959876517703138802_545660115860817313",
                "listingid": "6959876517703138802",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7488632023",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnRk7P6he6FpbqWXCzSVkL4h6bExTHuwx0wk6mjUmdn_Iy2TbAUkCZslQu8CtBTrkNz5d7S1oNprwEg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Sealed Genesis Terminal",
                    "market_hash_name": "Sealed Genesis Terminal",
                    "market_bucket_group_name": "Sealed Genesis Terminal",
                    "market_bucket_group_id": "G18B8283004",
                    "market_bucket_id": "18B8283004"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.05",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "2299915941426340523_556919114929246423",
                "listingid": "2299915941426340523",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "3946324730",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_fr3QV7aD7OP01IfbGDzPCmbsm4LU5GnvkzUsi4WvUmIqtci_CPQNyApsjE_lK7EfrhW545A",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Fracture Case",
                    "market_hash_name": "Fracture Case",
                    "market_bucket_group_name": "Fracture Case",
                    "market_bucket_group_id": "G18DA243004",
                    "market_bucket_id": "18DA243004"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.29",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "3657644223722935970_522014949107104173",
                "listingid": "3657644223722935970",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "8800457720",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsPw3YEmD4QPivs0XEwTeR7M9iAyQj6pufQGXbzbmLGKiWPGAduTOALYW_Zqzrxt-2cSzzJROopS1xVePYG-m0YNNfJYUUrhthJr2CqqE1wHxEtL5AfcVy6zCJDNOR3ynJKdZtUmiKhc5Tf01ZnOkA4Wr3mUe_FaIfzky46HUQwCeYXZiK_85HN",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsPw3YEmD4QPivs0XEwTeR7M9iAyQj6pufQGXbzbmLGKiWPGAduTOALYW_Zqzrxt-2cSzzJROopS1xVePYG-m0YNNfJYUUrhthJr2CqqE1wHxEtL5AfcVy6zCJDNOR3ynJKdZtUmiKhc5Tf01ZnOkA4Wr3mUe_FaIfzky46HUQwCeYXZiK_85HN",
                    "background_color": "",
                    "type": "STAR WARS Zero Company™ Trading Card",
                    "market_name": "Hawks",
                    "market_hash_name": "2075800-Hawks",
                    "market_bucket_id": "B2075800-2"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.08",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "4932104218082370074_528771617260015933",
                "listingid": "4932104218082370074",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "3186760507",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_LGzN3uNGmB5Fp89ZTL5lzgQB7ooYHl_DJU4b2verJsLPmSHVicxOl3s_hWWCyyhRIp_TjVz4qgcy-VbQUlCscjTeIKuhO_w9a2Zr-ztQDej98WxCn8jSlL6ih1o7FVISnKptY",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_LGzN3uNGmB5Fp89ZTL5lzgQB7ooYHl_DJU4b2verJsLPmSHVicxOl3s_hWWCyyhRIpjDGEiIj8b3nEO1QhCZtyQbUJ5hi7loDiYry0tFfXjYpBmCz4jXxI7Co_5rpWVqA7uvqAOkOsHXI",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Bow",
                    "market_name": "Complete Algid Legacy",
                    "market_hash_name": "Complete Algid Legacy"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$2.70",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "1377062095552445702_528771617260287722",
                "listingid": "1377062095552445702",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "5283148227",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsOzHQOkT4QPivs0XEwQ-R4MczTxUPyrOOKGSn1OjLFLnWISg1sTeBYN2_f-Wbz4OXBQDjJSOovRlsNeqIHp2FIOcDbIVJjg5FZpHe8klZCFxspdcAbKFq5zCAWZOohynZKd5wDmCyhIsLYgQlibUU4W-rkXrzBb4fzkH51VAQnQfcMIoaXw14JSy0",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsOzHQOkT4QPivs0XEwQ-R4MczTxUPyrOOKGSn1OjLFLnWISg1sTeBYN2_f-Wbz4OXBQDjJSOovRlsNeqIHp2FIOcDbIVJjg5FZpHe8klZCFxspdcAbKFq5zCAWZOohynZKd5wDmCyhIsLYgQlibUU4W-rkXrzBb4fzkH51VAQnQfcMIoaXw14JSy0",
                    "background_color": "",
                    "type": "Wall World Trading Card",
                    "market_name": "Fatigue",
                    "market_hash_name": "2187290-Fatigue",
                    "market_bucket_id": "B2187290-5"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.04",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "2019417311492453654_560296814650626073",
                "listingid": "2019417311492453654",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1723116925",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGJG3zkWkQ7nAwt-vIUSe5ll7y4n1_kz1RA7OjoTv7Spe-82jaa9oH_mHMXWRyOA44rY8GCrrw0kltWuGzI2uIi3BOFcjApZ2TLMPtRK4x9azMOO25ATe3pUFk3sKSoIvXQ",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGJG3zkWkQ7nAwt-vIUSe5ll7y4n1_kz1RA7OjoTv7Spe-82jaa9oH_mHMXWRyOBJvOB7SCz9wk93sjvdmN6tJynCZwAjD5BxTbUCs0K9kdyxZrix5Qff3o1Mnn74hzQJsHjsKm6bXQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Immortal Taunt",
                    "market_name": "Taunt: Make It Rain",
                    "market_hash_name": "Taunt: Make It Rain"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$1.00",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "6016563162025130068_544533582211365879",
                "listingid": "6016563162025130068",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "2814108306",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGJG3zkWkQ7nQzN6gCnKU6lhK4Ibh5E3YUxT6l6n09HoVuqSobaY7dKnADT-Tk7d1tLUwTn21xRhztTvQn9igJHyXawcoA5N0F_lK7EcLawMppg",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGJG3zkWkQ7nQzN6gCnKU6lhK4Ibh5E3YUxT6l6n09Hpk4_O8b6EjcfbCWjOWxbYvsucwGnm1whxxsjzSyNf_dH6VZgQoWZIkRO8DsUS8k8qnab2D6MvoaA",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Rare Taunt",
                    "market_name": "Taunt: See Me Now",
                    "market_hash_name": "Taunt: See Me Now"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.69",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "7150816009059384761_546786015768685074",
                "listingid": "7150816009059384761",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7993036274",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwiYbf9Ttk-fO8YadsLf-sHW6d0eJzj_hsQyW8giIrujqNjsH8eS2ePANxXJN3Q-NbtxDtkNexMeri5lfd3doTnij7hiJMuy5jtutQT-N7rTqLZycV",
                    "icon_url_large": "",
                    "name_color": "4b69ff",
                    "background_color": "2d3042",
                    "type": "Mil-Spec Grade Sniper Rifle",
                    "market_name": "AWP | Arsenic Spill (Minimal Wear)",
                    "market_hash_name": "AWP | Arsenic Spill (Minimal Wear)",
                    "market_bucket_group_name": "AWP | Arsenic Spill",
                    "market_bucket_group_id": "G180920AC0A3004",
                    "market_bucket_id": "180920AC0A300438A9B8BDF003"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.36",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "3407532300905967887_522016217817109919",
                "listingid": "3407532300905967887",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7993037731",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLkjYbf7itX6vytbbZSNeODHViS0_titedmXSq2qho1tjiLpYPwJiPTcFcoCpV2F-Nc4xXpwNPhZeLg5AffiIxNynj2jylP53xp6ugHU6Ig__XJz1aWMWkGKhU",
                    "icon_url_large": "",
                    "name_color": "4b69ff",
                    "background_color": "2d3042",
                    "type": "Mil-Spec Grade Pistol",
                    "market_name": "USP-S | PC-GRN (Minimal Wear)",
                    "market_hash_name": "USP-S | PC-GRN (Minimal Wear)",
                    "market_bucket_group_name": "USP-S | PC-GRN",
                    "market_bucket_group_id": "G183D20A2093004",
                    "market_bucket_id": "183D20A209300438A9B8BDF003"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.23",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "7760826033304898082_559170914742918988",
                "listingid": "7760826033304898082",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1522173120",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiFJZ0QOIO4EXuw4DkNLzm4ASIjItAmCuv3SlA5ypr5-kAB6EnrvDT3FvfcepqhKFAix0",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiZc4hB7BfrES8lNDkM7jn5AGKi91Ny3j6jSofunw_t-cBU_IgqKXX2guVZeJv45EdZKHwQq3TZGQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Shoulders",
                    "market_name": "Shoulders of the Rekindled Ashes",
                    "market_hash_name": "Shoulders of the Rekindled Ashes"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "3882378537965103991_537778816511672489",
                "listingid": "3882378537965103991",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1522173120",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiFJZ0QOIO4EXuw4DkNLzm4ASIjItAmCuv3SlA5ypr5-kAB6EnrvDT3FvfcepqhKFAix0",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiZc4hB7BfrES8lNDkM7jn5AGKi91Ny3j6jSofunw_t-cBU_IgqKXX2guVZeJv45EdZKHwQq3TZGQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Shoulders",
                    "market_name": "Shoulders of the Rekindled Ashes",
                    "market_hash_name": "Shoulders of the Rekindled Ashes"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "8257508138668694443_537778816511672448",
                "listingid": "8257508138668694443",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1522173120",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiFJZ0QOIO4EXuw4DkNLzm4ASIjItAmCuv3SlA5ypr5-kAB6EnrvDT3FvfcepqhKFAix0",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiZc4hB7BfrES8lNDkM7jn5AGKi91Ny3j6jSofunw_t-cBU_IgqKXX2guVZeJv45EdZKHwQq3TZGQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Shoulders",
                    "market_name": "Shoulders of the Rekindled Ashes",
                    "market_hash_name": "Shoulders of the Rekindled Ashes"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "405426916950366172_538904716420870559",
                "listingid": "405426916950366172",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4717330486",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnIV7Kb5OaU-JqfHDzXFle0u4LY8Gy_kkRgisGzcm4v4J3vDOAQmDMdyRvlK7EcmeCU3yw",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Dreams & Nightmares Case",
                    "market_hash_name": "Dreams & Nightmares Case",
                    "market_bucket_group_name": "Dreams & Nightmares Case",
                    "market_bucket_group_id": "G18D2253004",
                    "market_bucket_id": "18D2253004"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.83",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "7482047878272925788_534401116792416283",
                "listingid": "7482047878272925788",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1522173120",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiFJZ0QOIO4EXuw4DkNLzm4ASIjItAmCuv3SlA5ypr5-kAB6EnrvDT3FvfcepqhKFAix0",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiZc4hB7BfrES8lNDkM7jn5AGKi91Ny3j6jSofunw_t-cBU_IgqKXX2guVZeJv45EdZKHwQq3TZGQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Shoulders",
                    "market_name": "Shoulders of the Rekindled Ashes",
                    "market_hash_name": "Shoulders of the Rekindled Ashes"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "4041571276988128663_537778816511672523",
                "listingid": "4041571276988128663",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "1522173120",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiFJZ0QOIO4EXuw4DkNLzm4ASIjItAmCuv3SlA5ypr5-kAB6EnrvDT3FvfcepqhKFAix0",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_PZwc-zCmiH7ER84Mjm71LuTxn9m5Lf_DFT6uGRe6xiNfyXC3Xf0-t9ue9tQyy3qhw0uziWpZzxLj7LOlNiZc4hB7BfrES8lNDkM7jn5AGKi91Ny3j6jSofunw_t-cBU_IgqKXX2guVZeJv45EdZKHwQq3TZGQ",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Shoulders",
                    "market_name": "Shoulders of the Rekindled Ashes",
                    "market_hash_name": "Shoulders of the Rekindled Ashes"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "4302400727609040179_536652916606878607",
                "listingid": "4302400727609040179",
                "appid": 252490,
                "description": {
                    "appid": 252490,
                    "classid": "5003633232",
                    "icon_url": "6TMcQ7eX6E0EZl2byXi7vaVKyDk_zQLX05x6eLCFM9neAckxGDf7qU2e2gu64OnAeQ7835dX7WLBfCk4nReh8DEiv5dYOa85qbwxQ_C2s76PlF8",
                    "icon_url_large": "6TMcQ7eX6E0EZl2byXi7vaVKyDk_zQLX05x6eLCFM9neAckxGDf7qU2e2gu64OnAeQ7835dX7WLBfDY0jhyo8DEiv5dYOa85qbwxQ_C2HZuL-1c",
                    "name_color": "f15840",
                    "background_color": "42413e",
                    "type": "Workshop Item",
                    "market_name": "Cold Hunter DBS",
                    "market_hash_name": "Cold Hunter DBS"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$3.01",
                "app": {
                    "appid": 252490,
                    "strName": "Rust",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/252490/820be4782639f9c4b64fa3ca7e6c26a95ae4fd1c.jpg"
                }
            },
            {
                "strKey": "6527085028029284529_535527016697767054",
                "listingid": "6527085028029284529",
                "appid": 440,
                "description": {
                    "appid": 440,
                    "classid": "1848854659",
                    "icon_url": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEAaR4dWAjxhztMm8XjGfuPN-MSms4w2pFZ1TVnkBJoC--0IjBiPF2QVflYCfZv8F7qXiVj68QxUoXlpu8Degm8tIaVO7Z5ZN9FScHXCPeYJleqOEO3leU",
                    "icon_url_large": "fWFc82js0fmoRAP-qOIPu5THSWqfSmTELLqcUywGkijVjZULUrsm1j-9xgEAaR4dWAjxhztMm8XjGfuPN-MSms4w2pFZ1TVnkBJoC--0IjBiPF2QVflYCfZv8F7qXiVj68QxUoXlpu8Degm8tIaVO7Z5ZN9FScHXCPeYJleqOEO3leU",
                    "name_color": "7D6D00",
                    "background_color": "3C352E",
                    "type": "",
                    "market_name": "Unlocked Cosmetic Crate Multi-Class",
                    "market_hash_name": "Unlocked Cosmetic Crate Multi-Class"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$2.71",
                "app": {
                    "appid": 440,
                    "strName": "Team Fortress 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg"
                }
            },
            {
                "strKey": "4108643796790710417_535527016698010105",
                "listingid": "4108643796790710417",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7993037025",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL3n5vh7h1I__2ReKVhLc-fB2CY1aB06LgwSX_qkx914G7UyI2hI3KfaQYhWMRzRbMMshS8wYLkZenk51bdlcsbmgtj5aMJ",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Consumer Grade Rifle",
                    "market_name": "FAMAS | Palm (Factory New)",
                    "market_hash_name": "FAMAS | Palm (Factory New)",
                    "market_bucket_group_name": "FAMAS | Palm",
                    "market_bucket_group_id": "G180A20960A3004",
                    "market_bucket_id": "180A20960A300438CD99B3EA03"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.05",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "4164680666290040517_535527016698165903",
                "listingid": "4164680666290040517",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4630203229",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bjn_lDkShjjoYbh_ilk_Oaha69lcqDBX1iX0-FjoN5vRieymRQ0py7Ln9f4IymUbw4gWJIhReYNthjrkdbmNuvmsQOKjYJDyn75jSJPuy9p6vFCD_TstBROEw",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Stockholm 2021 Finalists Autograph Capsule",
                    "market_hash_name": "Stockholm 2021 Finalists Autograph Capsule",
                    "market_bucket_group_name": "Stockholm 2021 Finalists Autograph Capsule",
                    "market_bucket_group_id": "G18D1253004",
                    "market_bucket_id": "18D1253004"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.55",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "6836434982741345643_525393917538719477",
                "listingid": "6836434982741345643",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "8587996971",
                    "icon_url": "a0b44yVZG6xneuQqGEgxNyzAxlmouy8Ipo0bUlJjRDfF9dQS1eD3AHU-t8xnioHyGdqSZpgsmMIM6FMEdQaUW68-oVM0iR4Ez3mObp7qT_WQozmt_d8HHvXcteTzi8HlrSQA2MJ3ZooZdNXp4_SiYy3pHnM",
                    "icon_url_large": "a0b44yVZG6xneuQqGEgxNyzAxlmouy8Ipo0bUlJjRDfF9dQS1eD3AHU-t8xnioHyGdqSZpgsmMIM6FMEdQaUW68-oVM0iR4Ez3mObp7qT_WQozmt_d8HHvXcteTzi8HlrSQA2MJ3ZooZdNXp4_SiYy3pHnM",
                    "background_color": "",
                    "type": "Steam 3000 Emoticon",
                    "market_name": ":crtgoofy:",
                    "market_hash_name": "2021850-:crtgoofy:",
                    "market_bucket_id": "B2021850-28"
                },
                "rtSold": 1795985655,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "5043133966469148225_553541415209805378",
                "listingid": "5043133966469148225",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "6216375799",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJai0ki7VeTHjMmuOHaC619h7cjn_lDkShjjoZXy_CRPoOKveKF_H_OfAXCe_uB5o-QnG323kRx3sGrSzt2hJyqRbwYjDMNzFuRZt0awkNTvP7y07gXYi4JMxDK-0H01e3onUQ",
                    "icon_url_large": "",
                    "name_color": "4b69ff",
                    "background_color": "2d3042",
                    "type": "High Grade Sticker",
                    "market_name": "Sticker | Clown Nose",
                    "market_hash_name": "Sticker | Clown Nose",
                    "market_bucket_group_name": "Sticker | Clown Nose",
                    "market_bucket_group_id": "G18B90930046205080010E23D",
                    "market_bucket_id": "18B90930046205080010E23D"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.20",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "597890980912394515_531023417072935293",
                "listingid": "597890980912394515",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4901046679",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnMVu6b-avA-JqSSCjSWwuhz47U9TCzlxh9yt2WGnNqgIi-fbgUkWMNxFPlK7EdIJF6a2Q",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Recoil Case",
                    "market_hash_name": "Recoil Case",
                    "market_bucket_group_name": "Recoil Case",
                    "market_bucket_group_id": "G18EE253004",
                    "market_bucket_id": "18EE253004"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.21",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "8301872404872161190_547911915675552852",
                "listingid": "8301872404872161190",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4901046679",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnMVu6b-avA-JqSSCjSWwuhz47U9TCzlxh9yt2WGnNqgIi-fbgUkWMNxFPlK7EdIJF6a2Q",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Recoil Case",
                    "market_hash_name": "Recoil Case",
                    "market_bucket_group_name": "Recoil Case",
                    "market_bucket_group_id": "G18EE253004",
                    "market_bucket_id": "18EE253004"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.21",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "5356685647793855083_531023417072935430",
                "listingid": "5356685647793855083",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4901046679",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnMVu6b-avA-JqSSCjSWwuhz47U9TCzlxh9yt2WGnNqgIi-fbgUkWMNxFPlK7EdIJF6a2Q",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Recoil Case",
                    "market_hash_name": "Recoil Case",
                    "market_bucket_group_name": "Recoil Case",
                    "market_bucket_group_id": "G18EE253004",
                    "market_bucket_id": "18EE253004"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.21",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "538900278019146652_538900278019146653",
                "listingid": "538900278019146652",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "3631768113",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_fawMOkO2-o5EZl9ZX9_lDoT1LwkJXp-CxP0OK8Z7RlJeSsAWGvyO1zj-lsTi38lBMkujiLjrDpMyTXNlNkZc0mKr5Z53_gx4WzKbjhsgfc3olHmy32h3hJ5idu4-pXUaQk-aPQ2QnDMOZv48MAd6vxGEyQGEJY5bVF5uU",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIyi3kajH_fawMOkO2-o5EZl9ZX9_lDoT1LwkJXp-CxP0OK8Z7RlJeSsAWGvyO1zj-lsTi38lBMkujiLjrDpMyTXNlNkZc0mKr5Z53_gx4WzWLazpVKLlYpFyHj2hylLunk94u1WB6R2-KOG3VzHNuE_4MEFLa7xRRuMDR8G7vh8BNe0roxOnCg",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Rare head",
                    "market_name": "Hood of the Prophet Foretold",
                    "market_hash_name": "Hood of the Prophet Foretold"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.19",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "4507582096852070111_556919114929230074",
                "listingid": "4507582096852070111",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "3845877387",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNwnEKmD4QPivs0XEwVep-K8jOxU7clbGvWn36aTDBcifaHgxqReALYWvQ-DT2t7uTFmuYE-F-RAEGf6oHoTZLb52PPBQ4gIAVu2u_0UZyDBItYPpPfQ68zykSMOx8yicTfJJbmSz1JpSIgw40Ok5sWuzhBOnDbofzmXomCRtmSfJLesvL7zOq9ZXZLtleKg",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNwnEKmD4QPivs0XEwVep-K8jOxU7clbGvWn36aTDBcifaHgxqReALYWvQ-DT2t7uTFmuYE-F-RAEGf6oHoTZLb52PPBQ4gIAVu2u_0UZyDBItYPpPfQ68zykSMOx8yicTfJJbmSz1JpSIgw40Ok5sWuzhBOnDbofzmXomCRtmSfJLesvL7zOq9ZXZLtleKg",
                    "background_color": "",
                    "type": "Need for Speed™ Rivals Trading Card",
                    "market_name": "Porsche GT3B",
                    "market_hash_name": "1262600-Porsche GT3B",
                    "market_bucket_id": "B1262600-3"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "2265068299293497676_552415515301310928",
                "listingid": "2265068299293497676",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "407151363",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsKxncFmChCIzb02ClGbOlgPdmN1wr0pamdFXjyLj7JLibcQVo9T7BbMWrfrzCj7OmUQm2bELl6El8FKfcBoGJJa5iIP0Bvh4EKqDf2h0p6WBQnYMFDYjCyx3UUNOAgy3gRIcpVynX0I52N0FkxOUFuWLvuXr-RaoWgkil1XRhvG6kcZo-UpmWyr4G3Z_VPQdy3Ew",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NsKxncFmChCIzb02ClGbOlgPdmN1wr0pamdFXjyLj7JLibcQVo9T7BbMWrfrzCj7OmUQm2bELl6El8FKfcBoGJJa5iIP0Bvh4EKqDf2h0p6WBQnYMFDYjCyx3UUNOAgy3gRIcpVynX0I52N0FkxOUFuWLvuXr-RaoWgkil1XRhvG6kcZo-UpmWyr4G3Z_VPQdy3Ew",
                    "background_color": "",
                    "type": "Rust Trading Card",
                    "market_name": "Killer wood pile",
                    "market_hash_name": "252490-Killer wood pile",
                    "market_bucket_id": "B252490-24"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.15",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "3268085359685130310_523142117723685554",
                "listingid": "3268085359685130310",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "3855510712",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "background_color": "",
                    "type": "Battlefield™ 1 Trading Card",
                    "market_name": "Scout",
                    "market_hash_name": "1238840-Scout",
                    "market_bucket_id": "B1238840-3"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "310571583445588994_560296814650503458",
                "listingid": "310571583445588994",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "3855510712",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "background_color": "",
                    "type": "Battlefield™ 1 Trading Card",
                    "market_name": "Scout",
                    "market_hash_name": "1238840-Scout",
                    "market_bucket_id": "B1238840-3"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "2529083216566578081_535527016697873755",
                "listingid": "2529083216566578081",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "3855510712",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgNx3sEnD4QPivs0XEwVuZjLd-AyQj6pufQGSKkamOcKnjfSVtqHOIIPD3QqjGt4eiSSm7OFLwkEQAFdPYNpGBJO9fJYUUrhthJr2CqqE1wHxEtL8QeIQ2_myMSZux1niUUIZ8BnySmdMeMgF1ibUc-Cbm2VrmWPNXzwSc6HUQwCeYXZjDQaNde",
                    "background_color": "",
                    "type": "Battlefield™ 1 Trading Card",
                    "market_name": "Scout",
                    "market_hash_name": "1238840-Scout",
                    "market_bucket_id": "B1238840-3"
                },
                "rtSold": 1795985654,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "3890416630711371170_545660115860817317",
                "listingid": "3890416630711371170",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7488632023",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnRk7P6he6FpbqWXCzSVkL4h6bExTHuwx0wk6mjUmdn_Iy2TbAUkCZslQu8CtBTrkNz5d7S1oNprwEg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Sealed Genesis Terminal",
                    "market_hash_name": "Sealed Genesis Terminal",
                    "market_bucket_group_name": "Sealed Genesis Terminal",
                    "market_bucket_group_id": "G18B8283004",
                    "market_bucket_id": "18B8283004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.05",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "5412502373203069627_531023417072614428",
                "listingid": "5412502373203069627",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "2258714215",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0OwHQMmChCIzb02ClHcOFrNc7I1E7foPvLFXn2bzKZeHXYGAo5H7sIZmqMqGLwt7-SRm6fR-4rEQkMffMH92ZMP86Jaxs00ZlLpWL-lUtvGhM6TcxLcQi-l3VKYupzzXNBds5QmSP2J5bZhQtiakJpC7-0Be_CPdCkwnskXhsxTagEJNXCrmPh-sBDcnho",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0OwHQMmChCIzb02ClHcOFrNc7I1E7foPvLFXn2bzKZeHXYGAo5H7sIZmqMqGLwt7-SRm6fR-4rEQkMffMH92ZMP86Jaxs00ZlLpWL-lUtvGhM6TcxLcQi-l3VKYupzzXNBds5QmSP2J5bZhQtiakJpC7-0Be_CPdCkwnskXhsxTagEJNXCrmPh-sBDcnho",
                    "background_color": "",
                    "type": "Outlast 2 Trading Card",
                    "market_name": "Judgment Day",
                    "market_hash_name": "414700-Judgment Day",
                    "market_bucket_id": "B414700-16"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.10",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "3414698661554272826_560296814650736704",
                "listingid": "3414698661554272826",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "7993037064",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLhzMOwwjIJuqKRarFhLPaBAWCvyet3pvgnGHjmlk8jtT_Sytqgd36QawZ0A5QlEe4JukG8xN3mZevk4AeP2t5CnjK-0H22HNEFCA",
                    "icon_url_large": "",
                    "name_color": "4b69ff",
                    "background_color": "2d3042",
                    "type": "Mil-Spec Grade Pistol",
                    "market_name": "P250 | Bullfrog (Battle-Scarred)",
                    "market_hash_name": "P250 | Bullfrog (Battle-Scarred)",
                    "market_bucket_group_name": "P250 | Bullfrog",
                    "market_bucket_group_id": "G182420C10A3004",
                    "market_bucket_id": "182420C10A300438808080F803"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.10",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "4301826293260679587_537778816511283919",
                "listingid": "4301826293260679587",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "4641493590",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgKxXQOkT4QPivs0XEwS-R6McWN8gT05-uAHXPyNWGUeXOJGQ1sHrUNN2HY9zuks7_GF23JQLp-EA0DfKAHpDdMP8iAbEAjlNlc7We3hUB4DCkhf8RBdVLtk3UXNO1wnnZKdJxTzSymIcWLjFczbRU5Uu3iUrzHPNSlkSwiXkhhAeBEM53TtSc4-DCQ4w",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgKxXQOkT4QPivs0XEwS-R6McWN8gT05-uAHXPyNWGUeXOJGQ1sHrUNN2HY9zuks7_GF23JQLp-EA0DfKAHpDdMP8iAbEAjlNlc7We3hUB4DCkhf8RBdVLtk3UXNO1wnnZKdJxTzSymIcWLjFczbRU5Uu3iUrzHPNSlkSwiXkhhAeBEM53TtSc4-DCQ4w",
                    "background_color": "",
                    "type": "Battlefield™ 2042 Trading Card",
                    "market_name": "Navin Rao",
                    "market_hash_name": "1517290-Navin Rao",
                    "market_bucket_id": "B1517290-11"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.05",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "994362399855844901_546786015768685729",
                "listingid": "994362399855844901",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "5189384637",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnAVvfb6aqduc_TFVjTCxbx05OU4S3jilE9w4DzRnImtIy2Sa1JzDJEhRPlK7EcO4U8gfA",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Revolution Case",
                    "market_hash_name": "Revolution Case",
                    "market_bucket_group_name": "Revolution Case",
                    "market_bucket_group_id": "G1890263004",
                    "market_bucket_id": "1890263004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.12",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "222807864690167494_523142117723909854",
                "listingid": "222807864690167494",
                "appid": 753,
                "description": {
                    "appid": 753,
                    "classid": "2258723798",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0OwHQMmChCIzb02ClDbOYnfZmQiyn6qPCJWn36aTDBciCLH1psSeVcZ2Hdqzv2t7iUE2vBEul-QgsHKPYN8zIcPsiJbRU6hYQVu2u_0UZyDBItYPpPfQ68zykSaO5yniRAdpgHmyT3IJXbhV82aERuWengBe-Rb9P0kX1wXRlmSfISesvL7zOq9ZVurbx4tg",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0OwHQMmChCIzb02ClDbOYnfZmQiyn6qPCJWn36aTDBciCLH1psSeVcZ2Hdqzv2t7iUE2vBEul-QgsHKPYN8zIcPsiJbRU6hYQVu2u_0UZyDBItYPpPfQ68zykSaO5yniRAdpgHmyT3IJXbhV82aERuWengBe-Rb9P0kX1wXRlmSfISesvL7zOq9ZVurbx4tg",
                    "background_color": "",
                    "type": "Outlast 2 Trading Card",
                    "market_name": "Nic & Laird",
                    "market_hash_name": "414700-Nic & Laird",
                    "market_bucket_id": "B414700-15"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 753,
                    "strName": "Steam",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
                }
            },
            {
                "strKey": "2334017147351971058_560296814650813438",
                "listingid": "2334017147351971058",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "6210138906",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnYVuPD5baE6IfTFCmSRme0j5eU5SXrjkRwmt2rWnoqhdnjEPQQiDpRxTflK7EePRV2-Kg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Gallery Case",
                    "market_hash_name": "Gallery Case",
                    "market_bucket_group_name": "Gallery Case",
                    "market_bucket_group_id": "G18DB363004",
                    "market_bucket_id": "18DB363004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.59",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "3046308992344590917_551289615393968239",
                "listingid": "3046308992344590917",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "6210138906",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnYVuPD5baE6IfTFCmSRme0j5eU5SXrjkRwmt2rWnoqhdnjEPQQiDpRxTflK7EePRV2-Kg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Gallery Case",
                    "market_hash_name": "Gallery Case",
                    "market_bucket_group_name": "Gallery Case",
                    "market_bucket_group_id": "G18DB363004",
                    "market_bucket_id": "18DB363004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.59",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "2422770018206423858_560296814650813448",
                "listingid": "2422770018206423858",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "6210138906",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnYVuPD5baE6IfTFCmSRme0j5eU5SXrjkRwmt2rWnoqhdnjEPQQiDpRxTflK7EePRV2-Kg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Gallery Case",
                    "market_hash_name": "Gallery Case",
                    "market_bucket_group_name": "Gallery Case",
                    "market_bucket_group_id": "G18DB363004",
                    "market_bucket_id": "18DB363004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.59",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "5547251120351783892_534401116792416311",
                "listingid": "5547251120351783892",
                "appid": 570,
                "description": {
                    "appid": 570,
                    "classid": "644964387",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIajyVi_QsnEwsmqenmS90Vw5ozx-GbkRBPln4Pys3oPt_P9MPY_IqLGXTCVx7wnsrkxFn_nlktw5DncydmvcXiTbQMhCJBuBbldxEzQcYU",
                    "icon_url_large": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttydbPaERSR0Wqmu7LAocGIajyVi_QsnEwsmqenmS90Vw5ozx-GbkRBPln4Pywi5a_fWrJvBucvGRVjaRxLxw57A6TCzjxkgk5G3RyY2veS7EO1coCcEjEe9f5hem0oqwGnEdOBw",
                    "name_color": "D2D2D2",
                    "background_color": "",
                    "type": "Mythical Cursor Pack",
                    "market_name": "Unbroken Stallion Cursor Pack",
                    "market_hash_name": "Unbroken Stallion Cursor Pack"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.07",
                "app": {
                    "appid": 570,
                    "strName": "Dota 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
                }
            },
            {
                "strKey": "8851785203001049721_546786015768685581",
                "listingid": "8851785203001049721",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "4717330486",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnIV7Kb5OaU-JqfHDzXFle0u4LY8Gy_kkRgisGzcm4v4J3vDOAQmDMdyRvlK7EcmeCU3yw",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Dreams & Nightmares Case",
                    "market_hash_name": "Dreams & Nightmares Case",
                    "market_bucket_group_name": "Dreams & Nightmares Case",
                    "market_bucket_group_id": "G18D2253004",
                    "market_bucket_id": "18D2253004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.84",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "8503101713344251689_546786015768685612",
                "listingid": "8503101713344251689",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "5189384637",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnAVvfb6aqduc_TFVjTCxbx05OU4S3jilE9w4DzRnImtIy2Sa1JzDJEhRPlK7EcO4U8gfA",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Revolution Case",
                    "market_hash_name": "Revolution Case",
                    "market_bucket_group_name": "Revolution Case",
                    "market_bucket_group_id": "G1890263004",
                    "market_bucket_id": "1890263004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.12",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "9219205367616945581_546786015768685686",
                "listingid": "9219205367616945581",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "8246873714",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnVk7P6he6FpbqHGCmSTk-hz5rZsHS3mwxgjsGjRytb7dC2VPwYlAschRrFbsBC4xNH5d7S1gfLQnNE",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Sealed Dead Hand Terminal",
                    "market_hash_name": "Sealed Dead Hand Terminal",
                    "market_bucket_group_name": "Sealed Dead Hand Terminal",
                    "market_bucket_group_id": "G18BD283004",
                    "market_bucket_id": "18BD283004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.17",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "7750014348737830469_551289615393968231",
                "listingid": "7750014348737830469",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "6210138906",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnYVuPD5baE6IfTFCmSRme0j5eU5SXrjkRwmt2rWnoqhdnjEPQQiDpRxTflK7EePRV2-Kg",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Gallery Case",
                    "market_hash_name": "Gallery Case",
                    "market_bucket_group_name": "Gallery Case",
                    "market_bucket_group_id": "G18DB363004",
                    "market_bucket_id": "18DB363004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.59",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "252276025080010085_546786015768685644",
                "listingid": "252276025080010085",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "5189384637",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnAVvfb6aqduc_TFVjTCxbx05OU4S3jilE9w4DzRnImtIy2Sa1JzDJEhRPlK7EcO4U8gfA",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Revolution Case",
                    "market_hash_name": "Revolution Case",
                    "market_bucket_group_name": "Revolution Case",
                    "market_bucket_group_id": "G1890263004",
                    "market_bucket_id": "1890263004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.12",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            },
            {
                "strKey": "4277652779909075129_546786015768685661",
                "listingid": "4277652779909075129",
                "appid": 730,
                "description": {
                    "appid": 730,
                    "classid": "5710094579",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJKz2lu_XsnXwtmkJjSU91dh8bj35VTqVBP4io_frnEVvqf_a6VoIfGSXz7Hlbwg57QwSS_mxhl15jiGyN37c3_GZw91W8BwRflK7EfKsa2sfw",
                    "icon_url_large": "",
                    "name_color": "b0c3d9",
                    "background_color": "393b3e",
                    "type": "Base Grade Container",
                    "market_name": "Kilowatt Case",
                    "market_hash_name": "Kilowatt Case",
                    "market_bucket_group_name": "Kilowatt Case",
                    "market_bucket_group_id": "G18A8263004",
                    "market_bucket_id": "18A8263004"
                },
                "rtSold": 1795985653,
                "strSoldPrice": "$0.09",
                "app": {
                    "appid": 730,
                    "strName": "Counter-Strike 2",
                    "strIcon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
                }
            }
        ]
    }
}
```
