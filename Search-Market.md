# GET /market/search/render

This endpoint lets you search/query the steam market just like you would when opening the html page and entering a search term but returns a JSON response when you pass the option norender=1 (see description below)

## Rate limits
> 20 per minute

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/search/render`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `norender` | string | No (default `0`) | If 0, returns html content, otherwise returns json below |
> | `start` | number | No (default `0`) | First item displayed |
> | `count` | number | No (default `10`) | The number of items displayed. Always returns 10 items, regardless of the value provided. |
> | `query` | string | No | Search string |
> | `appid` | number | Yes | App ID of the game |
> | `sort_column` | enum (`name`/`price`/`quantity`/`popular`) | No | Column to sort the response by |
> | `sort_dir` | enum (`asc`/`desc`) | No | Direction of sorting if sort_column was provided |
> | `search_descriptions` | `number` | No | If 1, applies the query to the descriptions of listings instead of just querying their title |
> | `price_min` | `number` | No | `TODO` |
> | `price_max` | `number` | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `start` | number | The starting offset |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of items |
> | `searchdata` | object | `TODO` |
> | `searchdata.query` | string | The search query |
> | `searchdata.search_descriptions` | boolean | `TODO` |
> | `searchdata.total_count` | number | The total number of items |
> | `searchdata.pagesize` | number | The page size |
> | `searchdata.prefix` | string | `TODO` |
> | `searchdata.class_prefix` | string | `TODO` |
> | `results[]` | array | The results |
> | `results[].name` | string | The name |
> | `results[].hash_name` | string | `TODO` |
> | `results[].sell_listings` | number | `TODO` |
> | `results[].sell_price` | number | `TODO` |
> | `results[].sell_price_text` | string | `TODO` |
> | `results[].app_icon` | string | URL of the app icon |
> | `results[].app_name` | string | The app name |
> | `results[].asset_description` | object | `TODO` |
> | `results[].asset_description.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `results[].asset_description.classid` | string | The class ID of the item |
> | `results[].asset_description.instanceid` | string | The instance ID of the item |
> | `results[].asset_description.background_color` | string | The background color (hex) |
> | `results[].asset_description.icon_url` | string | URL of the icon |
> | `results[].asset_description.tradable` | number | Whether the item is tradable |
> | `results[].asset_description.name` | string | The name |
> | `results[].asset_description.name_color` | string | The name color |
> | `results[].asset_description.type` | string | The type |
> | `results[].asset_description.market_name` | string | The market name of the item |
> | `results[].asset_description.market_hash_name` | string | The market hash name of the item |
> | `results[].asset_description.commodity` | number | Whether the item is a commodity |
> | `results[].sale_price_text` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/market/search/render?norender=1&start=0&count=99&query=test
```

```json
{
    "success": true,
    "start": 0,
    "pagesize": 10,
    "total_count": 13831,
    "searchdata": {
        "query": "test",
        "total_count": 13831,
        "pagesize": 10,
        "prefix": "searchResults",
        "class_prefix": "market"
    },
    "results": [
        {
            "name": "M4A1-S | Black Lotus (Field-Tested)",
            "hash_name": "M4A1-S | Black Lotus (Field-Tested)",
            "sell_listings": 2454,
            "sell_price": 385,
            "sell_price_text": "3,85€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993036345",
                "background_color": "3d293f",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL8ypexwjFS4_ega6F_H_3HDzaD_ux6seJicCW8gQg0jDCAnobsLGWTbQQnDsN3QuYOtELqkIazZeLm7lPYj9gQzyj72y8du31i6ulQA6Rx5OSJ2CPXrFUp",
                "tradable": 1,
                "name": "M4A1-S | Black Lotus (Field-Tested)",
                "name_color": "d32ce6",
                "type": "Classified Rifle",
                "market_name": "M4A1-S | Black Lotus (Field-Tested)",
                "market_hash_name": "M4A1-S | Black Lotus (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "M4A1-S | Black Lotus",
                "market_bucket_group_id": "G183C208E093004"
            },
            "sale_price_text": "3,69€"
        },
        {
            "name": "AK-47 | Crane Flight (Field-Tested)",
            "hash_name": "AK-47 | Crane Flight (Field-Tested)",
            "sell_listings": 769,
            "sell_price": 1550,
            "sell_price_text": "15,50€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "8246907255",
                "background_color": "3d293f",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wiNQu6WRa7ZsLvWsCGuZxuZij-xsSyCmmFMk4GjVwouudX-VPQB2WZZ2E7EDt0a6kYfjNe2w41DXi9gQynioiH5J8G81tL5L-Rcg",
                "tradable": 1,
                "name": "AK-47 | Crane Flight (Field-Tested)",
                "name_color": "d32ce6",
                "type": "Classified Rifle",
                "market_name": "AK-47 | Crane Flight (Field-Tested)",
                "market_hash_name": "AK-47 | Crane Flight (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AK-47 | Crane Flight",
                "market_bucket_group_id": "G180720910B3004"
            },
            "sale_price_text": "14,83€"
        },
        {
            "name": "M4A4 | Magnesium (Field-Tested)",
            "hash_name": "M4A4 | Magnesium (Field-Tested)",
            "sell_listings": 1084,
            "sell_price": 54,
            "sell_price_text": "0,54€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993037255",
                "background_color": "2d3042",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyL8ypexwiVI0P_6afBSI_icHneV09FxuO56Wxa-kBkupjDLz9iociifaQRzDZJ1FO4P5xPpkoDmM-_qsQCP34hNzyX7jH5Buylv4vFCD_TKZqpzVQ",
                "tradable": 1,
                "name": "M4A4 | Magnesium (Field-Tested)",
                "name_color": "4b69ff",
                "type": "Mil-Spec Grade Rifle",
                "market_name": "M4A4 | Magnesium (Field-Tested)",
                "market_hash_name": "M4A4 | Magnesium (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "M4A4 | Magnesium",
                "market_bucket_group_id": "G181020AB063004"
            },
            "sale_price_text": "0,52€"
        },
        {
            "name": "AK-47 | Ice Coaled (Field-Tested)",
            "hash_name": "AK-47 | Ice Coaled (Field-Tested)",
            "sell_listings": 2302,
            "sell_price": 466,
            "sell_price_text": "4,66€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993035953",
                "background_color": "3d293f",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wiFO0POlPPNSI_-UGm-Zz-llj-xsSyCmmFMi5GrcwtivdnnCOgd2DsNxTeIJuxbqk9XuN-_i5gKI3d1BxH35iy1P8G81tKMOXOY4",
                "tradable": 1,
                "name": "AK-47 | Ice Coaled (Field-Tested)",
                "name_color": "d32ce6",
                "type": "Classified Rifle",
                "market_name": "AK-47 | Ice Coaled (Field-Tested)",
                "market_hash_name": "AK-47 | Ice Coaled (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AK-47 | Ice Coaled",
                "market_bucket_group_id": "G180720F7083004"
            },
            "sale_price_text": "4,46€"
        },
        {
            "name": "AK-47 | Inheritance (Field-Tested)",
            "hash_name": "AK-47 | Inheritance (Field-Tested)",
            "sell_listings": 883,
            "sell_price": 3492,
            "sell_price_text": "34,92€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993036319",
                "background_color": "402d2d",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wiNQ0OKheqdoLPGaAFidxOp_pewnSn6wl0p-4D7Ryo34cSqeOwMlWZt5QbJfuhW9koKyMO3ksgWMiY8TzDK-0H009BnnIw",
                "tradable": 1,
                "name": "AK-47 | Inheritance (Field-Tested)",
                "name_color": "eb4b4b",
                "type": "Covert Rifle",
                "market_name": "AK-47 | Inheritance (Field-Tested)",
                "market_hash_name": "AK-47 | Inheritance (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AK-47 | Inheritance",
                "market_bucket_group_id": "G18072093093004"
            },
            "sale_price_text": "33,41€"
        },
        {
            "name": "AK-47 | Midnight Laminate (Field-Tested)",
            "hash_name": "AK-47 | Midnight Laminate (Field-Tested)",
            "sell_listings": 1510,
            "sell_price": 293,
            "sell_price_text": "2,93€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993036654",
                "background_color": "342c42",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wjFU6s2neq1pJeOQC2mE_v5jovFlSha-kBkupjDLntqod3OSbAMjWJByELIOthe7moDgPuKw5QKL34tGzi-o3Xwbvy1v6_FCD_QOiqc-9g",
                "tradable": 1,
                "name": "AK-47 | Midnight Laminate (Field-Tested)",
                "name_color": "8847ff",
                "type": "Restricted Rifle",
                "market_name": "AK-47 | Midnight Laminate (Field-Tested)",
                "market_hash_name": "AK-47 | Midnight Laminate (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AK-47 | Midnight Laminate",
                "market_bucket_group_id": "G180720C2093004"
            },
            "sale_price_text": "2,81€"
        },
        {
            "name": "AK-47 | Slate (Field-Tested)",
            "hash_name": "AK-47 | Slate (Field-Tested)",
            "sell_listings": 3740,
            "sell_price": 448,
            "sell_price_text": "4,48€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993035629",
                "background_color": "342c42",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwlcK3wiVI0POlPPNSMOKcCGKD0ud5vuBlcCS2kRQyvnOGw4r_d3OWZ1MnCpBwR-Rc5hbumtCzP-Kw7wSIiYsRnHr2i35MvS1s_a9cBkIkkRA2",
                "tradable": 1,
                "name": "AK-47 | Slate (Field-Tested)",
                "name_color": "8847ff",
                "type": "Restricted Rifle",
                "market_name": "AK-47 | Slate (Field-Tested)",
                "market_hash_name": "AK-47 | Slate (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AK-47 | Slate",
                "market_bucket_group_id": "G1807208B083004"
            },
            "sale_price_text": "4,29€"
        },
        {
            "name": "AWP | Chrome Cannon (Field-Tested)",
            "hash_name": "AWP | Chrome Cannon (Field-Tested)",
            "sell_listings": 387,
            "sell_price": 2722,
            "sell_price_text": "27,22€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993039054",
                "background_color": "402d2d",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwiYbf_DVL0OarZbRoMvWXMWqVxedjva9vHS2wlBkhtjmGm9eucXiebVApApZ0FuYNuxi_x4XnMei24lCNjo0W02yg2bSTWg9P",
                "tradable": 1,
                "name": "AWP | Chrome Cannon (Field-Tested)",
                "name_color": "eb4b4b",
                "type": "Covert Sniper Rifle",
                "market_name": "AWP | Chrome Cannon (Field-Tested)",
                "market_hash_name": "AWP | Chrome Cannon (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AWP | Chrome Cannon",
                "market_bucket_group_id": "G18092092093004"
            },
            "sale_price_text": "26,04€"
        },
        {
            "name": "AWP | Printstream (Field-Tested)",
            "hash_name": "AWP | Printstream (Field-Tested)",
            "sell_listings": 353,
            "sell_price": 4854,
            "sell_price_text": "48,54€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993035515",
                "background_color": "402d2d",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLwiYbf_DVL0OK8Yap5M-SBC2ad_uNztOh8QmexzUt1tj7UnN-vc3KWbw8nCpJzRrJY5xa8xNHuZOLr51bYjtkXyyj5kGoXuQMtNgKM",
                "tradable": 1,
                "name": "AWP | Printstream (Field-Tested)",
                "name_color": "eb4b4b",
                "type": "Covert Sniper Rifle",
                "market_name": "AWP | Printstream (Field-Tested)",
                "market_hash_name": "AWP | Printstream (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "AWP | Printstream",
                "market_bucket_group_id": "G180920B6093004"
            },
            "sale_price_text": "46,43€"
        },
        {
            "name": "USP-S | Cortex (Field-Tested)",
            "hash_name": "USP-S | Cortex (Field-Tested)",
            "sell_listings": 706,
            "sell_price": 383,
            "sell_price_text": "3,83€",
            "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "app_name": "Counter-Strike 2",
            "asset_description": {
                "appid": 730,
                "classid": "7993036891",
                "background_color": "3d293f",
                "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGIGz3UqlXOLrxM-vMGmW8VNxu5Dx60noTyLkjYbf7itX6vytbbZSI-WsG3SA_u1jpN5kSi26gBBp4D7TwoqsJC6faQUiWcchQrECu0Kwk4K2P-zltVHbj44RnyT2jH8b5zErvbgF1pSM3w",
                "tradable": 1,
                "name": "USP-S | Cortex (Field-Tested)",
                "name_color": "d32ce6",
                "type": "Classified Pistol",
                "market_name": "USP-S | Cortex (Field-Tested)",
                "market_hash_name": "USP-S | Cortex (Field-Tested)",
                "commodity": 0,
                "market_bucket_group_name": "USP-S | Cortex",
                "market_bucket_group_id": "G183D20C1053004"
            },
            "sale_price_text": "3,67€"
        }
    ]
}
```