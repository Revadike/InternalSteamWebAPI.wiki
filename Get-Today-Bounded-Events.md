# GET /events/ajaxgettodayboundedevents

Returns the important events (game updates and announcements) around today for the given prioritized apps.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/events/ajaxgettodayboundedevents`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `count` | number | No | The number of items |
> | `strAppIDPriority` | string | No | JSON string of prioritized app lists, e.g. `{"prioritized_apps":[{"priority":0,"appids":[730,440,570]}]}` |
> | `filterToEventTypes` | string | No | Comma-separated numeric event types to include (empty for all) |
> | `l` | string | No | Language |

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
> | `skipped` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/events/ajaxgettodayboundedevents?count=5&l=english&strAppIDPriority=%7B%22prioritized_apps%22%3A%5B%7B%22priority%22%3A0%2C%22appids%22%3A%5B730%2C440%2C570%5D%7D%5D%7D&filterToEventTypes=
```
```json
{
    "success": 1,
    "events": [
        {
            "gid": "714540659097207473",
            "clan_steamid": "103582791430075519",
            "event_name": "Team Fortress 2 Update Released",
            "event_type": 12,
            "appid": 440,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1791830580,
            "rtime32_end_time": 1791835201,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_title_image\":[null,null],\"localized_capsule_image\":[null,null],\"bSaleEnabled\":false,\"sale_sections\":[],\"referenced_appids\":[]...}",
            "announcement_body": {
                "gid": "714540659097207474",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Team Fortress 2 Update Released",
                "posttime": 1791830635,
                "updatetime": 1791830635,
                "body": "An update to Team Fortress 2 has been released. The update will be applied automatically when you restart Team Fortress 2. The major changes include: ...",
                "commentcount": 160,
                "tags": [
                    "patchnotes",
                    "mod_reviewed",
                    "ModAct_487176015_1791833106_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069880290959691",
                "event_gid": "714540659097207473",
                "voteupcount": 1690,
                "votedowncount": 79,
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
            "forum_topic_id": "594069880290959691",
            "rtime32_last_modified": 1792150697,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791833106,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791410557,
            "votes_up": 1690,
            "votes_down": 79,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069880290959691",
            "clan_steamid_original": "103582791430075519"
        }
    ],
    "skipped": 0
}
```
