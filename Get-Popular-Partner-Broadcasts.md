# GET /broadcast/ajaxgetpopularpartnerbroadcasts

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxgetpopularpartnerbroadcasts/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `minviews` | string | No | `TODO` |
> | `tagid` | string | No | The tag ID |
> | `genreid` | string | No | `TODO` |
> | `categoryid` | string | No | The category ID |
> | `maxbroadcasts` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `filtered[]` | array | The filtered broadcasts |
> | `filtered[].accountid` | number | The account ID |
> | `filtered[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `filtered[].title` | string | The title |
> | `filtered[].duration` | number | The duration (in seconds) |
> | `filtered[].viewer_count` | number | The number of viewers |
> | `filtered[].has_adult_content` | number | Whether it has adult content |
> | `filtered[].relay_broadcast_id` | string | The relay broadcast ID |
> | `filtered[].thumbnail_http_address` | string | URL of the thumbnail |
> | `filtered[].whitelist_rank` | number | The whitelist rank |
> | `filtered[].rowversion` | string | The row version |
> | `filtered[].default_selection_priority` | number | The default selection priority |
> | `filtered[].snr` | string | The Steam network request ID |
> | `filtered[].app_name` | string | The app name |
> | `filtered[].app_link` | string | The app URL |
> | `filtered[].app_capsule_image` | string | URL of the app capsule image |
> | `filtered[].popular` | boolean | Whether it is popular |
> | `filtered[].hub_popular` | boolean | Whether it is popular in the hub |
> | `filtered[].broadcaststeamid` | string | The 64-bit SteamID of the broadcaster |
> | `filtered[].store_title` | string | The store title |
> | `filtered[].left_panel` | string | The left panel (HTML) |
> | `filtered[].right_panel` | string | The right panel (HTML) |
> | `filtered[].broadcast_chat_visibility` | string | The broadcast chat visibility |
> | `total_count` | number | The total number of items |
> | `err_msg` | string | The error message |
> | `rgAppData` | object | The app data, keyed by AppID |
> | `rgAppData.:appid` | object | The app data, keyed by AppID |
> | `rgAppData.:appid.name` | string | The name |
> | `rgAppData.:appid.url_name` | string | The URL name |
> | `rgAppData.:appid.discount_block` | string | The discount block (HTML) |
> | `rgAppData.:appid.descids[]` | array | Array of description IDs |
> | `rgAppData.:appid.small_capsulev5` | string | `TODO` |
> | `rgAppData.:appid.tags[]` | array | The tags |
> | `rgAppData.:appid.tagids[]` | array | Array of tag IDs |
> | `rgAppData.:appid.os_windows` | boolean | Whether it supports Windows |
> | `rgAppData.:appid.os_macos` | boolean | Whether it supports macOS |
> | `rgAppData.:appid.has_live_broadcast` | boolean | Whether it has a live broadcast |
> | `rgAppData.:appid.discount` | boolean | Whether the item is discounted |
> | `rgAppData.:appid.localized` | boolean | Whether it is localized |
> | `rgAppData.:appid.os_linux` | boolean | Whether it supports Linux |
> | `rgAppData.:appid.coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `rgAppData.:appid.has_adult_content_violence` | boolean | Whether it has adult content with violence |
> | `rgAppData.:appid.early_access` | boolean | Whether the app is in early access |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetpopularpartnerbroadcasts/?minviews=1&tagid=0&genreid=0&categoryid=0&maxbroadcasts=12
```
```json
{
    "success": 1,
    "filtered": [
        {
            "accountid": 1524949844,
            "appid": 4508340,
            "title": "",
            "duration": 243591,
            "viewer_count": 19529,
            "viewer_count_trusted": "19296",
            "has_adult_content": 0,
            "relay_broadcast_id": "2735035306250656200",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199485215572/8350109756611491017/thumbnail/?broadcast_origin=ext2-sgp1.steamserver.net",
            "whitelist_rank": 1,
            "rowversion": "210257772870",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199485215572",
            "app_name": "NTE: Neverness to Everness",
            "app_link": "https://store.steampowered.com/app/4508340/NTE_Neverness_to_Everness/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4508340/2865c1f08217110a549e039a81a6461d8dc3c1d0/header_292x136.jpg?t=1790722094",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199485215572",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4508340/bbbc660d18cbfafc7dc72dcf8282bfcd3d50debc/broadcast_left_panel.jpg?t=1790722094",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4508340/5093eaf024a5147f70b74b4d6ffeb5a680852857/broadcast_right_panel.jpg?t=1790722094",
            "broadcast_chat_visibility": "show"
        },
        {
            "accountid": 1556386530,
            "appid": 1551980,
            "title": "",
            "duration": 106671,
            "viewer_count": 8869,
            "viewer_count_trusted": "8605",
            "has_adult_content": 0,
            "relay_broadcast_id": "7689168635548015844",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199516652258/608087240484007700/thumbnail/?broadcast_origin=ext3-fra2.steamserver.net",
            "whitelist_rank": 0,
            "event_gid": [
                "687518426922486116"
            ],
            "rowversion": "210257765771",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199516652258",
            "app_name": "Clive Barker's Hellraiser: Revival",
            "app_link": "https://store.steampowered.com/app/1551980/Clive_Barkers_Hellraiser_Revival/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1551980/d1e7111b93b6a8b3eb029908887648348c2c55e6/header_292x136.jpg?t=1791462446",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199516652258",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1551980/063fab3af4345a6d9f5562ebfb5d963f5705ca5f/broadcast_left_panel.jpg?t=1791462446",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1551980/4d1394fb8a9c7ce81019a4366a5afcb32d3c896c/broadcast_right_panel.jpg?t=1791462446",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 1204084968,
            "appid": 2254990,
            "title": "",
            "duration": 243579,
            "viewer_count": 5542,
            "viewer_count_trusted": "5408",
            "has_adult_content": 0,
            "relay_broadcast_id": "1835587410478940896",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199164350696/5675618963473530479/thumbnail/?broadcast_origin=ext2-fra1.steamserver.net",
            "whitelist_rank": 0,
            "rowversion": "210257765763",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199164350696",
            "app_name": "Permafrost",
            "app_link": "https://store.steampowered.com/app/2254990/Permafrost/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2254990/693eff202c061aaecba330b44d76485a672bea97/header_292x136.jpg?t=1791551921",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199164350696",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2254990/e2a11cbf7792a049ffeefa6c1f1f8e095ab136be/broadcast_left_panel.jpg?t=1791551921",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2254990/dacdb4a724781a5314240451034310a628ab170b/broadcast_right_panel.jpg?t=1791551921",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 1848156593,
            "appid": 632360,
            "title": "",
            "duration": 1652,
            "viewer_count": 2745,
            "viewer_count_trusted": "2683",
            "has_adult_content": 0,
            "relay_broadcast_id": "5464468922478625233",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199808422321/4977926208586901017/thumbnail/?broadcast_origin=ext3-lhr1.steamserver.net",
            "whitelist_rank": 0,
            "rowversion": "210257773015",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199808422321",
            "app_name": "Risk of Rain 2",
            "app_link": "https://store.steampowered.com/app/632360/Risk_of_Rain_2/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/632360/77f4cff7fea7de8a4566d1fb76ace16967604da7/header_292x136_alt_assets_7.jpg?t=1791475448",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199808422321",
            "store_title": "Replay: Watch our illustrious Community Manager clown on some lemurians",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/632360/07c7e87aa02b03646cdbaa62fcadd82e5c643ca2/broadcast_left_panel.jpg?t=1791475448",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/632360/ad3686166113bb5ce202356ef1d8a1073e15f4ce/broadcast_right_panel.jpg?t=1791475448",
            "broadcast_chat_visibility": "hide"
        },
        {
            "accountid": 1838752780,
            "appid": 4954910,
            "title": "",
            "duration": 243586,
            "viewer_count": 2613,
            "viewer_count_trusted": "2601",
            "has_adult_content": 0,
            "relay_broadcast_id": "1361646484160276719",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199799018508/526175088270501806/thumbnail/?broadcast_origin=ext1-ord1.steamserver.net",
            "whitelist_rank": 1,
            "rowversion": "210257766379",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199799018508",
            "app_name": "Scam With Your Friends",
            "app_link": "https://store.steampowered.com/app/4954910/Scam_With_Your_Friends/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4954910/128effac3212fc1b92b4f6cd8891995df0d4b199/header_292x136.jpg?t=1791402592",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199799018508",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://store.steampowered.com//public/images/broadcast/Template_Left1.jpg",
            "right_panel": "https://store.steampowered.com//public/images/broadcast/Template_Right1.jpg",
            "broadcast_chat_visibility": "show"
        },
        {
            "accountid": 1590891040,
            "appid": 2333000,
            "title": "",
            "duration": 197218,
            "viewer_count": 2585,
            "viewer_count_trusted": "2494",
            "has_adult_content": 0,
            "relay_broadcast_id": "3137804065411794666",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199551156768/5812535174897630771/thumbnail/?broadcast_origin=ext4-fra1.steamserver.net",
            "whitelist_rank": 2,
            "rowversion": "210257766373",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199551156768",
            "app_name": "Silver Pines",
            "app_link": "https://store.steampowered.com/app/2333000/Silver_Pines/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2333000/2ce661be5b6e60b8fcc92ecdf3f9dc2dca2a9037/header_292x136.jpg?t=1791483390",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199551156768",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2333000/dde76b8259ff6cc2718684be563c955628907da7/broadcast_left_panel.jpg?t=1791483390",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2333000/dfed9031a3f7a1faf0330305cc028f1a3db8863b/broadcast_right_panel.jpg?t=1791483390",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 882745556,
            "appid": 227300,
            "title": "",
            "duration": 243584,
            "viewer_count": 2420,
            "viewer_count_trusted": "2381",
            "has_adult_content": 0,
            "relay_broadcast_id": "3062292040552304002",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561198843011284/1945372661529648502/thumbnail/?broadcast_origin=ext1-fra1.steamserver.net",
            "whitelist_rank": 0,
            "rowversion": "210257772885",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561198843011284",
            "app_name": "Euro Truck Simulator 2",
            "app_link": "https://store.steampowered.com/app/227300/Euro_Truck_Simulator_2/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/227300/4f6ff00d3732ed0da2e28a4e7182f0036df8ab90/header_292x136_alt_assets_8.jpg?t=1790001194",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561198843011284",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/227300/14ab9777ac6f6f6e93da6a6b4b2ad1613e0d6a9e/broadcast_left_panel.jpg?t=1790001194",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/227300/7ef6b0e3086b3528c124e044244af282ffc77cbc/broadcast_right_panel.jpg?t=1790001194",
            "broadcast_chat_visibility": "hide"
        },
        {
            "accountid": 667165302,
            "appid": 499170,
            "title": "",
            "duration": 85832,
            "viewer_count": 2392,
            "viewer_count_trusted": "2283",
            "has_adult_content": 0,
            "relay_broadcast_id": "2444390308286137748",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561198627431030/2412487547555702353/thumbnail/?broadcast_origin=ext1-fra2.steamserver.net",
            "whitelist_rank": 0,
            "rowversion": "210257765787",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561198627431030",
            "app_name": "Order of the Sinking Star",
            "app_link": "https://store.steampowered.com/app/499170/Order_of_the_Sinking_Star/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/499170/deda420d9e42288f4734a068c707f4c156203969/header_292x136.jpg?t=1791569501",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561198627431030",
            "store_title": "Now Broadcasting: Watch the community play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/499170/22e6ddd80b30a0cec593d9d4112502c9668fea35/broadcast_left_panel.jpg?t=1791569501",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/499170/f9ae7a544f22a5304093bc4fccdee6cbb2835b27/broadcast_right_panel.jpg?t=1791569501",
            "broadcast_chat_visibility": "hide"
        },
        {
            "accountid": 1586683323,
            "appid": 2475460,
            "title": "",
            "duration": 243578,
            "viewer_count": 2231,
            "viewer_count_trusted": "2202",
            "has_adult_content": 0,
            "relay_broadcast_id": "5948808350602333430",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199546949051/6671828460937548774/thumbnail/?broadcast_origin=ext2-fra1.steamserver.net",
            "publisher": "1",
            "whitelist_rank": 0,
            "rowversion": "210257769598",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199546949051",
            "app_name": "SOS OPS!",
            "app_link": "https://store.steampowered.com/app/2475460/SOS_OPS/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2475460/a0a7b4a2b2526ae76cab0f0ba6e87e63d962c1a7/header_292x136.jpg?t=1791094099",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199546949051",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2475460/4167bac5c59da687814034771a4297333bd8e8be/broadcast_left_panel.jpg?t=1791094099",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2475460/01dee7d669375c6608d6941dc8b665b1c876bd09/broadcast_right_panel.jpg?t=1791094099",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 21786,
            "appid": 3883570,
            "title": "",
            "duration": 21392,
            "viewer_count": 1960,
            "viewer_count_trusted": "1893",
            "has_adult_content": 0,
            "relay_broadcast_id": "1156991456826374353",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561197960287514/5350249534353209689/thumbnail/?broadcast_origin=ext1-fra1.steamserver.net",
            "publisher": "1",
            "whitelist_rank": 0,
            "event_gid": [
                "693148560867199257"
            ],
            "rowversion": "210257765782",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561197960287514",
            "app_name": "Invokyr",
            "app_link": "https://store.steampowered.com/app/3883570/Invokyr/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3883570/a1d37fb2bf0de54d1746d1aa4b83fb7ca81700d8/header_292x136.jpg?t=1791547174",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561197960287514",
            "store_title": "Now Broadcasting: Watch the community play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3883570/564d8b7175231a68330f6a5cca04acbf59b8e434/broadcast_left_panel.jpg?t=1791547174",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3883570/2ce235824649a57bca27ae15f6e4deab4ea100a2/broadcast_right_panel.jpg?t=1791547174",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 1926687306,
            "appid": 4656000,
            "title": "",
            "duration": 243582,
            "viewer_count": 1566,
            "viewer_count_trusted": "1508",
            "has_adult_content": 0,
            "relay_broadcast_id": "658634785425762917",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199886953034/4696773177860819590/thumbnail/?broadcast_origin=ext2-fra2.steamserver.net",
            "publisher": "1",
            "whitelist_rank": 0,
            "rowversion": "210257765781",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199886953034",
            "app_name": "BOMBANANA!",
            "app_link": "https://store.steampowered.com/app/4656000/BOMBANANA/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4656000/99c086faba625a8d3bc459bab444087d257ccbe1/header_292x136.jpg?t=1791542068",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199886953034",
            "store_title": "Now Broadcasting: Watch the community play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4656000/517495f82f58c492de061b2f43af674b86eff64c/broadcast_left_panel.jpg?t=1791542068",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4656000/0bf0613a007a6d8ed09a81aab131cfbe2265a9a8/broadcast_right_panel.jpg?t=1791542068",
            "broadcast_chat_visibility": "remove"
        },
        {
            "accountid": 1700115744,
            "appid": 1924600,
            "title": "",
            "duration": 40571,
            "viewer_count": 1275,
            "viewer_count_trusted": "1262",
            "has_adult_content": 0,
            "relay_broadcast_id": "8796474246396604481",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199660381472/4278731992306866650/thumbnail/?broadcast_origin=ext1-fra1.steamserver.net",
            "whitelist_rank": 0,
            "event_gid": [
                "680763027479333072"
            ],
            "rowversion": "210257742989",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199660381472",
            "app_name": "March of Giants",
            "app_link": "https://store.steampowered.com/app/1924600/March_of_Giants/",
            "app_capsule_image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1924600/8b24620adeec40c48a8f9926f7e67645817d19af/header_292x136_alt_assets_0.jpg?t=1790943310",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199660381472",
            "store_title": "Now Broadcasting: Watch the developer play",
            "left_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1924600/00b81a2668bcf722015c223a93129a266a7f506e/broadcast_left_panel.jpg?t=1790943310",
            "right_panel": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1924600/60845f0c49ab645fc81cdd027efd4f02695d67b2/broadcast_right_panel.jpg?t=1790943310",
            "broadcast_chat_visibility": "hide"
        }
    ],
    "total_count": 843,
    "err_msg": "",
    "rgAppData": {
        "227300": {
            "name": "Euro Truck Simulator 2",
            "url_name": "Euro_Truck_Simulator_2",
            "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/227300/d250b9e96478beaa1b8b46c3b1f4b7ec3b2523d0/capsule_184x69_alt_assets_8.jpg?t=1790001194",
            "tags": [
                "Driving",
                "Transportation",
                "Simulation",
                "Open World",
                "Automobile Sim"
            ],
            "tagids": [
                1644,
                10383,
                599,
                1695,
                1100687,
                4175,
                1669,
                1654,
                3834,
                4695,
                9204,
                12472,
                4166,
                3859,
                7481,
                5350,
                1697,
                21,
                597,
                492
            ],
            "os_windows": true,
            "os_macos": true,
            "os_linux": true,
            "has_live_broadcast": true,
            "localized": true,
            "localized_english": true,
            "status_string": "New Content Now Available",
            "creator_clan_ids": [
                4036972
            ]
        },
        "499170": {
            "name": "Order of the Sinking Star",
            "url_name": "Order_of_the_Sinking_Star",
            "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3049\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">30,49€</div></div></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/499170/6932c737232e6b2ba967b37509f3d38c6e063706/capsule_184x69.jpg?t=1791569501",
            "tags": [
                "Puzzle",
                "Adventure",
                "Sokoban",
                "Exploration",
                "3D"
            ],
            "tagids": [
                1664,
                21,
                1730,
                3834,
                4191,
                4791,
                1684,
                3942,
                7481,
                6869,
                9592,
                1695,
                4182,
                1742,
                492,
                6625,
                7569,
                4026,
                1710,
                4305
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "localized": true,
            "localized_english": true,
            "creator_clan_ids": [
                32981301,
                33788459
            ]
        },
        "632360": {
            "name": "Risk of Rain 2",
            "url_name": "Risk_of_Rain_2",
            "discount_block": "<div class=\"discount_block \" data-price-final=\"824\" data-bundlediscount=\"0\" data-discount=\"67\"><div class=\"discount_pct\" aria-hidden=\"true\">-67%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">24,99€</div><div class=\"discount_final_price\">8,24€</div></div><span class=\"discount_aria_label\">67% off. 24,99€ normally, discounted to 8,24€</span></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/632360/5ba43dcf3b0ee6c51bb303561e1ecc66c563fa64/capsule_184x69_alt_assets_7.jpg?t=1791475448",
            "tags": [
                "Third-Person Shooter",
                "Action Roguelike",
                "Multiplayer",
                "Co-op",
                "Roguelike"
            ],
            "tagids": [
                3814,
                42804,
                3859,
                1685,
                1716,
                3959,
                19,
                353880,
                4236,
                3843,
                1774,
                1756,
                4026,
                492,
                1697,
                1662,
                4182,
                7948,
                493,
                4885
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "discount": true,
            "localized": true,
            "localized_english": true,
            "status_string": "Just Updated",
            "creator_clan_ids": [
                2428135,
                45106745
            ]
        },
        "1551980": {
            "name": "Clive Barker's Hellraiser: Revival",
            "url_name": "Clive_Barkers_Hellraiser_Revival",
            "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
            "descids": [
                1,
                2,
                5
            ],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1551980/c8642c8c08272cb8646e851aa464a2e627438d19/capsule_184x69.jpg?t=1791462446",
            "tags": [
                "Gore",
                "Action",
                "Sexual Content",
                "Horror",
                "Nudity"
            ],
            "tagids": [
                4345,
                19,
                12095,
                1667,
                6650,
                4166,
                3839,
                21,
                4342,
                4667,
                9541,
                1721,
                3978,
                4182,
                1664,
                1742,
                1710,
                1662,
                1663,
                5900
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "localized": true,
            "localized_english": true,
            "has_adult_content_violence": true,
            "has_adult_content_sex": true,
            "creator_clan_ids": [
                32513338
            ]
        },
        "1924600": {
            "name": "March of Giants",
            "url_name": "March_of_Giants",
            "discount_block": "<div class=\"discount_block empty \"></div>",
            "descids": [
                2,
                5
            ],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1924600/dd7bb5a8e394203db837ec163461a529096475b4/capsule_184x69_alt_assets_0.jpg?t=1790943310",
            "tags": [
                "Free to Play",
                "MOBA",
                "Multiplayer",
                "Strategy",
                "PvP"
            ],
            "tagids": [
                113,
                1718,
                3859,
                9,
                1775,
                19,
                1676,
                5055,
                1645,
                1684,
                1678,
                1685,
                3843,
                3878,
                4711,
                599,
                5711,
                1708,
                3993,
                4168
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "coming_soon": true,
            "release_date_string": "Available: Coming soon",
            "localized": true,
            "localized_english": true,
            "has_adult_content_violence": true,
            "creator_clan_ids": [
                33075774
            ]
        },
        "2254990": {
            "name": "Permafrost",
            "url_name": "Permafrost",
            "discount_block": "<div class=\"discount_block \" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"20\"><div class=\"discount_pct\" aria-hidden=\"true\">-20%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">24,99€</div><div class=\"discount_final_price\">19,99€</div></div><span class=\"discount_aria_label\">20% off. 24,99€ normally, discounted to 19,99€</span></div>",
            "descids": [
                2,
                5
            ],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2254990/024db5584cd87b23dd37229e049378f2d4828bdb/capsule_184x69.jpg?t=1791551921",
            "tags": [
                "Early Access",
                "Open World Survival Craft",
                "Survival",
                "Online Co-Op",
                "Exploration"
            ],
            "tagids": [
                493,
                1100689,
                1662,
                3843,
                3834,
                1702,
                1643,
                19,
                3859,
                3835,
                1685,
                1695,
                4106,
                1697,
                21,
                4166,
                30358,
                7332,
                9803,
                4236
            ],
            "os_windows": true,
            "early_access": true,
            "recent_early_access": true,
            "has_live_broadcast": true,
            "discount": true,
            "localized": true,
            "localized_english": true,
            "has_adult_content_violence": true
        },
        "2333000": {
            "name": "Silver Pines",
            "url_name": "Silver_Pines",
            "discount_block": "<div class=\"discount_block \" data-price-final=\"2249\" data-bundlediscount=\"0\" data-discount=\"10\"><div class=\"discount_pct\" aria-hidden=\"true\">-10%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">24,99€</div><div class=\"discount_final_price\">22,49€</div></div><span class=\"discount_aria_label\">10% off. 24,99€ normally, discounted to 22,49€</span></div>",
            "descids": [
                5
            ],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2333000/1d876833b58e192d06e6067a84da77c2768c30e4/capsule_184x69.jpg?t=1791483390",
            "tags": [
                "Exploration",
                "Horror",
                "Metroidvania",
                "2.5D",
                "Survival Horror"
            ],
            "tagids": [
                3834,
                1667,
                1628,
                4975,
                3978,
                3798,
                4106,
                6276,
                6691,
                6052,
                9592,
                1721,
                1695,
                19,
                1742,
                6815,
                4166,
                5716,
                21,
                44868
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "discount": true,
            "localized": true,
            "localized_english": true,
            "creator_clan_ids": [
                32941731
            ]
        },
        "2475460": {
            "name": "SOS OPS!",
            "url_name": "SOS_OPS",
            "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2475460/5344dee4abc51a44a5ff48fe7e4508187f885f6f/capsule_184x69.jpg?t=1791094099",
            "tags": [
                "Co-op",
                "Parody ",
                "Third Person",
                "Funny",
                "Physics"
            ],
            "tagids": [
                1685,
                4878,
                1697,
                4136,
                3968,
                3859,
                7108,
                1664,
                4726,
                4747,
                3843,
                6129,
                21,
                7178,
                4305,
                4036,
                4191,
                5395,
                4562,
                4106
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "localized": true,
            "localized_english": true,
            "creator_clan_ids": [
                44758681,
                45736840
            ]
        },
        "3883570": {
            "name": "Invokyr",
            "url_name": "Invokyr",
            "discount_block": "<div class=\"discount_block \" data-price-final=\"974\" data-bundlediscount=\"0\" data-discount=\"25\"><div class=\"discount_pct\" aria-hidden=\"true\">-25%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">12,99€</div><div class=\"discount_final_price\">9,74€</div></div><span class=\"discount_aria_label\">25% off. 12,99€ normally, discounted to 9,74€</span></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3883570/5af07df8afce5c9e5feb755c2b47a277f679399a/capsule_184x69.jpg?t=1791547174",
            "tags": [
                "Early Access",
                "Horror",
                "Online Co-Op",
                "Co-op",
                "Survival Horror"
            ],
            "tagids": [
                493,
                1667,
                3843,
                1685,
                3978,
                3839,
                3859,
                1721,
                3834,
                1770,
                10808,
                19995,
                5716,
                21,
                4106,
                1662,
                7556,
                4342,
                4166,
                492
            ],
            "os_windows": true,
            "early_access": true,
            "recent_early_access": true,
            "has_live_broadcast": true,
            "discount": true,
            "localized": true,
            "localized_english": true,
            "creator_clan_ids": [
                42815408
            ]
        },
        "4508340": {
            "name": "NTE: Neverness to Everness",
            "url_name": "NTE_Neverness_to_Everness",
            "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4508340/a97040318ffcf7e02ee7dbe08dd2cd9cb3684f20/capsule_184x69.jpg?t=1790722094",
            "tags": [
                "Free to Play",
                "Anime",
                "Open World",
                "RPG",
                "Story Rich"
            ],
            "tagids": [
                113,
                4085,
                1695,
                122,
                1742,
                21,
                3834,
                19,
                4106,
                3993,
                3859,
                4182,
                1697,
                1646,
                1721,
                4726,
                4191,
                4166,
                3835,
                1751
            ],
            "os_windows": true,
            "has_live_broadcast": true,
            "localized": true,
            "localized_english": true
        },
        "4656000": {
            "name": "BOMBANANA!",
            "url_name": "BOMBANANA",
            "discount_block": "<div class=\"discount_block \" data-price-final=\"489\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">8,15€</div><div class=\"discount_final_price\">4,89€</div></div><span class=\"discount_aria_label\">40% off. 8,15€ normally, discounted to 4,89€</span></div>",
            "descids": [
                5
            ],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4656000/4b28cb7e3572e7ab0ffcd6a53030b1a719ff3fff/capsule_184x69.jpg?t=1791542068",
            "tags": [
                "Multiplayer",
                "Online Co-Op",
                "Team-Based",
                "Puzzle",
                "Party Game"
            ],
            "tagids": [
                3859,
                3843,
                5711,
                1664,
                7178,
                1719,
                597,
                16689,
                4136,
                492,
                1685,
                4191,
                3839,
                4726,
                6426,
                4305,
                5350,
                42152,
                4252,
                1721
            ],
            "os_windows": true,
            "os_macos": true,
            "has_live_broadcast": true,
            "discount": true,
            "localized": true,
            "localized_english": true,
            "creator_clan_ids": [
                45812612
            ]
        },
        "4954910": {
            "name": "Scam With Your Friends",
            "url_name": "Scam_With_Your_Friends",
            "discount_block": "<div class=\"discount_block empty \"></div>",
            "descids": [],
            "small_capsulev5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4954910/fdc89c6c4b782fa4cf0e73269a6d235d491fffae/capsule_184x69.jpg?t=1791402592",
            "tags": [
                "Early Access",
                "Online Co-Op",
                "Artificial Intelligence",
                "Voice Control",
                "Job Simulator"
            ],
            "tagids": [
                493,
                3843,
                7926,
                27758,
                35079,
                19995,
                599,
                1685,
                42152,
                6378,
                1719,
                5502,
                7178,
                4136,
                4508,
                16689,
                11333,
                1759,
                5125,
                1669
            ],
            "os_windows": true,
            "early_access": true,
            "has_live_broadcast": true,
            "coming_soon": true,
            "release_date_string": "Available: October 2026",
            "coming_soon_string": "Coming October 2026",
            "localized": true,
            "localized_english": true
        }
    }
}
```