# GET /events/ajaxgetbatchedpartnerevent/

Returns the full data for one or more partner events, looked up by event GID and/or announcement GID; at least one of `event_gids` or `announcement_gids` must be provided.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetbatchedpartnerevent/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `event_gids` | string | No | Comma-separated list of the 64-bit IDs of the events to fetch |
> | `announcement_gids` | string | No | Comma-separated list of the 64-bit IDs of the announcements to fetch |
> | `lang_list` | string | No | The language(s) used to localize the event content |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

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
> | `events[].announcement_body.ban_check_result` | number | The ban check result |
> | `events[].announcement_body.banned` | number | Whether the announcement is banned |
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
> | `events[].unlisted` | number | Whether the event is unlisted |
> | `events[].rtime_created` | number | Unix timestamp when the event was created |
> | `events[].votes_up` | number | The number of upvotes |
> | `events[].votes_down` | number | The number of downvotes |
> | `events[].comment_type` | string | The comment type |
> | `events[].gidfeature` | string | The feature ID |
> | `events[].gidfeature2` | string | The secondary feature ID |
> | `events[].clan_steamid_original` | string | The original 64-bit SteamID of the group |

## Example
```
GET https://store.steampowered.com/events/ajaxgetbatchedpartnerevent/?event_gids=714540659097207469&lang_list=english
```
```json
{
    "success": 1,
    "events": [
        {
            "gid": "714540659097207469",
            "clan_steamid": "103582791430075519",
            "event_name": "Operation Mooncrash War Paint Contest Results",
            "event_type": 28,
            "appid": 440,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1791408240,
            "rtime32_end_time": 1791411660,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_summary\":[\"The Operation Mooncrash War Paint Contest results are in! ...\"],\"localized_capsule_image\":[\"94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png\",null],\"bSaleEnabled\":false,\"referenced_appids\":[]}",
            "announcement_body": {
                "gid": "714540659097207470",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Operation Mooncrash War Paint Contest Results",
                "posttime": 1791408271,
                "updatetime": 1791408271,
                "body": "[img]{STEAM_CLAN_LOC_IMAGE}/554111/94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png[/img]\n(Image credit: Mac)\n\n[b]The Operation Mooncrash War Paint Contest results are in![/b] ...",
                "commentcount": 162,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487176015_1791410077_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069369071422348",
                "event_gid": "714540659097207469",
                "voteupcount": 2109,
                "votedowncount": 142,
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
            "forum_topic_id": "594069369071422348",
            "rtime32_last_modified": 1792150973,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791410078,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791407971,
            "votes_up": 2109,
            "votes_down": 142,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069369071422348",
            "clan_steamid_original": "103582791430075519"
        }
    ]
}
```
