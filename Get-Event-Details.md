# GET /events/ajaxgeteventdetails

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgeteventdetails`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `uniqueid_list` | string | Yes | A comma delimited list of the event IDs to fetch |
> | `clanid_list` | string | Yes | The 32-bit IDs of the clans that the events are in |
> | `lang_list` | string | No | A comma delimited list of languages |
> | `origin` | string | No | The origin URL |

## Response
> ### 200 OK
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
> | `events[].announcement_body.hidden` | number | Whether it is hidden |
> | `events[].announcement_body.forum_topic_id` | string | The forum topic ID |
> | `events[].announcement_body.event_gid` | string | The 64-bit ID of the event |
> | `events[].announcement_body.voteupcount` | number | The number of upvotes |
> | `events[].announcement_body.votedowncount` | number | The number of downvotes |
> | `events[].published` | number | Whether the event is published |
> | `events[].hidden` | number | Whether it is hidden |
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
> | `events[].votes_up` | number | The number of upvotes |
> | `events[].votes_down` | number | The number of downvotes |
> | `events[].comment_type` | string | The comment type |
> | `events[].gidfeature` | string | The feature ID |
> | `events[].gidfeature2` | string | The secondary feature ID |
> | `events[].clan_steamid_original` | string | The original 64-bit SteamID of the group |
> | `msg` | string | A message (empty when successful) |


## Example
```
GET https://store.steampowered.com/events/ajaxgeteventdetails?uniqueid_list=3104673326993523476&clanid_list=4777282
```
```json
{
    "success": 1,
    "events": [
        {
            "gid": "3104673326993523476",
            "clan_steamid": "103582791434298690",
            "event_name": "Steam Global Top Sellers for the Week ending 27 February 2022",
            "event_type": 28,
            "appid": 0,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1645977600,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "See announcement Body",
            "jsondata": "{ \"read_more_link\":\"https:\\/\\/steamdb.info\\/topsellers\\/2022W08\\/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS\", \"localized_subtitle\": [ \"The top selling games on Steam by revenue for the Week ending 27 February 2022\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null], \"localized_summary\": [ \"The top selling games on Steam by revenue for the Week ending 27 February 2022\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null], \"referenced_appids\": [ 1245620, 1656350, 1656330, 1675200, 534380, 1091500 ] }",
            "announcement_body": {
                "gid": "3104673326993523477",
                "clanid": "4777282",
                "posterid": "0",
                "headline": "Steam Global Top Sellers for the Week ending 27 February 2022",
                "posttime": 1645978269,
                "updatetime": 1645978269,
                "body": "[url=https://steamdb.info/topsellers/2022W08/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS][img]https://steamdb.info/topsellers/2022W08.png[/img][/url][olist][*][url=https://steamdb.info/sub/440409/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]ELDEN RING[/url][/*][*][url=https://steamdb.info/app/1245620/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]ELDEN RING[/url][/*][*][url=https://steamdb.info/sub/613951/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]ELDEN RING Deluxe Edition[/url][/*][*][url=https://steamdb.info/app/1656350/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Destiny 2: The Witch Queen Deluxe Edition[/url][/*][*][url=https://steamdb.info/app/1245620/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]ELDEN RING[/url][/*][*][url=https://steamdb.info/app/1656330/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Destiny 2: The Witch Queen[/url][/*][*][url=https://steamdb.info/app/1675200/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Steam Deck[/url][/*][*][url=https://steamdb.info/app/534380/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Dying Light 2 Stay Human[/url][/*][*][url=https://steamdb.info/sub/388899/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Total War: WARHAMMER III[/url][/*][*][url=https://steamdb.info/app/1091500/graphs/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]Cyberpunk 2077[/url][/*][/olist]\n[url=https://steamdb.info/topsellers/2022W08/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS]View more information and data on SteamDB[/url]",
                "commentcount": 0,
                "tags": [
                    "auto_rssfeed",
                    "audience_followers",
                    "curator",
                    "curator_public"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3182360420573215347",
                "event_gid": "3104673326993523476",
                "voteupcount": 9,
                "votedowncount": 0,
                "ban_check_result": 0,
                "banned": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1645977600,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3182360420573215347",
            "rtime32_last_modified": 1737432977,
            "news_post_gid": "4246335832519501972",
            "rtime_mod_reviewed": 0,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 0,
            "votes_up": 9,
            "votes_down": 0,
            "comment_type": "ForumTopic",
            "gidfeature": "2952629278017681387",
            "gidfeature2": "3182360420573215347",
            "clan_steamid_original": "103582791434298690"
        }
    ],
    "msg": ""
}
```