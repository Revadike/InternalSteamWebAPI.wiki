# GET /events/ajaxgetadjacentpartnerevents

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetadjacentpartnerevents/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clan_accountid` | string | `TODO` | `TODO` |
> | `appid` | number | `TODO` | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `events[]` | array | `TODO` |
> | `events[].gid` | string | `TODO` |
> | `events[].clan_steamid` | string | `TODO` |
> | `events[].event_name` | string | `TODO` |
> | `events[].event_type` | number | `TODO` |
> | `events[].appid` | number | `TODO` |
> | `events[].server_address` | string | `TODO` |
> | `events[].server_password` | string | `TODO` |
> | `events[].rtime32_start_time` | number | `TODO` |
> | `events[].rtime32_end_time` | number | `TODO` |
> | `events[].comment_count` | number | `TODO` |
> | `events[].creator_steamid` | string | `TODO` |
> | `events[].last_update_steamid` | string | `TODO` |
> | `events[].event_notes` | string | `TODO` |
> | `events[].jsondata` | string | `TODO` |
> | `events[].announcement_body` | object | `TODO` |
> | `events[].announcement_body.gid` | string | `TODO` |
> | `events[].announcement_body.clanid` | string | `TODO` |
> | `events[].announcement_body.posterid` | string | `TODO` |
> | `events[].announcement_body.headline` | string | `TODO` |
> | `events[].announcement_body.posttime` | number | `TODO` |
> | `events[].announcement_body.updatetime` | number | `TODO` |
> | `events[].announcement_body.body` | string | `TODO` |
> | `events[].announcement_body.commentcount` | number | `TODO` |
> | `events[].announcement_body.tags[]` | array | `TODO` |
> | `events[].announcement_body.tags[].0` | string | `TODO` |
> | `events[].announcement_body.tags[].1` | string | `TODO` |
> | `events[].announcement_body.tags[].2` | string | `TODO` |
> | `events[].announcement_body.tags[].3` | string | `TODO` |
> | `events[].announcement_body.tags[].4` | string | `TODO` |
> | `events[].announcement_body.tags[].5` | string | `TODO` |
> | `events[].announcement_body.tags[].6` | string | `TODO` |
> | `events[].announcement_body.tags[].7` | string | `TODO` |
> | `events[].announcement_body.tags[].8` | string | `TODO` |
> | `events[].announcement_body.tags[].9` | string | `TODO` |
> | `events[].announcement_body.tags[].10` | string | `TODO` |
> | `events[].announcement_body.tags[].11` | string | `TODO` |
> | `events[].announcement_body.language` | number | `TODO` |
> | `events[].announcement_body.hidden` | number | `TODO` |
> | `events[].announcement_body.forum_topic_id` | string | `TODO` |
> | `events[].announcement_body.event_gid` | string | `TODO` |
> | `events[].announcement_body.voteupcount` | number | `TODO` |
> | `events[].announcement_body.votedowncount` | number | `TODO` |
> | `events[].published` | number | `TODO` |
> | `events[].hidden` | number | `TODO` |
> | `events[].rtime32_visibility_start` | number | `TODO` |
> | `events[].rtime32_visibility_end` | number | `TODO` |
> | `events[].broadcaster_accountid` | number | `TODO` |
> | `events[].follower_count` | number | `TODO` |
> | `events[].ignore_count` | number | `TODO` |
> | `events[].forum_topic_id` | string | `TODO` |
> | `events[].rtime32_last_modified` | number | `TODO` |
> | `events[].news_post_gid` | string | `TODO` |
> | `events[].rtime_mod_reviewed` | number | `TODO` |
> | `events[].featured_app_tagid` | number | `TODO` |
> | `events[].referenced_appids[]` | array | `TODO` |
> | `events[].build_id` | number | `TODO` |
> | `events[].build_branch` | string | `TODO` |
> | `events[].votes_up` | number | `TODO` |
> | `events[].votes_down` | number | `TODO` |
> | `events[].comment_type` | string | `TODO` |
> | `events[].gidfeature` | string | `TODO` |
> | `events[].gidfeature2` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/events/ajaxgetadjacentpartnerevents/?clan_accountid=554111&appid=440
```
```json
{
    "success": 1,
    "events": [
        {
            "gid": "5171807897467152870",
            "clan_steamid": "103582791430075519",
            "event_name": "RGL.gg Highlander Grand Finals",
            "event_type": 11,
            "appid": 440,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1629163800,
            "rtime32_end_time": 1629176401,
            "comment_count": 0,
            "creator_steamid": "76561199113285263",
            "last_update_steamid": "76561199113285263",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[\"Finalists Man Crush Monday and Don't Press Tab will face off for $1,024 on August 16th, at 9:30 PM EDT! Watch the match live on RGL.gg\\u2019s official Twitch channel!\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"74b89692600a3f5fe9da31721e3f9d0acd8bd5f6.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"valve_access_log\":[{\"strSteamID\":\"76561199113285263\",\"rtUpdated\":1628967655}]}",
            "announcement_body": {
                "gid": "5171807897467152871",
                "clanid": "554111",
                "posterid": "76561199113285263",
                "headline": "RGL.gg Highlander Grand Finals",
                "posttime": 1628967700,
                "updatetime": 1628967700,
                "body": "[img]{STEAM_CLAN_IMAGE}/554111/74b89692600a3f5fe9da31721e3f9d0acd8bd5f6.png[/img]\n(Image credit: SFM - RedPanda and Poster - Raos)\n\nOn the other side of RGL.gg, Invite Highlander finalists [i]Man Crush Monday[/i] and [i]Don't Press Tab[/i] will face-off on August 16th, at 9:30 PM EDT, for the $1,024 prize pool! Watch the match live on RGL.gg’s official [url=https://www.twitch.tv/RGLgg]Twitch channel[/url].\n\nWith the RGL.gg 2021 Summer seasons coming to an end, registrations for the Fall seasons of Traditional 6v6 and Highlander will be opening soon. If you're interested in participating in RGL.gg, please check the [url=https://rgl.gg/]RGL.gg website[/url] for information and updates. Now is a great time to try out competitive TF2 if you've never tried it. RGL.gg is the largest league in North America. As a bonus, participants will receive in-game medals!",
                "commentcount": 168,
                "tags": [
                    "mod_reviewed",
                    "ModAct_969847436_1628968592_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "4939872515510696321",
                "event_gid": "5171807897467152870",
                "voteupcount": 1718,
                "votedowncount": 94
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "4939872515510696321",
            "rtime32_last_modified": 1630107660,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1628968593,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 1718,
            "votes_down": 94,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "4939872515510696321"
        }
    ]
}
```