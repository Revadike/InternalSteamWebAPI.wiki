# GET /um/MarketingMessages/GetMarketingMessagesForUser/

Calls the `MarketingMessages.GetMarketingMessagesForUser` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/MarketingMessages/GetMarketingMessagesForUser/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CMarketingMessages_GetMarketingMessagesForUser_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_marketingmessages.proto) protobuf message |
>
> **Message**: `CMarketingMessages_GetMarketingMessagesForUser_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `include_seen_messages` | bool | 1 | `TODO` |
> | `country_code` | string | 2 | The country code of the region (e.g. `US`) |
> | `elanguage` | int32 | 3 | The numeric language code |
> | `operating_system` | int32 | 4 | `TODO` |
> | `client_package_version` | int32 | 5 | `TODO` |
> | `context` | object (`StoreBrowseContext`) | 6 | The store context |
> | `data_request` | object (`StoreBrowseItemDataRequest`) | 7 | The data to include in the response |

## Response
> ### 200 OK
>
> **Message**: `CMarketingMessages_GetMarketingMessagesForUser_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `messages` | array (object (`CMarketingMessages_GetMarketingMessagesForUser_Response_MarketingMessageForUser`)) | 1 | A list of `CMarketingMessages_GetMarketingMessagesForUser_Response_MarketingMessageForUser` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
GET https://store.steampowered.com/um/MarketingMessages/GetMarketingMessagesForUser/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "messages": [
        {
            "message": {
                "gid": "7354869074986464861",
                "title": "Major Update - Dune: Awakening",
                "type": 10,
                "associated_item_id": {
                    "appid": 1172710
                },
                "template_type": "image",
                "template_vars_json": "{\"type\": \"partner_event\",\"button_text\": \"Click for details\",\"linkurl\": \"https://store.steampowered.com/app/1172710\",\"hide_price\": 1,\"custom_display\": \"partner_event\",\"ll_image\": {\"english\": {\"type\": \"file\",\"path\": \"932c9c8f0cbccff38578b6b3eec8d619afd4c6c3.jpg\"}},\"partner\": \" Funcom\",\"update_event_gid\": \"713417933269762400\",\"update_event_clan_accountid\": 42849822,\"last_asset_mtime\": 1795548573,\"localized_alt_text\": [\"Dune Awakening\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\"]}"
            }
        },
        {
            "message": {
                "gid": "8048027498351105813",
                "title": "Midweek - RACCOIN",
                "type": 11,
                "associated_item_id": {
                    "appid": 3784030
                },
                "template_type": "image",
                "template_vars_json": "{\"type\": \"image\",\"button_text\": \"Click for details\",\"linkurl\": \"https://store.steampowered.com/app/3784030\",\"hide_price\": 0,\"custom_display\": \"mm_auto_render\",\"ll_image\": {},\"autorender_assets_without_overrides\": 1,\"partner\": \"Playstack\"}"
            }
        },
        {
            "message": {
                "gid": "7718284139544538760",
                "title": "2026 BGM Game Expo Winter (Global CN)",
                "type": 6,
                "template_type": "image",
                "template_vars_json": "{\"type\": \"image\",\"button_text\": \"Click for details\",\"hide_price\": 0,\"ll_image\": {\"english\": {\"type\": \"file\",\"path\": \"30c7538348d2b9ddf1bd964843c2748c2a55f29f.jpg\"},\"schinese\": {\"type\": \"file\",\"path\": \"9ae797ba7658a28805e0d8562913098f028ed953.jpg\"},\"sc_schinese\": {\"type\": \"file\",\"path\": \"9ae797ba7658a28805e0d8562913098f028ed953.jpg\"}},\"last_asset_mtime\": 1795561219,\"localized_alt_text\": [\"BGM Game Expo. December 5 through the 6 at Shanghai Station. Organized by Best Game Market and co-organized by infinifun and 新物集.\",\"\",\"\",\"\",\"\",\"\",\"新物集 BGM 游戏展。12 月 5 日至 6 日于中国上海召开。主办机构为 BGM 游戏展，联合主办机构为 infinifun 与新物集。\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\",\"\"],\"linkurl\": \"https://store.steampowered.com/sale/BGMGameExpo2026Winter\",\"partner\": \"Best Game Market\"}"
            }
        },
        "..."
    ]
}
```
