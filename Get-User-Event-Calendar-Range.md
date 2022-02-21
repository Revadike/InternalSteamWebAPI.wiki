# GET /events/ajaxgetusereventcalendarrange/

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetusereventcalendarrange/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `minTime` | number | `TODO` | `TODO` |
> | `maxTime` | number | `TODO` | `TODO` |
> | `ascending` | boolean | `TODO` | `TODO` |
> | `maxResults` | number | `TODO` | `TODO` |
> | `populateEvents` | number | `TODO` | `TODO` |
> | `appTypes` | string | `TODO` | `TODO` |
> | `eventTypes` | string | `TODO` | `TODO` |
> | `collectionID` | string | `TODO` | `TODO` |
> | `saleID` | number | `TODO` | `TODO` |
<!-- either collection id or sale id is required -->

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `forwardComplete` | boolean | `TODO` |
> | `documents[]` | array | `TODO` |
> | `documents[].clanid` | number | `TODO` |
> | `documents[].unique_id` | string | `TODO` |
> | `documents[].event_type` | number | `TODO` |
> | `documents[].appid` | number | `TODO` |
> | `documents[].start_time` | number | `TODO` |
> | `documents[].score` | number | `TODO` |
> | `apps[]` | array | `TODO` |
> | `apps[].source` | number | `TODO` |
> | `apps[].appid` | number | `TODO` |
> | `clans[]` | array | `TODO` |
> | `clans[].source` | number | `TODO` |
> | `clans[].clanid` | number | `TODO` |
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
> | `events[].video_preview_type` | string | `TODO` |
> | `events[].video_preview_id` | string | `TODO` |
> | `events[].clan_steamid_original` | string | `TODO` |
> | `metadatainfo` | object | `TODO` |
> | `metadatainfo.clanid` | number | `TODO` |
> | `metadatainfo.clan_event_gid` | string | `TODO` |


