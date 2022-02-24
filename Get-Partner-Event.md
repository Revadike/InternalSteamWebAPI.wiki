# GET /events/ajaxgetpartnerevent

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetpartnerevent`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clan_accountid` | string | `TODO` | `TODO` |
> | `announcement_gid` | string | `TODO` | `TODO` |
> | `event_gid` | string | `TODO` | `TODO` |
> | `lang_list` | string | `TODO` | `TODO` |
> | `last_modified_time` | string | `TODO` | `TODO` |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |
> | `for_edit` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `event` | object | `TODO` |
> | `event.gid` | string | `TODO` |
> | `event.clan_steamid` | string | `TODO` |
> | `event.event_name` | string | `TODO` |
> | `event.event_type` | number | `TODO` |
> | `event.appid` | number | `TODO` |
> | `event.server_address` | string | `TODO` |
> | `event.server_password` | string | `TODO` |
> | `event.rtime32_start_time` | number | `TODO` |
> | `event.rtime32_end_time` | number | `TODO` |
> | `event.comment_count` | number | `TODO` |
> | `event.creator_steamid` | string | `TODO` |
> | `event.last_update_steamid` | string | `TODO` |
> | `event.event_notes` | string | `TODO` |
> | `event.jsondata` | string | `TODO` |
> | `event.announcement_body` | object | `TODO` |
> | `event.announcement_body.gid` | string | `TODO` |
> | `event.announcement_body.clanid` | string | `TODO` |
> | `event.announcement_body.posterid` | string | `TODO` |
> | `event.announcement_body.headline` | string | `TODO` |
> | `event.announcement_body.posttime` | number | `TODO` |
> | `event.announcement_body.updatetime` | number | `TODO` |
> | `event.announcement_body.body` | string | `TODO` |
> | `event.announcement_body.commentcount` | number | `TODO` |
> | `event.announcement_body.tags[]` | array | `TODO` |
> | `event.announcement_body.tags[].0` | string | `TODO` |
> | `event.announcement_body.tags[].1` | string | `TODO` |
> | `event.announcement_body.tags[].2` | string | `TODO` |
> | `event.announcement_body.tags[].3` | string | `TODO` |
> | `event.announcement_body.tags[].4` | string | `TODO` |
> | `event.announcement_body.tags[].5` | string | `TODO` |
> | `event.announcement_body.tags[].6` | string | `TODO` |
> | `event.announcement_body.tags[].7` | string | `TODO` |
> | `event.announcement_body.tags[].8` | string | `TODO` |
> | `event.announcement_body.tags[].9` | string | `TODO` |
> | `event.announcement_body.tags[].10` | string | `TODO` |
> | `event.announcement_body.tags[].11` | string | `TODO` |
> | `event.announcement_body.language` | number | `TODO` |
> | `event.announcement_body.hidden` | number | `TODO` |
> | `event.announcement_body.forum_topic_id` | string | `TODO` |
> | `event.announcement_body.event_gid` | string | `TODO` |
> | `event.announcement_body.voteupcount` | number | `TODO` |
> | `event.announcement_body.votedowncount` | number | `TODO` |
> | `event.published` | number | `TODO` |
> | `event.hidden` | number | `TODO` |
> | `event.rtime32_visibility_start` | number | `TODO` |
> | `event.rtime32_visibility_end` | number | `TODO` |
> | `event.broadcaster_accountid` | number | `TODO` |
> | `event.follower_count` | number | `TODO` |
> | `event.ignore_count` | number | `TODO` |
> | `event.forum_topic_id` | string | `TODO` |
> | `event.rtime32_last_modified` | number | `TODO` |
> | `event.news_post_gid` | string | `TODO` |
> | `event.rtime_mod_reviewed` | number | `TODO` |
> | `event.featured_app_tagid` | number | `TODO` |
> | `event.referenced_appids[]` | array | `TODO` |
> | `event.build_id` | number | `TODO` |
> | `event.build_branch` | string | `TODO` |
> | `event.votes_up` | number | `TODO` |
> | `event.votes_down` | number | `TODO` |
> | `event.comment_type` | string | `TODO` |
> | `event.gidfeature` | string | `TODO` |
> | `event.gidfeature2` | string | `TODO` |
> | `event.clan_steamid_original` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/events/ajaxgetpartnerevent?clan_accountid=27574735&announcement_gid=3059610062024562342&lang_list=0&last_modified_time=1620090372&origin=https:%2F%2Fsteamloopback.host&for_edit=false
```
```json
{
    "success": 1,
    "event": {
        "gid": "3059610062024562341",
        "clan_steamid": "103582791457096143",
        "event_name": "VRChat 2021.2.1",
        "event_type": 13,
        "appid": 438100,
        "server_address": "",
        "server_password": "",
        "rtime32_start_time": 1620090360,
        "rtime32_end_time": 1620095401,
        "comment_count": 0,
        "creator_steamid": "76561197963479645",
        "last_update_steamid": "76561197963479645",
        "event_notes": "see announcement body",
        "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"599b739907146f0f8643797d167a52c5b5e89706.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
        "announcement_body": {
            "gid": "3059610062024562342",
            "clanid": "27574735",
            "posterid": "76561197963479645",
            "headline": "VRChat 2021.2.1",
            "posttime": 1620090372,
            "updatetime": 1620090372,
            "body": "We've just released VRChat 2021.2.1, build 1088!\n\nFor the full list and more details, please see our [url=https://docs.vrchat.com/docs/latest-release]full changelog[/url]. A short summary of the changes follows:\n\n[h2]Changes, Fixes, and Improvements[/h2]\n[list]\n[*] [b]Various performance improvements to internal systems![/b]\n[*] [b]Improved avatar loading speeds and reduced hitching[/b] on avatar load!\n[*] [b]We've made some improvements to the \"VRChat Launcher Installer\"-- namely, it works now![/b] It will run once after this update when you exit VRChat. This is normal and expected! Click \"OK\", and you'll be able to click \"Launch World\" from launch links once again!\n[*] [b]Lots of various fixes to avatar initialization![/b]\n[*] [i][b]Udon Node Graph[/b][/i] - [b]Major speed increases[/b], especially with groups and large graphs! We've also reduced the number of redundant/unnecessary compilations!\n[/list]\nCheck the full changelog for more details, including some known issues that might affect a small number of Avatar 3.0 setups that use the TrackingType param.\n\nIn addition, new SDKs are available for download! They're available (as always) [url=https://vrchat.com/home/download]on our site[/url]. [b][url=https://docs.vrchat.com/docs/updating-the-sdk]Ensure you follow the instructions in our documentation for upgrades[/url], or else you may lose your projects![/b]",
            "commentcount": 0,
            "tags": [
                "mod_reviewed",
                "ModAct_487997664_1620091005_0"
            ],
            "language": 0,
            "hidden": 0,
            "forum_topic_id": "3130542300089044311",
            "event_gid": "3059610062024562341",
            "voteupcount": 1251,
            "votedowncount": 124
        },
        "published": 1,
        "hidden": 0,
        "rtime32_visibility_start": 0,
        "rtime32_visibility_end": 0,
        "broadcaster_accountid": 0,
        "follower_count": 0,
        "ignore_count": 0,
        "forum_topic_id": "3130542300089044311",
        "rtime32_last_modified": 1628687307,
        "news_post_gid": "0",
        "rtime_mod_reviewed": 1620091006,
        "featured_app_tagid": 0,
        "referenced_appids": [],
        "build_id": 0,
        "build_branch": "",
        "votes_up": 1251,
        "votes_down": 124,
        "comment_type": "ForumTopic",
        "gidfeature": "1636418037459147048",
        "gidfeature2": "3130542300089044311",
        "clan_steamid_original": "103582791457096143"
    }
}
```