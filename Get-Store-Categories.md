# GET /actions/ajaxgetstorecategories
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/actions/ajaxgetstorecategories`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | `TODO` |
> | `[]categoryid` | number | `TODO` |
> | `[]type` | number | `TODO` |
> | `[]name` | string | `TODO` |
> | `[]loc_name` | string | `TODO` |
> | `[]image_path` | string | `TODO` |
> | `[]show_in_search` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/actions/ajaxgetstorecategories
```
```json
[
    {
        "categoryid": 2,
        "type": 1,
        "name": "Single-player",
        "loc_name": "#category_singleplayer",
        "image_path": "v6/ico/ico_singlePlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 1,
        "type": 1,
        "name": "Multi-player",
        "loc_name": "#category_multiplayer",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 20,
        "type": 1,
        "name": "MMO",
        "loc_name": "#category_mmo",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 0
    },
    {
        "categoryid": 50,
        "type": 2,
        "name": "High-Quality Audio",
        "loc_name": "#category_highqualityaudio",
        "image_path": "v6/ico/ico_hdaudio.png",
        "show_in_search": 1
    },
    {
        "categoryid": 49,
        "type": 1,
        "name": "PvP",
        "loc_name": "#category_pvp",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 36,
        "type": 1,
        "name": "Online PvP",
        "loc_name": "#category_online_pvp",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 47,
        "type": 1,
        "name": "LAN PvP",
        "loc_name": "#category_lan_pvp",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 37,
        "type": 1,
        "name": "Shared/Split Screen PvP",
        "loc_name": "#category_local_pvp",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 9,
        "type": 1,
        "name": "Co-op",
        "loc_name": "#category_coop",
        "image_path": "v6/ico/ico_coop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 38,
        "type": 1,
        "name": "Online Co-op",
        "loc_name": "#category_online_coop",
        "image_path": "v6/ico/ico_coop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 48,
        "type": 1,
        "name": "LAN Co-op",
        "loc_name": "#category_lan_coop",
        "image_path": "v6/ico/ico_coop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 39,
        "type": 1,
        "name": "Shared/Split Screen Co-op",
        "loc_name": "#category_local_coop",
        "image_path": "v6/ico/ico_coop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 24,
        "type": 1,
        "name": "Shared/Split Screen",
        "loc_name": "#category_shared_splitscreen",
        "image_path": "v6/ico/ico_coop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 27,
        "type": 1,
        "name": "Cross-Platform Multiplayer",
        "loc_name": "#category_cross_platform_multi",
        "image_path": "v6/ico/ico_multiPlayer.png",
        "show_in_search": 1
    },
    {
        "categoryid": 10,
        "type": 0,
        "name": "Game Demo",
        "loc_name": "#category_demo",
        "image_path": "ico/ico_demo.gif",
        "show_in_search": 0
    },
    {
        "categoryid": 21,
        "type": 0,
        "name": "DLC",
        "loc_name": "#category_DLC",
        "image_path": "v6/ico/ico_dlc.png",
        "show_in_search": 0
    },
    {
        "categoryid": 19,
        "type": 0,
        "name": "Mods",
        "loc_name": "Mods",
        "image_path": "v6/ico/ico_sdk.png",
        "show_in_search": 0
    },
    {
        "categoryid": 7,
        "type": 0,
        "name": "Mods (requires HL1)",
        "loc_name": "#category_hl1mods",
        "image_path": "ico/ico_mod_hl.gif",
        "show_in_search": 0
    },
    {
        "categoryid": 6,
        "type": 0,
        "name": "Mods (requires HL2)",
        "loc_name": "#category_mods",
        "image_path": "ico/ico_mod_hl2.gif",
        "show_in_search": 0
    },
    {
        "categoryid": 22,
        "type": 2,
        "name": "Steam Achievements",
        "loc_name": "#category_steam_achievements",
        "image_path": "v6/ico/ico_achievements.png",
        "show_in_search": 1
    },
    {
        "categoryid": 28,
        "type": 3,
        "name": "Full Controller Support",
        "loc_name": "#category_controller_full",
        "image_path": "v6/ico/ico_controller.png",
        "show_in_search": 1
    },
    {
        "categoryid": 29,
        "type": 2,
        "name": "Steam Trading Cards",
        "loc_name": "#category_steam_trading_cards",
        "image_path": "v6/ico/ico_cards.png",
        "show_in_search": 1
    },
    {
        "categoryid": 13,
        "type": 2,
        "name": "Captions",
        "loc_name": "#category_cc",
        "image_path": "v6/ico/ico_cc.png",
        "show_in_search": 1
    },
    {
        "categoryid": 31,
        "type": 2,
        "name": "VR Support",
        "loc_name": "#category_vr",
        "image_path": "v6/ico/VRIcon.png",
        "show_in_search": 1
    },
    {
        "categoryid": 51,
        "type": 2,
        "name": "Steam China Workshop",
        "loc_name": "#category_steam_workshop",
        "image_path": "v6/ico/ico_workshop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 30,
        "type": 2,
        "name": "Steam Workshop",
        "loc_name": "#category_steam_workshop",
        "image_path": "v6/ico/ico_workshop.png",
        "show_in_search": 1
    },
    {
        "categoryid": 40,
        "type": 2,
        "name": "SteamVR Collectibles",
        "loc_name": "#category_steamvr_collectibles",
        "image_path": "v6/ico/ico_collectibles.png",
        "show_in_search": 1
    },
    {
        "categoryid": 35,
        "type": 2,
        "name": "In-App Purchases",
        "loc_name": "#category_in-app_purchases",
        "image_path": "v6/ico/ico_cart.png",
        "show_in_search": 0
    },
    {
        "categoryid": 18,
        "type": 3,
        "name": "Controller enabled",
        "loc_name": "#category_controller",
        "image_path": "v6/ico/ico_partial_controller.png",
        "show_in_search": 1
    },
    {
        "categoryid": 23,
        "type": 2,
        "name": "Steam Cloud",
        "loc_name": "#category_steam_cloud",
        "image_path": "v6/ico/ico_cloud.png",
        "show_in_search": 1
    },
    {
        "categoryid": 8,
        "type": 2,
        "name": "VAC Enabled",
        "loc_name": "#category_vac_enabled",
        "image_path": "v6/ico/ico_vac.png",
        "show_in_search": 1
    },
    {
        "categoryid": 15,
        "type": 2,
        "name": "Stats",
        "loc_name": "#category_stats",
        "image_path": "v6/ico/ico_stats.png",
        "show_in_search": 0
    },
    {
        "categoryid": 25,
        "type": 2,
        "name": "Steam Leaderboards",
        "loc_name": "#category_steam_leaderboards",
        "image_path": "v6/ico/ico_leaderboards.png",
        "show_in_search": 0
    },
    {
        "categoryid": 32,
        "type": 2,
        "name": "Async Game Notifications",
        "loc_name": "#category_game_notifications",
        "image_path": "v6/ico/ico_turn_notifications.png",
        "show_in_search": 0
    },
    {
        "categoryid": 17,
        "type": 2,
        "name": "Includes level editor",
        "loc_name": "#category_editor",
        "image_path": "v6/ico/ico_editor.png",
        "show_in_search": 0
    },
    {
        "categoryid": 16,
        "type": 2,
        "name": "Includes Source SDK",
        "loc_name": "#category_sdk",
        "image_path": "v6/ico/ico_sdk.png",
        "show_in_search": 1
    },
    {
        "categoryid": 14,
        "type": 2,
        "name": "Commentary",
        "loc_name": "#category_commentary",
        "image_path": "v6/ico/ico_commentary.png",
        "show_in_search": 0
    },
    {
        "categoryid": 41,
        "type": 2,
        "name": "Remote Play on Phone",
        "loc_name": "#category_remoteplay_phone",
        "image_path": "v6/ico/ico_remote_play.png",
        "show_in_search": 1
    },
    {
        "categoryid": 42,
        "type": 2,
        "name": "Remote Play on Tablet",
        "loc_name": "#category_remoteplay_tablet",
        "image_path": "v6/ico/ico_remote_play.png",
        "show_in_search": 1
    },
    {
        "categoryid": 43,
        "type": 2,
        "name": "Remote Play on TV",
        "loc_name": "#category_remoteplay_tv",
        "image_path": "v6/ico/ico_remote_play.png",
        "show_in_search": 1
    },
    {
        "categoryid": 44,
        "type": 2,
        "name": "Remote Play Together",
        "loc_name": "#category_remoteplay_together",
        "image_path": "v6/ico/ico_remote_play_together.png",
        "show_in_search": 1
    },
    {
        "categoryid": 990,
        "type": 1,
        "name": "Soundtracks",
        "loc_name": "home_viewsettings_Soundtracks",
        "image_path": "",
        "show_in_search": 1
    }
]
```