## Example
```
GET https://store.steampowered.com/events/ajaxgetusereventcalendarrange/?minTime=1627680302&maxTime=0&ascending=true&maxResults=250&populateEvents=15&appTypes=library,wishlist,following,recommended,steam,curator,featured&eventTypes=28,9,27,22,23,24,35,25,26,11,12,13,14,10,29,16,15,32,20,21,31,34&collectionID=featured
```
```json
{
    "success": 1,
    "forwardComplete": false,
    "documents": [
        {
            "clanid": 38458038,
            "unique_id": "2963916814347783256",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627680649,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679413043642035",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627682156,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679413043717469",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627684194,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679413043792934",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627685931,
            "score": 28
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679413043818094",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627686533,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684876430616",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627689669,
            "score": 35
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684876606578",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627693388,
            "score": 29
        },
        {
            "clanid": 8729288,
            "unique_id": "2985308912578879663",
            "event_type": 14,
            "appid": 346110,
            "start_time": 1627696620,
            "score": 83
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086181843807",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627718523,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182121010",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627724823,
            "score": 25
        },
        {
            "clanid": 11995236,
            "unique_id": "2998819078289133651",
            "event_type": 28,
            "appid": 436150,
            "start_time": 1627726020,
            "score": 75
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182347739",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627730561,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586648154888",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627731012,
            "score": 26
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586648205192",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627731939,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182423328",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627732222,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684878265887",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627733319,
            "score": 30
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586648280640",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627733759,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684878366395",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627735550,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586648431508",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627737490,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684878441823",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627737679,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182700442",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627738787,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182725649",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627739388,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182750857",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627740011,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182902016",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627743611,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182927233",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627743993,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586648733258",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627744698,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086182977635",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627745411,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183053233",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627747211,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183103633",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627748461,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183128846",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627748976,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183128858",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627749011,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183204473",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627750811,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183254877",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627751727,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684879045008",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627752150,
            "score": 28
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183305286",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627753019,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684879145537",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627754387,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183355692",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627754434,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183481673",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627757238,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183506886",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627758011,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684879321530",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627758507,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183557282",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627759376,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586649386859",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627760418,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183632866",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627761117,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183683261",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627761976,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183708484",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627762582,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183708470",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627762786,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183809280",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627765245,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183809268",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627765354,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183884886",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627767422,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183935283",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627768233,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086183960489",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627768954,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086184036077",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627770611,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586649814307",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627770625,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086184086491",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627771740,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086184111699",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627772249,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086184212479",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627775208,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086185472048",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627804807,
            "score": 25
        },
        {
            "clanid": 11995236,
            "unique_id": "2998819078289138339",
            "event_type": 28,
            "appid": 436150,
            "start_time": 1627812480,
            "score": 74
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086185824728",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627813326,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186101826",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627819986,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684881910333",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627820185,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186127064",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627820411,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186253039",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627823665,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586652051595",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627824019,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684882061159",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627824245,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186353821",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627826411,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186504989",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627829608,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684882413000",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627832414,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186656161",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627833302,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586653948640",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627833600,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186656251",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627833611,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186731973",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627835411,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186807576",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627836993,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684882614129",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627837005,
            "score": 37
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186807596",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627837211,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586652755526",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627840559,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186958778",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627840833,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186983998",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627840963,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086186983985",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627841209,
            "score": 25
        },
        {
            "clanid": 40322007,
            "unique_id": "2959413486559574014",
            "event_type": 32,
            "appid": 1134570,
            "start_time": 1627841280,
            "score": 83
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187009215",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627841755,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684882840348",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627842399,
            "score": 29
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586652881267",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627843812,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187110016",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627844205,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187110004",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627844207,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187110031",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627844411,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684882965986",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627845956,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187185626",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627846261,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586652981845",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627846441,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187210833",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627846692,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586653032146",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627847252,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187261244",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627848011,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187261230",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627848012,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187311656",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627848897,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187336870",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627849333,
            "score": 27
        },
        {
            "clanid": 30897473,
            "unique_id": "2959413214726868023",
            "event_type": 28,
            "appid": 594650,
            "start_time": 1627851600,
            "score": 83
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187412462",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627851611,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187462866",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627852485,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187488078",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627853281,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586653333852",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627854513,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187563677",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627855095,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586653384150",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627855943,
            "score": 27
        },
        {
            "clanid": 5193306,
            "unique_id": "3003323582935540764",
            "event_type": 28,
            "appid": 238960,
            "start_time": 1627857720,
            "score": 80
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187689663",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627858074,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187765261",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627859994,
            "score": 25
        },
        {
            "clanid": 4419325,
            "unique_id": "2967294514067141866",
            "event_type": 28,
            "appid": 227300,
            "start_time": 1627860600,
            "score": 83
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586653635528",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627861960,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187916434",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627863345,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086187941645",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627864329,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086188042473",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627866553,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655534495",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627870685,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655584848",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627872244,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655610052",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627873200,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655610066",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627873200,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655610081",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627873980,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655685621",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627875000,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655786838",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627877160,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586655889327",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627879680,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586654490172",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627882129,
            "score": 26
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656040526",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627883520,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656191592",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627886700,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086188924175",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627887614,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086188924165",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627887619,
            "score": 25
        },
        {
            "clanid": 40773983,
            "unique_id": "2986435084325769051",
            "event_type": 28,
            "appid": 1248130,
            "start_time": 1627888080,
            "score": 86
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656267122",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627888500,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656468489",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627893120,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189150909",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627893170,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189226496",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627894582,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656518869",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627894620,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189352470",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627897801,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189629579",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627904578,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684885429206",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627904784,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189654787",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627904865,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586655445462",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627905287,
            "score": 26
        },
        {
            "clanid": 11995236,
            "unique_id": "2998819983301807518",
            "event_type": 28,
            "appid": 436150,
            "start_time": 1627906080,
            "score": 75
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586656997126",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627906320,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189730378",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627906730,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684885529747",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627907031,
            "score": 26
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586655520900",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627907136,
            "score": 26
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586655596351",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627908815,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586657173877",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627910100,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189881554",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627910242,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586655722098",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627911782,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086189982360",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627912811,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586657299725",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627913280,
            "score": 25
        },
        {
            "clanid": 10028503,
            "unique_id": "2978553513133848564",
            "event_type": 28,
            "appid": 386360,
            "start_time": 1627913520,
            "score": 82
        },
        {
            "clanid": 38458019,
            "unique_id": "5511827138717818083",
            "event_type": 28,
            "appid": 1367590,
            "start_time": 1627914240,
            "score": 49
        },
        {
            "clanid": 4649813,
            "unique_id": "2967294785910555107",
            "event_type": 28,
            "appid": 236390,
            "start_time": 1627914540,
            "score": 79
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190133549",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627916411,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684885931882",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627916778,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190158763",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627916909,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684885957046",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917133,
            "score": 27
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684885957024",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917169,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684878843905",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917253,
            "score": 28
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190183982",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917703,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586655973662",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917812,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190183967",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627917860,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190234399",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627918904,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190234381",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627919127,
            "score": 25
        },
        {
            "clanid": 8328525,
            "unique_id": "2992064312017913679",
            "event_type": 35,
            "appid": 359550,
            "start_time": 1627920000,
            "score": 83
        },
        {
            "clanid": 40697820,
            "unique_id": "2960539386469106334",
            "event_type": 28,
            "appid": 1517290,
            "start_time": 1627920600,
            "score": 85
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656174845",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627922381,
            "score": 25
        },
        {
            "clanid": 38075595,
            "unique_id": "2959413486565376964",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627922404,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684886208329",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627923171,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190436002",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627923611,
            "score": 25
        },
        {
            "clanid": 32941731,
            "unique_id": "3003320140207634500",
            "event_type": 20,
            "appid": 0,
            "start_time": 1627923720,
            "score": 28
        },
        {
            "clanid": 2799889,
            "unique_id": "2962790914435578146",
            "event_type": 20,
            "appid": 107410,
            "start_time": 1627923960,
            "score": 83
        },
        {
            "clanid": 3693985,
            "unique_id": "2979678779862319856",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627925500,
            "score": 25
        },
        {
            "clanid": 34012997,
            "unique_id": "2998819983302580037",
            "event_type": 28,
            "appid": 686810,
            "start_time": 1627925700,
            "score": 84
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190536805",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627926461,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190587209",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627927233,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684886384247",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627927628,
            "score": 28
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656552058",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627927803,
            "score": 26
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656426299",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627928508,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190662807",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627929078,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656501750",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627930287,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684886560161",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627931516,
            "score": 35
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190763582",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627931649,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656577218",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627932312,
            "score": 25
        },
        {
            "clanid": 38098458,
            "unique_id": "2983057384606989277",
            "event_type": 28,
            "appid": 1172470,
            "start_time": 1627932600,
            "score": 86
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190839175",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627933304,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684886685809",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627934209,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086190889578",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627934482,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656677804",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627934530,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656778399",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627935297,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656778383",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627937221,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191015560",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627937673,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586656853838",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627938965,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191091153",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627939124,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191091165",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627939649,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191141568",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627940519,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191166855",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627941345,
            "score": 25
        },
        {
            "clanid": 5193306,
            "unique_id": "3003323582939111160",
            "event_type": 28,
            "appid": 238960,
            "start_time": 1627943100,
            "score": 82
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586657080092",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627944160,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "4982651095254030113",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627944527,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191318036",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627944824,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191368437",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627946110,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684887289036",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627949070,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191519604",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627949638,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684887414708",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627951850,
            "score": 25
        },
        {
            "clanid": 38098458,
            "unique_id": "2983057384607196369",
            "event_type": 28,
            "appid": 1172470,
            "start_time": 1627952460,
            "score": 85
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191670779",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627953378,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191796768",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627956154,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086191796754",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627956171,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659264289",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627960380,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659339924",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627962000,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659415572",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627963920,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659491168",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627965600,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659516866",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627966680,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659542178",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627966800,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659642873",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627969380,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659793918",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627972920,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659844263",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627974000,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586659894618",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627975320,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086192703672",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627977909,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086192728876",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627978644,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586660020464",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627978680,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586660171536",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627981194,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586660675684",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627981194,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086192880039",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627982398,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586660247851",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627983540,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086192980828",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627984814,
            "score": 26
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086192980814",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627984821,
            "score": 26
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684886535017",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627985413,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193056413",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627986627,
            "score": 25
        },
        {
            "clanid": 4419325,
            "unique_id": "2967294785913582829",
            "event_type": 28,
            "appid": 227300,
            "start_time": 1627986900,
            "score": 84
        },
        {
            "clanid": 3693985,
            "unique_id": "5657062517978840153",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627987203,
            "score": 27
        },
        {
            "clanid": 38349861,
            "unique_id": "2983057384609440368",
            "event_type": 28,
            "appid": 1286830,
            "start_time": 1627988100,
            "score": 83
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193132003",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627988325,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684888998145",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627990148,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193257981",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627991105,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193308381",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627992491,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193308395",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627992557,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684889123798",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627993038,
            "score": 28
        },
        {
            "clanid": 38075595,
            "unique_id": "2959413486566206913",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627993094,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193358790",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627993492,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2958287586660700878",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627995000,
            "score": 25
        },
        {
            "clanid": 35665919,
            "unique_id": "2975176085261555408",
            "event_type": 28,
            "appid": 1124300,
            "start_time": 1627995600,
            "score": 83
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193560358",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627998245,
            "score": 25
        },
        {
            "clanid": 38913745,
            "unique_id": "2952658449198108083",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627999200,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193585567",
            "event_type": 28,
            "appid": 0,
            "start_time": 1627999211,
            "score": 25
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586659468439",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628001357,
            "score": 27
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193736738",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628002726,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193736751",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628002811,
            "score": 25
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193761959",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628003569,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684889626458",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628004878,
            "score": 27
        },
        {
            "clanid": 38666666,
            "unique_id": "2958287586659644487",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628005227,
            "score": 26
        },
        {
            "clanid": 38075595,
            "unique_id": "2959413486566508698",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628005247,
            "score": 25
        },
        {
            "clanid": 3693985,
            "unique_id": "2979679684889676726",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628006015,
            "score": 37
        },
        {
            "clanid": 38458038,
            "unique_id": "2963917086193887951",
            "event_type": 28,
            "appid": 0,
            "start_time": 1628006110,
            "score": 25
        }
    ],
    "apps": [
        {
            "source": 97,
            "appid": 346110
        },
        {
            "source": 97,
            "appid": 436150
        },
        {
            "source": 98,
            "wishlist_added": 1618499164,
            "appid": 1134570
        },
        {
            "source": 97,
            "playtime": 611,
            "last_played": 1541820677,
            "playtime_2weeks": 0,
            "appid": 594650
        },
        {
            "source": 97,
            "playtime": 3,
            "last_played": 1561500067,
            "playtime_2weeks": 0,
            "appid": 238960
        },
        {
            "source": 97,
            "appid": 227300
        },
        {
            "source": 98,
            "wishlist_added": 1629559463,
            "appid": 1248130
        },
        {
            "source": 97,
            "appid": 386360
        },
        {
            "source": 96,
            "appid": 1367590
        },
        {
            "source": 97,
            "playtime": 8,
            "last_played": 1561500062,
            "playtime_2weeks": 0,
            "appid": 236390
        },
        {
            "source": 97,
            "appid": 359550
        },
        {
            "source": 98,
            "wishlist_added": 1623253745,
            "appid": 1517290
        },
        {
            "source": 97,
            "appid": 107410
        },
        {
            "source": 97,
            "playtime": 178,
            "last_played": 1563585954,
            "playtime_2weeks": 0,
            "appid": 686810
        },
        {
            "source": 97,
            "playtime": 294,
            "last_played": 1620757826,
            "playtime_2weeks": 0,
            "appid": 1172470
        },
        {
            "source": 97,
            "appid": 1286830
        },
        {
            "source": 97,
            "appid": 1124300
        }
    ],
    "clans": [
        {
            "source": 32,
            "clanid": 38458038
        },
        {
            "source": 32,
            "clanid": 3693985
        },
        {
            "source": 32,
            "clanid": 38666666
        },
        {
            "source": 32,
            "clanid": 38913745
        },
        {
            "source": 32,
            "clanid": 38075595
        },
        {
            "source": 64,
            "clanid": 32941731
        }
    ],
    "events": [
        {
            "gid": "2985308912578879663",
            "clan_steamid": "103582791438250696",
            "event_name": "Community Crunch 278: Introducing Dinopithecus, Beginner Server Wipe, and More!",
            "event_type": 14,
            "appid": 346110,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627696620,
            "rtime32_end_time": 1627700401,
            "comment_count": 0,
            "creator_steamid": "76561198040014230",
            "last_update_steamid": "76561198196013089",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"The latest updates from the Studio Wildcard team.\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"c61a7e7539fb21defca68c5ada880e79319fddad.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"8331a10936b829e48da35387c4e03804e81ce591.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[\"f66b0292c6b4700166cebe11276920adcc21eefa.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"library_spotlight\":true,\"library_spotlight_text\":false}",
            "announcement_body": {
                "gid": "2985308912578879664",
                "clanid": "8729288",
                "posterid": "76561198040014230",
                "headline": "Community Crunch 278: Introducing Dinopithecus, Beginner Server Wipe, and More!",
                "posttime": 1627696633,
                "updatetime": 1627696633,
                "body": "Final voting for the second creature to be added to Lost Island has concluded.  A few weeks ago, we created a forum where you could submit your ideas for creatures that will be added to Lost Island. From there, we narrowed it down to the top 10 up-voted submissions.  Over 15,000 votes were submitted for the next Lost Island creature and only 1% difference separating the Dinopithecus and the Carcharodontosaurus! Talk about a close finish ​​​​​​​😅\n\nWith one unannounced creature coming to Lost Island, what do you think it could be?\n\n[img]{STEAM_CLAN_IMAGE}/8729288/b8670a08fd29fe6e44770ab2c26f9fe9d7b38ded.jpg[/img]\n[url=https://survivetheark.com/wallpaper/ARL_LostIsland_Dinopithicus_Concept.png]Download in full resolution[/url]\n\n[img]{STEAM_CLAN_IMAGE}/8729288/6a580ff387a3398d64385dd59135f68e410af65d.png[/img]\n[img]{STEAM_CLAN_IMAGE}/8729288/5ddb2a14534fe7f4b8dacaec3bdc773797fccab6.jpg[/img]\n[url=https://survivetheark.com/wallpaper/Dossier_Dinopithecus.jpg]Download in full resolution[/url]\n\n[img]{STEAM_CLAN_IMAGE}/8729288/6030b873c18c32a4466d131a1dc8ba2ef778eb7a.png[/img]\nI believe Dinopithecus has been changed by ARK life. This species is definitely larger than any I remember from the fossil record. And these oversized baboons show a more pack-oriented behavior than I would've expected in their kind. Whole troops will organize around an alpha, and fall apart if that alpha is slain.\n\nThough they seem to prefer a diet of fruit supplemented with the occasional bit of meat, Dinopitheci are opportunistic and will eat just about anything. They’re also excellent climbers -- I’ve seen them scramble up sheer cliff faces and leap between trees to scavenge food for their troop.\n\nDinopitheci will bare sharp teeth and toss well-aimed handfuls of their own excrement when provoked. Their feces is what really sets this species apart -- they’ve managed to weaponize a parasite in it that disables TEK! I feel like that parasite deserves its own dossier.\n \n[img]{STEAM_CLAN_IMAGE}/8729288/96fd2d846640f4b76e7df293686ef909d6c71588.png[/img]\nIf you can manage to tame enough Dinopitheci , you’ll soon find yourself with a small troop at your disposal. Your mini-troop will organize around the strongest of your tames, their new alpha that can then direct them at a target with a shrieked battle-cry.\n\nNo need to saddle your tamed Dinopithecus to ride it -- it will make one for you using its own tail. Just hold on tight, and it will take you straight up walls and across ziplines.\n\nIn battle, your Dinopithecus will fling fecal projectiles, grenades, or a combination that I like to call EBM, for Explosive Bowel Movement.\n\n[img]{STEAM_CLAN_IMAGE}/8729288/7ada20d38a3b173c240ad81ea0faedd084ab558b.png[/img]\nAmargasaurus is also making its grand appearance on Lost Island!\n\nFor more information on Amargasaurus, be sure to [url=https://survivetheark.com/index.php?/articles.html/community-crunch-274-introducing-lost-island-amargasaurus-and-more-r1784/]check out the dossier in an earlier Community Crunch[/url]!\n\n[img]{STEAM_CLAN_IMAGE}/8729288/eba21493d210f9c27a97b09a3b9f10d207136ac7.jpg[/img]\n[url=https://survivetheark.com/wallpaper/ARK_LostIsland_Promo_Amargasaurus_2560x1440.jpg]Download in full resolution\n[/url]\n[img]{STEAM_CLAN_IMAGE}/8729288/b10d691310e3448a01bfe3b9828e9ed306f328ba.png[/img]\n[img]{STEAM_CLAN_IMAGE}/8729288/167651ae0a389ebbd8790225d1ae2051cc6eeed9.jpg[/img]\n\nBeginner servers will be wiped clean on all platforms on [b]Aug 6th 1PM Pacific[/b].\n\nBeginner servers are wiped periodically to help provide a fresh beginner experience for new players. Join by searching \"Beginner\" in the server browser!\n\n[img]{STEAM_CLAN_IMAGE}/8729288/13a14ffb2d2690ed2e160b56012edb779103940c.png[/img]\n[img]{STEAM_CLAN_IMAGE}/8729288/f6e9ee5534951c50bcac91ddb93ca17e06503f9e.jpg[/img]\n\nARK is on sale up to 75% off on Steam!  A perfect time to start your quest for ultimate survival!\n[url=https://store.steampowered.com/sale/arkultimate]ARK on Steam[/url]\n\n[img]{STEAM_CLAN_IMAGE}/8729288/8e51f795e1bf41c4c6b251f64490b92d626be1b8.png[/img]\n[img]{STEAM_CLAN_IMAGE}/8729288/be8af67db3c63d05cfa58a77e3ef37a1966f2671.jpg[/img]\n\nAn ARK: EVOLUTION EVENT is active on all platforms from now through August 2nd, with the following EVO perks on all Official Servers:\n\n[list]\n[*]  2X Breeding (mating interval, egg hatch speed, imprint, and maturation)\n[*]  2X Taming\n[*]  2X Harvesting\n[*]  2X XP\n[/list]\n\n[img]{STEAM_CLAN_IMAGE}/8729288/fda81d10ad207588683a3fb23db8194e258daa65.png[/img]\n[img]{STEAM_CLAN_IMAGE}/8729288/29ceeb00d79ba1e9c6d9e820f14f1e0dc388aec1.png[/img]\n\n[b]Creator: Captain Fatdog[/b]\nYou can make your life a lot easier with this simple fish basket build by Captain Fatdog.\nhttps://www.youtube.com/watch?v=VvlC8XaOOww\n\n[b]Creator: Zany Zebra[/b]\nHere is another take on '100 days in ARK' but this time in Abberration.  Does Zany Zebra have what it takes?\nhttps://www.youtube.com/watch?v=EqF34RpLg0A\n\n[img]{STEAM_CLAN_IMAGE}/8729288/a4a694d355897308d82ca4b9a2ad21dc36180aa7.png[/img]\nBioKiller72 - Scanner 20200916\n[img]{STEAM_CLAN_IMAGE}/8729288/9780d32d6728a73107b75f3bcff791c93738261b.jpg[/img]\n\nFrost-Strike - ARK Raptor\n[img]{STEAM_CLAN_IMAGE}/8729288/d5c491145d2e44bf194f8759565a4676a35c4e35.jpg[/img]\n\nSterva-666 - Otter\n[img]{STEAM_CLAN_IMAGE}/8729288/335f1dcabaa6e3e900e1199ec12a56773f0a197c.jpg[/img]\n\n@Emily_Art- Fan skeletal anatomy concept of Ferox\n[img]{STEAM_CLAN_IMAGE}/8729288/0dc2f592c1b0c09846599d916e789472034c2363.jpg[/img]\n\n@TekARK3 - The Last Frontier\n[img]{STEAM_CLAN_IMAGE}/8729288/d98d329844177d9f1a76c3b3c07498a0c58852b3.jpg[/img]\n\n@ChimeraGirl_ -  Kevin, our beloved\n[img]{STEAM_CLAN_IMAGE}/8729288/e6236248df6cb42703ab425c3170499655bc44b1.jpg[/img]\n\n[img]{STEAM_CLAN_IMAGE}/8729288/3f3b4963002ba3a9216004b4d469c80d8013e0fb.png[/img]\n\n@ThePilgrimz\n[img]{STEAM_CLAN_IMAGE}/8729288/996e13fe8521fab75a6be1817f7aa0c334dd97bc.jpg[/img]\n\n@OnFire944\n[img]{STEAM_CLAN_IMAGE}/8729288/6c89b5ae6c082a6fc7f81f9841e311f7386a430e.jpg[/img]\n\n@XxStevieLad87xX\n[img]{STEAM_CLAN_IMAGE}/8729288/a045c5ab189c14c64016458f1f0a55026c371ab6.jpg[/img]\n\nbear hunter\n[img]{STEAM_CLAN_IMAGE}/8729288/e7a4b78e230d1a5dc07acf4160c9a89303eb389c.jpg[/img]\n\nSee you next week!\nStudio Wildcard\n\nTwitter: twitter.com/survivetheark\nDiscord: discord.com/invite/playark\nReddit: reddit.com/r/playark\nInstagram: instagram.com/survivetheark\nTwitch: twitch.tv/survivetheark\nSteam: steamcommunity.com/app/346110\nYoutube: youtube.com/survivetheark\nFacebook: facebook.com/survivetheark",
                "commentcount": 153,
                "tags": [
                    "mod_reviewed",
                    "ModAct_879168882_1627696705_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3059618578270939833",
                "event_gid": "2985308912578879663",
                "voteupcount": 2858,
                "votedowncount": 69
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3059618578270939833",
            "rtime32_last_modified": 1630107892,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627696705,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 2858,
            "votes_down": 69,
            "comment_type": "ForumTopic",
            "gidfeature": "1633040337744960682",
            "gidfeature2": "3059618578270939833",
            "video_preview_type": "youtube",
            "video_preview_id": "VvlC8XaOOww",
            "clan_steamid_original": "103582791438250696"
        },
        {
            "gid": "2998819078289133651",
            "clan_steamid": "103582791441516644",
            "event_name": "Weekend Specials - Black Piggy",
            "event_type": 28,
            "appid": 436150,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627726020,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "76561198967926364",
            "last_update_steamid": "76561198967926364",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"8a42a8d0bb85623539a2fb987b412478aac70bed.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"valve_access_log\":[]}",
            "announcement_body": {
                "gid": "2998819078289133652",
                "clanid": "11995236",
                "posterid": "76561198967926364",
                "headline": "Weekend Specials - Black Piggy",
                "posttime": 1627726036,
                "updatetime": 1627726036,
                "body": "[img]{STEAM_CLAN_IMAGE}/11995236/8a42a8d0bb85623539a2fb987b412478aac70bed.png[/img]\n\nGimme, gimme, gimme a piggy that's bigger!🎵 Get ready to hum this honky-tonk tune because the 🐽🖤Black Piggy🖤🐽 is back to TRIPLE your savings! Be sure to not miss out on this little cutie this weekend!🔨🐖🤑\n\nThe Governor of Poker 3 Team\n",
                "commentcount": 1,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487997664_1627726716_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3050611379009051158",
                "event_gid": "2998819078289133651",
                "voteupcount": 8,
                "votedowncount": 7
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1627726020,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3050611379009051158",
            "rtime32_last_modified": 1629971401,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627726717,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 8,
            "votes_down": 7,
            "comment_type": "ForumTopic",
            "gidfeature": "1633040337744878600",
            "gidfeature2": "3050611379009051158",
            "clan_steamid_original": "103582791441516644"
        },
        {
            "gid": "2998819078289138339",
            "clan_steamid": "103582791441516644",
            "event_name": "Weekend Specials - 1,000 Chips Friend Gift",
            "event_type": 28,
            "appid": 436150,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627812480,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "76561198967926364",
            "last_update_steamid": "76561198967926364",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"11b24f3893e93aeb091fc55ca7f791c1d70b2e0d.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"valve_access_log\":[]}",
            "announcement_body": {
                "gid": "2998819078289138340",
                "clanid": "11995236",
                "posterid": "76561198967926364",
                "headline": "Weekend Specials - 1,000 Chips Friend Gift",
                "posttime": 1627812509,
                "updatetime": 1627812509,
                "body": "[img]{STEAM_CLAN_IMAGE}/11995236/11b24f3893e93aeb091fc55ca7f791c1d70b2e0d.png[/img]\n\nRoses are red, violets are blue… but the upgraded 1,000 chips Friend Gift is all for you!🎁 Go send it to all your poker mates for the whole weekend and ask them return the favor! 😉💰💵\n\n The Governor of Poker 3 Team",
                "commentcount": 1,
                "tags": [
                    "mod_reviewed",
                    "ModAct_486888070_1627812984_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3050611379012716351",
                "event_gid": "2998819078289138339",
                "voteupcount": 6,
                "votedowncount": 6
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1627812480,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3050611379012716351",
            "rtime32_last_modified": 1629971399,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627812984,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 6,
            "votes_down": 6,
            "comment_type": "ForumTopic",
            "gidfeature": "1633040337744878600",
            "gidfeature2": "3050611379012716351",
            "clan_steamid_original": "103582791441516644"
        },
        {
            "gid": "2959413486559574014",
            "clan_steamid": "103582791469843415",
            "event_name": "Take A Look at Podium Pass Series 1",
            "event_type": 32,
            "appid": 1134570,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627841280,
            "rtime32_end_time": 1631098800,
            "comment_count": 0,
            "creator_steamid": "76561198256199192",
            "last_update_steamid": "76561198256199192",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"Show off your best look on track!\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"4368bd87d7faf07a705f6c76b6d5f30fd8ebc1a9.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2959413486559574015",
                "clanid": "40322007",
                "posterid": "76561198256199192",
                "headline": "Take A Look at Podium Pass Series 1",
                "posttime": 1627841268,
                "updatetime": 1627841268,
                "body": "Show off your best look on track right before you beat your rivals to the chequered flag with F1® 2021’s Podium Pass. Earn XP as you play, and progress through 30 free tiers to earn cool customisation items to jazz up your avatar, team and car. Unlock liveries, helmets, gloves, and, brand-new to F1® 2021, victory radio calls. If you want to level up your look even further, you can purchase the VIP tier with PitCoin, our in-game premium currency, which will award extra items as you progress through the 30 tiers.\n\n[u]Challenges and XP[/u]\n\nAll you need to do to earn XP is play F1® 2021! However you play, you’ll increase your XP and work through the tiers. If you want to get even more XP, completing the Podium Pass challenges will boost your total. \n\nEach Podium Pass Series is eight weeks long, so there’s plenty of time to progress through the 30 free and VIP tiers. Don’t forget your XP and tier progress will be reset at the beginning of each Series so don’t leave it to the last minute.\n\nHere are some of our favourite items from Series 1:\n\nDrive by your rivals in a flash with the ‘Lightning Stripe’ livery, which you can unlock in the free tiers. Here, we’ve paired it with the ‘Shock’ helmet, and the ‘Contours’ suit and gloves, both available in the Item Shop. Astonishing set, we think you’ll agree.\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article1.jpg[/img]\n\n\nKeep your cool on track with ‘Frostfire’ from the Item Shop. We’ve twinned this ice-cold livery with ‘Disruption’, a helmet available in the VIP tier, and the ‘Ceres’ suit and gloves, both found in Podium Pass Series 1’s Item Shop.\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article2.jpg[/img]\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article3.jpg[/img]\n\n\nBlast off into space by equipping the ‘Intergalactic’ set, featuring livery, suit, helmet, and gloves. You too can reach for the stars by unlocking this galactic set in the VIP tiers.\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article4.jpg[/img]\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article5.jpg[/img]\n\n\nFind the awesome ‘Colour Code’ livery in the Item Shop. In our screenshots here, we’ve selected it with the ‘Vapor’ helmet, which you can also check out in the Item Shop, as well as the incredible ‘Scanline’ suit and gloves, available in the free tiers.\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article6.jpg[/img]\n\n[img]https://media.contentapi.ea.com/content/dam/ea/f1/f1-2021/news/images/2021/07/f1-2021-podium-pass-article7.jpg[/img]\n\n\nBrand-new to F1® 2021 are victory radio calls, and with these you can take the chequered flag in style. Some of our favourite calls from Series 1 are the now-infamous “not bad for a number two driver”, “shoeys all round!” and “anyone want to go again?”, all available for you to grab in the Item Shop.\n\nYou’ve got until September, 8 to get through as many tiers as you can and show off your rewards on track.\n\nFor more F1® 2021 news, make sure you’ve bookmarked the [url=https://www.ea.com/games/f1/f1-2021]Formula 1 game website[/url] and are following our social channels on [url=https://www.instagram.com/formula1game/]Instagram[/url], [url=https://twitter.com/Formula1game]Twitter[/url], [url=https://www.youtube.com/user/formula1game]YouTube[/url] and [url=https://www.facebook.com/formula1game]Facebook[/url].\n",
                "commentcount": 55,
                "tags": [
                    "mod_reviewed",
                    "ModAct_969847436_1627844611_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3053989078740790844",
                "event_gid": "2959413486559574014",
                "voteupcount": 262,
                "votedowncount": 36
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3053989078740790844",
            "rtime32_last_modified": 1630102084,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627844611,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 262,
            "votes_down": 36,
            "comment_type": "ForumTopic",
            "gidfeature": "4931980436564972568",
            "gidfeature2": "3053989078740790844",
            "clan_steamid_original": "103582791469843415"
        },
        {
            "gid": "2959413214726868023",
            "clan_steamid": "103582791460418881",
            "event_name": "Update: PC Servers now Live // Update 1.6.0.2 Maintenance",
            "event_type": 28,
            "appid": 594650,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627851600,
            "rtime32_end_time": 1627851600,
            "comment_count": 0,
            "creator_steamid": "76561199118642523",
            "last_update_steamid": "76561199118642523",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"81405592b2deb2f640298eb1e27277fc51000243.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"5856ab5f29bec5be012e5c608d84578542f5746f.png\",null,null,null,null,null,null,null,\"9a538c06317837dd64b2121fa030508ae45a2439.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2959413214726868024",
                "clanid": "30897473",
                "posterid": "76561199118642523",
                "headline": "Update: PC Servers now Live // Update 1.6.0.2 Maintenance",
                "posttime": 1627851648,
                "updatetime": 1627926278,
                "body": "[img]{STEAM_CLAN_IMAGE}/30897473/5856ab5f29bec5be012e5c608d84578542f5746f.png[/img]\n\n[b]02/08/2021 11:13 AM CEST Update[/b]\n\nHunters,\n\nThe PC servers are back online.\n\nPatch notes can be found here: https://store.steampowered.com/news/app/594650/view/2959413486554957583\n\n~Thank you for your patience, and Happy Hunting!\n\n~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~\n\nHunters, \n\nWe will be bringing down PC Live servers Tomorrow, August 2nd @ 10:00 AM CEST to release some bug fixes with Update 1.6.0.2\n\nIf you are playing at this time, please make sure to extract to save your Hunter and match progression.\n\nEstimated Downtime is ~2 Hours. \n\nWe'll update this post once the servers are back online.\n\nThanks\n~The Hunt Team",
                "commentcount": 63,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627853756_0",
                    "ModAct_879218070_1627880503_4",
                    "ModAct_848946987_1627928470_4"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3056240878557001756",
                "event_gid": "2959413214726868023",
                "voteupcount": 479,
                "votedowncount": 25
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1627851600,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3056240878557001756",
            "rtime32_last_modified": 1630088562,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627928470,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 479,
            "votes_down": 25,
            "comment_type": "ForumTopic",
            "gidfeature": "1634166237645659210",
            "gidfeature2": "3056240878557001756",
            "clan_steamid_original": "103582791460418881"
        },
        {
            "gid": "3003323582935540764",
            "clan_steamid": "103582791434714714",
            "event_name": "Path of Exile: Royale Highlights from Twitch Rivals Event",
            "event_type": 28,
            "appid": 238960,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627857720,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "76561199112932266",
            "last_update_steamid": "76561199112932266",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"e1c39e23bef5d4220208409936e55dcea8285169.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"1f076f998940c325f39387338b87a3ba62275657.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "3003323582935540765",
                "clanid": "5193306",
                "posterid": "76561199112932266",
                "headline": "Path of Exile: Royale Highlights from Twitch Rivals Event",
                "posttime": 1627857733,
                "updatetime": 1627857733,
                "body": "Last week, we had our very first Path of Exile: Royale event hosted by Twitch Rivals. The event was a lot of fun to watch, so if you missed it, we've compiled a few of our favourite highlights from the event! You can check out the highlight clips [url=https://www.pathofexile.com/forum/view-thread/3157043]here[/url]. Royale ends today, so if you haven't played it yet be sure to hop on to give it a go!\n\nWe'd like to give a huge congratulations to Team Havoc616 and Waggle for their amazing first place run, as well as to all the other competitors for participating in the event. We'd also like to thank everyone for tuning in to watch the event with us!\n\nWe hope you enjoyed watching the Twitch Rivals event as much as we did! If you didn't have time to play Royale this weekend, don't worry as it will make a return next weekend!\n",
                "commentcount": 11,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627857969_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3057366778464076738",
                "event_gid": "3003323582935540764",
                "voteupcount": 170,
                "votedowncount": 62
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3057366778464076738",
            "rtime32_last_modified": 1629810914,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627857970,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 170,
            "votes_down": 62,
            "comment_type": "ForumTopic",
            "gidfeature": "1635292137552230597",
            "gidfeature2": "3057366778464076738",
            "clan_steamid_original": "103582791434714714"
        },
        {
            "gid": "2967294514067141866",
            "clan_steamid": "103582791433940733",
            "event_name": "Convoy - Community Spotlight",
            "event_type": 28,
            "appid": 227300,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627860600,
            "rtime32_end_time": 1627864200,
            "comment_count": 0,
            "creator_steamid": "76561198004613630",
            "last_update_steamid": "76561198004613630",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"b3b0d050ae2706d836cb17a04aeb50ffe1377c73.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"fba01e86169c072920c8f45e8bc34d1275a9c4ca.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2967294514067141867",
                "clanid": "4419325",
                "posterid": "76561198004613630",
                "headline": "Convoy - Community Spotlight",
                "posttime": 1627860658,
                "updatetime": 1627860658,
                "body": "With the recent release of the Convoy feature for [url=https://blog.scssoft.com/2021/07/american-truck-simulator-141-release.html]ATS[/url] and [url=https://blog.scssoft.com/2021/07/euro-truck-simulator-2-141-release.html]ETS2[/url], our social media channels have witnessed an avalanche of absolutely incredible photos and videos from your first multiplayer journeys, in which you and your friends were taking on the same jobs and delivering cargo together. It’s difficult to simply express with words how much we appreciate this kind of feedback, since in the end, whatever we do we are doing for the happiness of our #BestCommunityEver. \n\nWhat you will see here is just a small selection of videos we have laid our eyes on and there is much more [url=https://www.youtube.com/results?search_query=american+truck+simulator+convoy]here[/url] and [url=https://www.youtube.com/results?search_query=euro+truck+simulator+2+convoy]here[/url]. Feel free to keep sending us pictures and videos on our social media - [url=https://www.facebook.com/scssoft]Facebook[/url], [url=https://twitter.com/SCSsoftware]Twitter[/url] and [url=https://www.instagram.com/scs.software/]Instagram[/url], and we’ll make sure to check them out as well!\n\n[previewyoutube=yyqbv3ZSsDQ;full][/previewyoutube]\n[previewyoutube=mAUDohnTuLo;full][/previewyoutube]\n[previewyoutube=YJVwHyt7A9c;full][/previewyoutube]\n[previewyoutube=kB-hSIioIeM;full][/previewyoutube]\n[previewyoutube=a_4XUkKhXyQ;full][/previewyoutube]\n[previewyoutube=r4GDMTv_0Ec;full][/previewyoutube]\n[previewyoutube=5u-7xFTrkqk;full][/previewyoutube]\nIn addition to screenshots and videos, quite often there are developers who are watching the [url=https://www.twitch.tv/directory/game/Euro%20Truck%20Simulator%202]ETS2[/url] and [url=https://www.twitch.tv/directory/game/American%20Truck%20Simulator]ATS[/url] categories on Twitch, so the streamers certainly do not have to feel left out.\n\nWe also immensely value the amount of positive feedback we have received for the update in comment sections and on our forums. We know you have been waiting to drive together with your friends for a long time, so do not be afraid and start a Convoy session yourself or jump into an already created one and work together with your fellow truckers in this awesome new multiplayer experience!",
                "commentcount": 47,
                "tags": [
                    "mod_reviewed",
                    "ModAct_969847436_1627865901_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3051737278921606047",
                "event_gid": "2967294514067141866",
                "voteupcount": 2279,
                "votedowncount": 53
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3051737278921606047",
            "rtime32_last_modified": 1630104300,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627865901,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 2279,
            "votes_down": 53,
            "comment_type": "ForumTopic",
            "gidfeature": "1634166237645871703",
            "gidfeature2": "3051737278921606047",
            "video_preview_type": "youtube",
            "video_preview_id": "yyqbv3ZSsDQ",
            "clan_steamid_original": "103582791433940733"
        },
        {
            "gid": "2986435084325769051",
            "clan_steamid": "103582791470295391",
            "event_name": "Engine Improvements",
            "event_type": 28,
            "appid": 1248130,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627888080,
            "rtime32_end_time": 1627891500,
            "comment_count": 0,
            "creator_steamid": "76561197977659871",
            "last_update_steamid": "76561199185627052",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"With Farming Simulator 22, you enjoy improved performance and graphics thanks to the latest version of our own engine\",\"Mit dem LS22 freut ihr euch über verbesserte Leistung und Grafik dank der neuesten GIANTS Engine\",null,null,null,null,null,null,null,null,\"改善された自社製最新エンジンにより、パフォーマンスとグラフィックが向上！\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[\"Lead Software Engineer Thomas Brunner explains what improvements you can look forward to!\",\"Lead Software Engineer Thomas Brunner erklärt, welche Verbesserungen implementiert werden und was sie bewirken.\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"112d10e1688ae2f0b365b4c84426440eabffa888.jpg\",\"112d10e1688ae2f0b365b4c84426440eabffa888.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"a23ea083c9dacd7f4f651641a6a38519f0fe86c7.jpg\",\"a23ea083c9dacd7f4f651641a6a38519f0fe86c7.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[\"54fadc25cf1e1467ff79a522f6f5fd5efd47d4a4.jpg\",\"54fadc25cf1e1467ff79a522f6f5fd5efd47d4a4.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"library_spotlight\":true}",
            "announcement_body": {
                "gid": "2986435084325769052",
                "clanid": "40773983",
                "posterid": "76561197977659871",
                "headline": "Engine Improvements",
                "posttime": 1627888114,
                "updatetime": 1628094252,
                "body": "With Farming Simulator 22, you enjoy improved performance and graphics thanks to the latest version of our very own game engine. The GIANTS Engine 9 features DirectX 12, Parallax Occlusion Mapping, and a lot more. Lead Software Engineer Thomas Brunner explains what improvements you can look forward to. Watch his presentation below!\n\n[previewyoutube=sxsAGKrFiBI;full][/previewyoutube]\n\n\n[h2]Why do we use our own engine? [/h2]\n\nSimply put, we need our game engine to do exactly what we need it to do, so you can farm on virtual fields. While other game engines are applicable to multiple games of a genre, like shooters or racing games, and may offer some things or features, ours currently doesn't include, our in-house built GIANTS Engine has a whole lot of other requirements no other game engine out there can offer out of the box.\n\nAn engine is simply not interchangeable without major adjustments. To use another engine for Farming Simulator would require a huge amount of customization. And, in the end, we'd basically have what we're already using - our own, customized engine.  Also, only with our own solution, we can offer the extent of modability, for example. If you want to know more about this, Thomas explains it more in-depth ins his presentation above.\n\n\n[h2]What performance features can you expect? [/h2]\n\n[b]DirectX 12[/b]\nFor the PC version of Farming Simulator 22, you can enjoy the benefits of DirectX 12. In previous versions of Farming Simulator, we used DirectX 11 / OpenGL. Compared to DX11, the latest DX12  gives developers more control of how their game interacts with the CPU and GPU.\n\nThat means, the GIANTS Engine 9 can directly manage resources and states, so we can control and manage them more efficiently. As a result, we have less driver overhead and more free CPU resources for other tasks. \n\n[b]Texture Streaming[/b]\nOn top of that, we added Texture Streaming to the GIANTS Engine. With this, we dynamically load higher or lower resolution versions of the textures based on what is actually visible on screen. This allows us to put even more objects into the world and to reduce the used slots per vehicle since we no longer need to make sure that we can load the full textures of all vehicles. Also, the loading times are reduced, since less texture data needs to be loaded at the start.\n\n[b]Occlusion Culling[/b]\nOcclusion Culling is another important optimization technique. It allows us to make even more detailed worlds. Occlusion Culling basically prevents the engine from performing any expensive rendering for completely hidden objects. For example, boxes hidden behind a barn are not rendered until you see them - boosting performance by saving resources.\n\n\n[h2]What new graphics features can you expect? [/h2]\n\n[b]Temporal Anti-Aliasing (TAA)[/b]\nFarming Simulator 22 features Temporal Anti-Aliasing. It is an approach to reduce unwanted rendering artifacts such as jagged edges or flickering specular highlights using the information from previous frames. The GIANTS Engine 9 uses a high-quality temporal anti-aliasing (TAA) algorithm by default, but it can also be disabled for performance reasons or if you don’t like the results.\n\nIn previous games, we enabled MSAA by default as an Anti Aliasing solution. Compared to MSAA, TAA is faster and usually leads to better results. For example, MSAA only improves the quality of geometric edges, but TAA also reduces other artifacts such as flickering specular highlights.\n\n[b]Parallax Occlusion Mapping[/b]\nParallax Occlusion will make the terrain and other surfaces in the game look more detailed and dynamic if the feature is turned on in the settings. The result looks very realistic and adds a depth to the surfaces in the game. Like the tire tracks on your field, for example, trenching in the ground. We covered this in another article. Find out more about [url=https://www.farming-simulator.com/newsArticle.php?&news_id=238]Parallax Occlusion Mapping[/url]!\n\n[b]Improved Shadows[/b]\nWe made several shadow rendering improvements in the GIANTS Engine 9. One of the most notable changes is that we are now able to render the shadows much further away. This helps to increase the visual quality in the distance and your farmlands will appear more natural and realistic. \n\n\n[h2]Stay tuned - pre-order to get your bonus![/h2]\n\n[previewyoutube=udk_NWTXmX8;full][/previewyoutube]\n\nWe will show you more about Farming Simulator 22 and its vast improvements down the road. Farming Simulator 22 will release on November 22nd for PC, Mac, PS5, Xbox Series X/S, PS4, Xbox One and Google Stadia. Pre-order now to receive the [url=https://www.farming-simulator.com/dlc-detail.php?lang=en&country=us&dlc_id=fs22saddletrac]CLAAS XERION SADDLE TRAC Pack[/url] for free!\n\nhttps://store.steampowered.com/app/1248130/Farming_Simulator_22/\n\nStay tuned and keep an eye on our channels. We're on [url=https://discord.com/invite/giantssoftware]Discord[/url], [url=https://www.facebook.com/giants.farming.simulator]Facebook[/url], [url=https://twitter.com/farmingsim]Twitter[/url], [url=https://www.instagram.com/farmingsimulator/]Instagram[/url], [url=https://www.youtube.com/channel/UCOmANDuJs2IHiEq8p9Ll5tw]YouTube[/url] and [url=https://www.tiktok.com/@farmingsimulator]TikTok[/url]. Find more news from [url=https://www.farming-simulator.com/newsArticle.php?&news_id=243]FarmCon[/url] in our summary!\n",
                "commentcount": 24,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487997664_1627888646_0",
                    "ModAct_487997664_1627894078_4",
                    "ModAct_382931822_1628096147_4"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3062996277999610755",
                "event_gid": "2986435084325769051",
                "voteupcount": 194,
                "votedowncount": 7
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 1627888080,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3062996277999610755",
            "rtime32_last_modified": 1630094239,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1628096147,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 194,
            "votes_down": 7,
            "comment_type": "ForumTopic",
            "gidfeature": "3057363335742978601",
            "gidfeature2": "3062996277999610755",
            "video_preview_type": "youtube",
            "video_preview_id": "sxsAGKrFiBI",
            "clan_steamid_original": "103582791470295391"
        },
        {
            "gid": "2998819983301807518",
            "clan_steamid": "103582791441516644",
            "event_name": "Rock&Roll Calendar - Coming Soon",
            "event_type": 28,
            "appid": 436150,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627906080,
            "rtime32_end_time": 0,
            "comment_count": 0,
            "creator_steamid": "76561198967926364",
            "last_update_steamid": "76561198967926364",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"177a1093f0cf98923f85a45669d0ac2a5d8e1183.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2998819983301807519",
                "clanid": "11995236",
                "posterid": "76561198967926364",
                "headline": "Rock&Roll Calendar - Coming Soon",
                "posttime": 1627906141,
                "updatetime": 1627906141,
                "body": "[img]{STEAM_CLAN_IMAGE}/11995236/177a1093f0cf98923f85a45669d0ac2a5d8e1183.png[/img]\n\nGet ready to scream your lungs out with the new Rock&Roll Calendar!🎸 Coming soon with some heavy daily gifts!🤘🎁\n\nThe Governor of Poker 3 Team",
                "commentcount": 2,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487486347_1627907325_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3050611379016685195",
                "event_gid": "2998819983301807518",
                "voteupcount": 7,
                "votedowncount": 5
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3050611379016685195",
            "rtime32_last_modified": 1629971396,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627907328,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 7,
            "votes_down": 5,
            "comment_type": "ForumTopic",
            "gidfeature": "1633040337744878600",
            "gidfeature2": "3050611379016685195",
            "clan_steamid_original": "103582791441516644"
        },
        {
            "gid": "2978553513133848564",
            "clan_steamid": "103582791439549911",
            "event_name": "SWAG: August 2 - 8",
            "event_type": 28,
            "appid": 386360,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627913520,
            "rtime32_end_time": 1627917120,
            "comment_count": 0,
            "creator_steamid": "76561199157504809",
            "last_update_steamid": "76561199157504809",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"9aac3b0f6c31dd6e89a9209547e51a1832677ce0.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"c28a8555fb2ffef1bfbe684b5d118f64a0a7897f.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[\"f1e48682223396f0d1c3c14b1e084d811b79cfd4.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2978553513133848565",
                "clanid": "10028503",
                "posterid": "76561199157504809",
                "headline": "SWAG: August 2 - 8",
                "posttime": 1627913532,
                "updatetime": 1627913532,
                "body": "[h3]#MidSeason Announcements:[/h3][list] \t[*][u]The[/u][url=https://www.smitegame.com/news/midseason-8-7-update-notes/] [b]8.7 #MidSeason Update[/b][/url][u] is live![/u][/*] \t[*][u]Check out the Summer Time Chest featuring Danger Noodle Kukulkan![/u][/*] \t[*]This Wednesday at 3:00 PM ET will be the Update Show![/*] \t[*][u]Remember, the [/u][url=https://www.smitegame.com/news/midseason-8-7-update-notes/][b]#MidSeason Update[/b][/url][u] is going to be a [/u][b]6-week long Update[/b][u]![/u][/*][/list][h3]In-Game Events and Sales:[/h3][list] \t[*]There will be [b]2x Worshippers[/b] from [u][b]August 6th through 9th[/b][/u]![/*] \t[*]The[b] Mighty Fantasy[/b], [b]Fae Mantis[/b] and [b]Hyperdrive Chests[/b] are [b]25%  off[/b] but [u][b]today[/b][/u] is the last day![/*] \t[*]The [b]Moonlight Chest[/b] will be [b]25% off[/b] starting [u][b]August 6th[/b][/u] through [u][b]August 9th[/b][/u]![/*] \t[*]The [b]Chivalry Chest[/b] will be [b]25%[/b] off starting [u][b]August 3rd[/b][/u] through [u][b]August 5th[/b]![/u][/*][/list][h3]Reminders:[/h3][list] \t[*]The [url=https://www.smitegame.com/news/midseason-8-7-update-notes/][b]8.7 #MidSeason Update[/b][/url] is live! Make sure to check out all of the changes![/*] \t[*]EU Fans can now purchase the Maxnomic SMITE chair! Get yours now, and game like a Deity![/*] \t[*][u]You will be able to claim Gummy Worm Medusa this Friday through[/u] [url=https://gaming.amazon.com/loot/smite][b]Prime Gaming[/b][/url][u]![/u][/*][/list]",
                "commentcount": 2,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627917146_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3058492678373281180",
                "event_gid": "2978553513133848564",
                "voteupcount": 193,
                "votedowncount": 16
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3058492678373281180",
            "rtime32_last_modified": 1630019421,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627917147,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 193,
            "votes_down": 16,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037459148418",
            "gidfeature2": "3058492678373281180",
            "clan_steamid_original": "103582791439549911"
        },
        {
            "gid": "5511827138717818083",
            "clan_steamid": "103582791467979427",
            "event_name": "The Different POV's of Caroline Walker",
            "event_type": 28,
            "appid": 1367590,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627914240,
            "rtime32_end_time": 1627917780,
            "comment_count": 0,
            "creator_steamid": "76561198093232589",
            "last_update_steamid": "76561198074392172",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"Experience the Next Gen of Classic Horror Controls\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"a8e8abd46bc9eefa837bf3a09c2b8025d83c0ff2.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "5511827138717818084",
                "clanid": "38458019",
                "posterid": "76561198093232589",
                "headline": "The Different POV's of Caroline Walker",
                "posttime": 1627914293,
                "updatetime": 1627914293,
                "body": "[img]{STEAM_CLAN_IMAGE}/38458019/c898e67c405cbc7daecb26b1d58c1fde66d9b612.png[/img]\n\n[h2]Want to experience the next generation of classical survival horror controls?[/h2]\n\nThe [b]modern control scheme[/b] updates this classic genre for today's players, offering 360° movement and bringing familiarity to players of all levels of experience.\n\nThe [b]Dynamic Camera[/b] offers fixed-perspective thrills for hardcore fans - but also gives players the ability to adjust camera angles.\n\n[img]{STEAM_CLAN_IMAGE}/38458019/517cb23663c95e04dd9b6da2f08d367f9e2d6a74.png[/img]\n\n[h2]There will be mainly 3 types of cameras:[/h2]\n\n[h3]Rotating camera:[/h3]\n\nPlaced on a specific point and will only [b]follow the player on an angular basis[/b] allowing to span wider routes than the static camera. \n\nThis will be the most used type of camera throughout the game [b]giving more control[/b] on what’s what wants to be shown for the director.\n\n[img]{STEAM_CLAN_IMAGE}/38458019/e54284adb582111705c317f384634031518c7556.gif[/img]\n\n[h3]Rail camera:[/h3]\n\n[b]Following the character[/b] through a rail keeping a constant distance. They will be used to span long routes like corridors and will give a cinematographic look to the game. \n\nEach camera will have a [b]different focal aperture[/b] and focus\n\n[img]{STEAM_CLAN_IMAGE}/38458019/6410979a8f29eea86caf62957f8b9e7f62e7fb96.gif[/img]\n\n[h3]Static camera: [/h3]\n\nUbicated on a specific place pointing in a [b]unique direction.[/b] They won’t move or rotate in any direction, will be used to show places of interest.\n\n[img]{STEAM_CLAN_IMAGE}/38458019/86a57d0c9954643a43132eee5c9d372960c5eb1d.gif[/img]\n\n[h2]Tormented Souls will be coming soon...[/h2]\n\n[previewyoutube=WnGijZv5auo;full][/previewyoutube]\n\nhttps://store.steampowered.com/app/1367590/Tormented_Souls/\n\n[b]MORE ABOUT THIS GAME[/b]\nhttps://pqube.co.uk/tormented-souls/\n[u][b]Follow Dual Effect Games on:[/b][/u]\n\n[url=https://www.facebook.com/DualEffectGames/][img]{STEAM_CLAN_IMAGE}/38458019/d9b4d7479b2b96c89a0b267788b3d009f7147075.png[/img][/url]⠀⠀⠀[url=https://twitter.com/DualEffectGames][img]{STEAM_CLAN_IMAGE}/38458019/4fd1a51b4428deaadf01da442186b6adde86ec19.png[/img][/url]⠀⠀⠀[url=https://www.instagram.com/tormentedsoulsgame/][img]{STEAM_CLAN_IMAGE}/38458019/8a8f5cbf1b549dd92a2668ff5f008231f1dfbe70.png[/img][/url]\n\n[u][b]Follow PQube Indies on:[/b][/u]\n\n[url=https://www.facebook.com/PQubeIndies/][img]{STEAM_CLAN_IMAGE}/38458019/d9b4d7479b2b96c89a0b267788b3d009f7147075.png[/img][/url]⠀⠀⠀[url=https://twitter.com/pqubeindies][img]{STEAM_CLAN_IMAGE}/38458019/4fd1a51b4428deaadf01da442186b6adde86ec19.png[/img][/url]⠀⠀⠀[url=https://www.instagram.com/pqubegames/][img]{STEAM_CLAN_IMAGE}/38458019/8a8f5cbf1b549dd92a2668ff5f008231f1dfbe70.png[/img][/url]\n\n[hr][/hr]\n\nAnd to all of our Survival Horror fans out there, thank you so much for your ongoing support!\n\n- Dual Effect, Abstract Digital & PQube\n\n",
                "commentcount": 11,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627917229_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3062996278000723966",
                "event_gid": "5511827138717818083",
                "voteupcount": 112,
                "votedowncount": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3062996278000723966",
            "rtime32_last_modified": 1630094606,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627917230,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 112,
            "votes_down": 0,
            "comment_type": "ForumTopic",
            "gidfeature": "2798377186389579799",
            "gidfeature2": "3062996278000723966",
            "video_preview_type": "youtube",
            "video_preview_id": "WnGijZv5auo",
            "clan_steamid_original": "103582791467979427"
        },
        {
            "gid": "2967294785910555107",
            "clan_steamid": "103582791434171221",
            "event_name": "Answering your questions about aircraft SB",
            "event_type": 28,
            "appid": 236390,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627914540,
            "rtime32_end_time": 1627918020,
            "comment_count": 0,
            "creator_steamid": "76561197998912575",
            "last_update_steamid": "76561197998912575",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"d08d670ea34b2f8177f9c294a4557dd6b1dc189d.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2967294785910555108",
                "clanid": "4649813",
                "posterid": "76561197998912575",
                "headline": "Answering your questions about aircraft SB",
                "posttime": 1627914545,
                "updatetime": 1627914545,
                "body": "[img]{STEAM_CLAN_IMAGE}/4649813/0cf2d1bbddc3c9705e27911fb90b48f60c70378b.jpg[/img]\n\nGreetings to all fans of Aircraft SB. As a result of the major changes in the economy and various mechanics in aircraft SB, you have asked many questions and made many suggestions. We want to answer them as well as share with you plans for the further development of this game mode.\n\nLet us start with a key explanation of the principles of economy in War Thunder.\n\nEven under the condition of dividing the economy into different modes, it conceptually remains a common factor - average earnings and expenses per unit time in the vehicle of the same “economy level” are approximately the same in all game modes and for all types of vehicles. All economy changes that were made in the game are aimed at maintaining these fundamental principles of balance. \n\nIt is especially aircraft SB that until recently was sharply out of line with the overall mode statistics. The reason for this contrary to popular belief wasn’t only abusers who used the ability to create rooms for unjust enrichment but also the overall economy balance of aircraft SB. This was the reason for the change and updates that came out recently.\n\n[i]Why am I earning so little in the top vehicle even when getting good results?[/i]\nBecause the game in vehicles of rank IV and above doesn't provide a high return on investment in the economy. And it is valid for all game modes. Higher rank vehicles have a higher expected level of reward per unit of time but at the same time they have higher expenses - with repair. ammo and crew. The guaranteed positive average balance of income and expenses is applied to vehicles below rank IV as well as premium vehicles (as intended for increased earnings). Reward multipliers (for regular game modes) and maximum reward for useful actions (for aircraft SB) of high ranked vehicles are higher than those of medium and low ranked vehicles but the risk and cost of maintaining such vehicles is significantly higher. \n\n[i]Cancel the fly out deposit and charge only for repairs.[/i]\nIn terms of economy balance, there will be no difference. If we remove the fee for the fly out, the cost for repairs will grow accordingly by 2+ times (in proportion to the ratio of fly outs to deaths) to match the described balance of economy in economy ranks for all game modes. \n\nFor example in the old economy model, the correct price for respawn in Phantoms was 500-700k SL; if we replace the fee to repair one in the new system, then for the top vehicles, the cost will be about 100-200k. In our opinion a system with less but more frequent spending is more correct than a system with infrequent spending at a substantially larger amount of SL. Judging by your feedback - you are on the same page, as no one likes to pay the high cost of repair of the best vehicles in RB or naval battles. But these are the disadvantages of other game modes and vehicle types which at the moment don’t have a good solution.  \n\n[i]Will a player be paid for damaging enemy vehicles?[/i]\nYes, critical damage counts as ⅓ of the reward for shooting the enemy down. And assisted destruction will be counted as ⅔.\n\n[i]The reward in points for destroying the enemy and for some other actions doesn’t match the difficulty of battle in aircraft SB. [/i]\nAnd in some cases it is like this. The reward in points for destroying an aircraft carrier will be lower that the reward for destroying the enemy base for example, even though the aircraft carrier is a more difficult target - it moves, maneuvers, is well protected by air defense and can even withstand a full bomb load of an aircraft. \n\nThe current scoring system is the same for all game modes and vehicle types and requires tweaking for aircraft SB. The changes will affect rewards for different actions, including destroying the enemy (controlled by real players).\n\n[i]You do not block/ban abusers.[/i]\nWe do! On a weekly basis, game masters punish several people for exploiting “boost” accounts in such “treaty” game sessions. We continue to block violators for using game exploits and similar actions that violate the eula. Just a few recent examples of these players: example1, example2, example3. \n\nWe are very grateful to all the players who personally report to us regarding such abusers.\n\n[i]What will be happening in the game mode next?[/i]\nWe will continue to refine some of the mechanics. \n\nWe have received several suggestions from you, some of which are really quite applicable - such as the need to revise the rewards in points for some actions for the “Enduring Confrontation” game sessions, which are fairer for the complexity of battle in SB game mode. Some of the other suggestions are very close or even coincide with our plans . for example to limit the lower BR value in game sessions and to make other changes directed against the abuse of the game mode mechanic.\n\nWe are already working on the aircraft SB game mode as you can see from the changelog in the game. So, for example in the latest updates respawn scores were disabled and the timer has been removed before the respawn on the vehicles of the non-initial game session’s BR after the loss of an aircraft, as well as a bug due to which the reward for useful actions wasn’t counted has been fixed.    \n\nWe will take into account your other comments on the mechanics that you leave in the comments. All of them will be considered. \n",
                "commentcount": 212,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627917272_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3056240878559670575",
                "event_gid": "2967294785910555107",
                "voteupcount": 546,
                "votedowncount": 531
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3056240878559670575",
            "rtime32_last_modified": 1630108673,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627917273,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 546,
            "votes_down": 531,
            "comment_type": "ForumTopic",
            "gidfeature": "1634166237645651638",
            "gidfeature2": "3056240878559670575",
            "clan_steamid_original": "103582791434171221"
        },
        {
            "gid": "2992064312017913679",
            "clan_steamid": "103582791437849933",
            "event_name": "Containment",
            "event_type": 35,
            "appid": 359550,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627920000,
            "rtime32_end_time": 1629815400,
            "comment_count": 0,
            "creator_steamid": "76561198984818449",
            "last_update_steamid": "76561198984818449",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"9e14a090659441322044549d68f7994a66ff66d6.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2992064312017913680",
                "clanid": "8328525",
                "posterid": "76561198984818449",
                "headline": "Containment",
                "posttime": 1627920027,
                "updatetime": 1627920178,
                "body": "[img]{STEAM_CLAN_IMAGE}/8328525/9e14a090659441322044549d68f7994a66ff66d6.png[/img]\n\nWe’ve interrupted our usual broadcast to report a “situation” of unprecedented magnitude! It seems an unknown life form settled itself at the French Consulate in Ivory Coast. A team of REACT agents were dispatched to neutralize the threat, but the presence of humanoid creatures ready to stop them raises the question of the unidentified entity’s purpose. Is it here for pure destruction… or to replace us all? From August 3rd to 24th, carry out the Containment!\n\n[url=https://rainbow6.com/containment?ncid=209-2559---1-AFL-38-58-containment_steam--1-1-8-0821-6----ID_113181-----&maltcode=brand_C2W_AFL_otheraffiliates___R6S____&addinfo=]Learn more[/url]",
                "commentcount": 386,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627921096_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3060744478187256696",
                "event_gid": "2992064312017913679",
                "voteupcount": 5383,
                "votedowncount": 428
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3060744478187256696",
            "rtime32_last_modified": 1630096705,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627921097,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 5383,
            "votes_down": 428,
            "comment_type": "ForumTopic",
            "gidfeature": "1634166237645687705",
            "gidfeature2": "3060744478187256696",
            "clan_steamid_original": "103582791437849933"
        },
        {
            "gid": "2960539386469106334",
            "clan_steamid": "103582791470219228",
            "event_name": "Discover what lies ahead - Save the Date Aug 12",
            "event_type": 28,
            "appid": 1517290,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627920600,
            "rtime32_end_time": 1627924200,
            "comment_count": 0,
            "creator_steamid": "76561199016947519",
            "last_update_steamid": "76561199016947519",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"Witness the events that ignite a war in a short film set in the world of Battlefield 2042\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"6def0e2a98328e22c8e26e7e50a203a2a30be9ad.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"5ce15c6ebe5d347269a020b983357d8ce8f6b84a.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[\"60a34b2ad7ec3d4ae89fed25f4ad527070b28875.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[]}",
            "announcement_body": {
                "gid": "2960539386469106335",
                "clanid": "40697820",
                "posterid": "76561199016947519",
                "headline": "Discover what lies ahead - Save the Date Aug 12",
                "posttime": 1627920646,
                "updatetime": 1627920646,
                "body": "[b]Witness the events that will trigger an all-out war in this standalone short film set in the World of 2042.  Premieres August 12th at 8am PDT, 5pm CEST\n[/b]\nhttps://store.steampowered.com/app/1517290/Battlefield_2042/",
                "commentcount": 70,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627921160_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3050611379017302216",
                "event_gid": "2960539386469106334",
                "voteupcount": 825,
                "votedowncount": 11
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3050611379017302216",
            "rtime32_last_modified": 1630106837,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627921162,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 825,
            "votes_down": 11,
            "comment_type": "ForumTopic",
            "gidfeature": "3105775765934362519",
            "gidfeature2": "3050611379017302216",
            "clan_steamid_original": "103582791470219228"
        },
        {
            "gid": "2962790914435578146",
            "clan_steamid": "103582791432321297",
            "event_name": "Arma 3 Steam Weeklong Deal (August 2-9)",
            "event_type": 20,
            "appid": 107410,
            "server_address": "",
            "server_password": "",
            "rtime32_start_time": 1627923960,
            "rtime32_end_time": 1627929001,
            "comment_count": 0,
            "creator_steamid": "76561198282606849",
            "last_update_steamid": "76561198282606849",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_subtitle\":[\"Save up to 75% on the Arma 3 base game and its DLC\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_summary\":[\"The Arma 3 base game and all of its downloadable content are on sale between August 2-9 with discounts ranging from 15 to 75%.\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_title_image\":[\"1a0fd98211f50958adf56a56f1726242aba39e20.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"3a63172d0803f07bf3829bdf0d738439cd4cb6a6.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_spotlight_image\":[\"c9d105811ee79d114c2292e6aeb25c15ee3dfd98.jpg\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":150,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_title\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"library_spotlight\":true}",
            "announcement_body": {
                "gid": "2962790914435578147",
                "clanid": "2799889",
                "posterid": "76561198282606849",
                "headline": "Arma 3 Steam Weeklong Deal (August 2-9)",
                "posttime": 1627923972,
                "updatetime": 1627923972,
                "body": "Summer is here, which means it's time for some well-deserved R&R. Want to go on a virtual trip? Well, you've come to the right place!\n\n[url=https://store.steampowered.com/app/107410/Arma_3/][img]{STEAM_CLAN_IMAGE}/2799889/3a63172d0803f07bf3829bdf0d738439cd4cb6a6.jpg[/img][/url]\n\nThe Bohemia Interactive Travel Agency has prepared some of the best deals on today's most popular destinations*.\n\nBook our [b][url=https://store.steampowered.com/app/395180/Arma_3_Apex/]Arma 3 Apex[/url][/b] all-inclusive holiday at [b]66%[/b] off to enjoy the tropical beaches and green jungles of Tanoa:\n\nhttps://store.steampowered.com/app/395180/Arma_3_Apex/\n\nIf it's adventure you're after, then visit the mysterious country of Livonia in Eastern Europe - known for its many UFO sightings. Book your [b][url=https://store.steampowered.com/app/1021790/Arma_3_Contact/]Arma 3 Contact[/url][/b] trip before August 9 and receive a [b]50%[/b] last-minute discount!\n\nhttps://store.steampowered.com/app/1021790/Arma_3_Contact/\n\nFor a memorable vacation that takes you to lots of historical sites, you might want to check out our discounted Creator DLC holidays to Weferlingen ([b][url=https://store.steampowered.com/app/1042220/Arma_3_Creator_DLC_Global_Mobilization__Cold_War_Germany/]Global Mobilization - Cold War Germany[/url][/b]) and Cam Lao Nam ([b][url=https://store.steampowered.com/app/1227700/Arma_3_Creator_DLC_SOG_Prairie_Fire/]S.O.G. Prairie Fire[/url][/b]):\n\nhttps://store.steampowered.com/app/1042220/Arma_3_Creator_DLC_Global_Mobilization__Cold_War_Germany/\nhttps://store.steampowered.com/app/1227700/Arma_3_Creator_DLC_SOG_Prairie_Fire/\n\nOr perhaps you want to take your friends and family to a more familiar environment? Our best-selling holiday package to Altis is now available at [b]75%[/b] off for everyone booking the [b][url=https://store.steampowered.com/app/107410/]Arma 3 base game[/url][/b] this week:\n\nhttps://store.steampowered.com/app/107410/Arma_3/\n\nTo make your stay even more enjoyable, we're now also offering discounts of up to [b]66%[/b] on all of our DLC excursions and activities, which include helicopter tours, go-kart racing, and much, much more:\n\nhttps://store.steampowered.com/app/304380/Arma_3_Helicopters/\nhttps://store.steampowered.com/app/288520/Arma_3_Karts/\nhttps://store.steampowered.com/app/332350/Arma_3_Marksmen/\nhttps://store.steampowered.com/app/798390/Arma_3_Tanks/\n\nTake a look at the [b]complete DLC menu[/b] here: https://store.steampowered.com/dlc/107410/Arma_3/\n\nOf course, you'll get the very best value for your money when you opt in for one of our [b]'complete-your-collection' package deals[/b], such as the [b][url=https://store.steampowered.com/bundle/11256/Arma_3_Ultimate_Edition/]Arma 3 Ultimate Edition[/url][/b], [b][url=https://store.steampowered.com/bundle/10666/Arma_3_Apex_Edition/]Arma 3 Apex Edition[/url][/b], and [b][url=https://store.steampowered.com/bundle/11065/Arma_3_Contact_Edition/]Arma 3 Contact Edition[/url][/b]. These give you all discounts plus an additional [b]10-15%[/b] bundle discount on top.\n\nWe from Bohemia Interactive wish you a pleasant trip!\n\n[i]*Travel insurance is not included.[/i]",
                "commentcount": 24,
                "tags": [
                    "mod_reviewed",
                    "ModAct_848946987_1627924464_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "3051737278924285230",
                "event_gid": "2962790914435578146",
                "voteupcount": 208,
                "votedowncount": 10
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "3051737278924285230",
            "rtime32_last_modified": 1630103399,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1627924465,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "votes_up": 208,
            "votes_down": 10,
            "comment_type": "ForumTopic",
            "gidfeature": "1634166237645658978",
            "gidfeature2": "3051737278924285230",
            "clan_steamid_original": "103582791432321297"
        }
    ],
    "metadatainfo": {
        "clanid": 0,
        "clan_event_gid": ""
    }
}
```