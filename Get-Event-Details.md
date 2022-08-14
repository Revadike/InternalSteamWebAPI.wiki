# GET /events/ajaxgeteventdetails

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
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
> | `uniqueid_list` | string | true | A comma delimited list of the event IDs to fetch |
> | `clanid_list` | string | true | The 32 bit IDs of the clans that that the events are in |
> | `lang_list` | string | false | TODO |
> | `origin` | string | false | TODO |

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
> | `events[].clan_steamid_original` | string | `TODO` |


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
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1645977600,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "76561199071349341",
            "last_update_steamid": "0",
            "event_notes": "See announcement Body",
            "jsondata": "{ read_more_link:https:\\/\\/steamdb.info\\/topsellers\\/2022W08\\/?utm_source=Steam&utm_medium=Steam&utm_campaign=SteamRSS, localized_subtitle: [ The top selling games on Steam by revenue for the Week ending 27 February 2022,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null], localized_summary: [ The top selling games on Steam by revenue for the Week ending 27 February 2022,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null], referenced_appids: [ 1245620, 1656350, 1656330, 1675200, 534380, 1091500 ] }",
            "announcement_body": {
                "gid": "3104673326993523477",
                "clanid": "4777282",
                "posterid": "76561199071349341",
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
                "voteupcount": 4,
                "votedowncount": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1645977600,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3182360420573215347",
            "rtime32_last_modified": 1646046980,
            "news_post_gid": "4246335832519501972",
            "rtime_mod_reviewed": 0,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 4,
            "votes_down": 0,
            "comment_type": "ForumTopic",
            "gidfeature": "2952629278017681387",
            "gidfeature2": "3182360420573215347",
            "clan_steamid_original": "103582791434298690"
        }
    ]
}
```