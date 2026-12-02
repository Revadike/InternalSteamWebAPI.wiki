# GET /um/StoreSales/GetVoteDefinitions/

Calls the `StoreSales.GetVoteDefinitions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreSales/GetVoteDefinitions/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetVoteDefinitions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storesales.proto) protobuf message |
>
> **Message**: `CStore_GetVoteDefinitions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `language` | string | 1 | The language (e.g. `english`) |
> | `sale_appid` | uint32 | 2 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CStore_GetVoteDefinitions_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `votes` | array (object (`CStore_VoteDefinition`)) | 1 | A list of `CStore_VoteDefinition` objects |
> | `labor_of_love_winners` | array (uint32) | 2 | `TODO` |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/StoreSales/GetVoteDefinitions/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "votes": [
        {
            "voteid": 1,
            "active": false,
            "start_time": 1482256800,
            "end_time": 1482516000,
            "app_discounts": [
                {
                    "appid": 620,
                    "discount": 0
                },
                {
                    "appid": 49520,
                    "discount": 0
                },
                {
                    "appid": 220240,
                    "discount": 0
                },
                "..."
            ],
            "grouped_vote_options": 0,
            "internal_name": "",
            "reveal_time": 0,
            "release_date_min": 0,
            "winner_appid": 0,
            "flag": 0,
            "release_date_max": 0,
            "item_type": 0
        },
        {
            "voteid": 2,
            "active": false,
            "start_time": 1482516000,
            "end_time": 1482602400,
            "app_discounts": [
                {
                    "appid": 211820,
                    "discount": 0
                },
                {
                    "appid": 227300,
                    "discount": 0
                },
                {
                    "appid": 304930,
                    "discount": 0
                },
                "..."
            ],
            "grouped_vote_options": 0,
            "internal_name": "",
            "reveal_time": 0,
            "release_date_min": 0,
            "winner_appid": 0,
            "flag": 0,
            "release_date_max": 0,
            "item_type": 0
        },
        {
            "voteid": 3,
            "active": false,
            "start_time": 1482602400,
            "end_time": 1482688800,
            "app_discounts": [
                {
                    "appid": 440,
                    "discount": 0
                },
                {
                    "appid": 8930,
                    "discount": 0
                },
                {
                    "appid": 72850,
                    "discount": 0
                },
                "..."
            ],
            "grouped_vote_options": 0,
            "internal_name": "",
            "reveal_time": 0,
            "release_date_min": 0,
            "winner_appid": 0,
            "flag": 0,
            "release_date_max": 0,
            "item_type": 0
        },
        "..."
    ],
    "labor_of_love_winners": [
        230410,
        271590,
        3240220,
        "..."
    ]
}
```
