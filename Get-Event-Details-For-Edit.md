# GET /events/ajaxgeteventdetailsforedit/

Returns the event data of multiple partner events, including the data used for editing.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/events/ajaxgeteventdetailsforedit/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanid_list` | string | Yes | CSV of the 32-bit account IDs of the groups |
> | `uniqueid_list` | string | Yes | CSV of the 64-bit IDs of the events |
> | `lang_list` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `events[]` | array | The events |
> | `events[].gid` | string | The 64-bit ID of the event |
> | `events[].clan_steamid` | string | The 64-bit SteamID of the group |
> | `events[].event_name` | string | The name of the event |
> | `events[].event_type` | number | The numeric event type |
> | `events[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `events[].server_address` | string | The server address |
> | `events[].server_password` | string | The server password |
> | `events[].rtime32_start_time` | number | Unix timestamp when the event starts |
> | `events[].rtime32_end_time` | number | Unix timestamp when the event ends |
> | `events[].comment_count` | number | The number of comments |
> | `events[].creator_steamid` | string | The 64-bit SteamID of the creator |
> | `events[].last_update_steamid` | string | The 64-bit SteamID of the user who last updated the event |
> | `events[].event_notes` | string | Notes about the event |
> | `events[].jsondata` | string | JSON data associated with the event |
> | `events[].announcement_body` | object | The announcement body |
> | `events[].announcement_body.gid` | string | The 64-bit ID of the announcement |
> | `events[].announcement_body.clanid` | string | The 32-bit account ID of the group |
> | `events[].announcement_body.posterid` | string | The 64-bit SteamID of the poster |
> | `events[].announcement_body.headline` | string | The headline |
> | `events[].announcement_body.posttime` | number | Unix timestamp of the post |
> | `events[].announcement_body.updatetime` | number | Unix timestamp of the last update |
> | `events[].announcement_body.body` | string | The body text |
> | `events[].announcement_body.commentcount` | number | The number of comments |
> | `events[].announcement_body.tags[]` | array | The tags |
> | `events[].announcement_body.language` | number | Language |
> | `events[].announcement_body.hidden` | number | Whether the announcement is hidden |
> | `events[].announcement_body.forum_topic_id` | string | The forum topic ID |
> | `events[].announcement_body.event_gid` | string | The 64-bit ID of the event |
> | `events[].announcement_body.voteupcount` | number | The number of upvotes |
> | `events[].announcement_body.votedowncount` | number | The number of downvotes |
> | `events[].announcement_body.ban_check_result` | number | The result of the ban check |
> | `events[].announcement_body.banned` | number | Whether the announcement is banned |
> | `events[].published` | number | Whether the event is published |
> | `events[].hidden` | number | Whether the event is hidden |
> | `events[].rtime32_visibility_start` | number | Unix timestamp when the event becomes visible |
> | `events[].rtime32_visibility_end` | number | Unix timestamp when the event stops being visible |
> | `events[].broadcaster_accountid` | number | The account ID of the broadcaster |
> | `events[].follower_count` | number | The number of followers |
> | `events[].ignore_count` | number | The number of users ignoring the event |
> | `events[].forum_topic_id` | string | The forum topic ID |
> | `events[].rtime32_last_modified` | number | Unix timestamp of the last modification |
> | `events[].news_post_gid` | string | The 64-bit ID of the news post |
> | `events[].rtime_mod_reviewed` | number | Unix timestamp when moderation was reviewed |
> | `events[].featured_app_tagid` | number | The tag ID of the featured app |
> | `events[].referenced_appids[]` | array | Array of referenced Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `events[].build_id` | number | The build ID |
> | `events[].build_branch` | string | The build branch |
> | `events[].unlisted` | number | Whether the event is unlisted |
> | `events[].rtime_created` | number | Unix timestamp when the event was created |
> | `events[].votes_up` | number | The number of upvotes |
> | `events[].votes_down` | number | The number of downvotes |
> | `events[].comment_type` | string | The comment type |
> | `events[].gidfeature` | string | The feature ID |
> | `events[].gidfeature2` | string | The second feature ID |
> | `events[].clan_steamid_original` | string | The original 64-bit SteamID of the group |
> | `msg` | string | The error message |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message |

## Example
```
GET https://store.steampowered.com/events/ajaxgeteventdetailsforedit/?clanid_list=27574735&uniqueid_list=3059610062024562341&lang_list=english&origin=https:%2F%2Fsteamcommunity.com
```
```json
{
    "success": 1,
    "events": [
        {
            "gid": "3059610062024562341",
            "clan_steamid": "103582791457096143",
            "event_name": "VRChat 2021.2.1",
            "event_type": 13,
            "appid": 438100,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1620090360,
            "rtime32_end_time": 1620095401,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"599b739907146f0f8643797d167a52c5b5e89706.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "3059610062024562342",
                "clanid": "27574735",
                "posterid": "0",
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
                "voteupcount": 1410,
                "votedowncount": 135,
                "ban_check_result": 0,
                "banned": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3130542300089044311",
            "rtime32_last_modified": 1790262093,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1620091006,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 0,
            "votes_up": 1410,
            "votes_down": 135,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037459147048",
            "gidfeature2": "3130542300089044311",
            "clan_steamid_original": "103582791457096143"
        }
    ],
    "msg": ""
}
```
