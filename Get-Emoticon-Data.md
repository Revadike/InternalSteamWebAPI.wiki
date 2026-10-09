# GET /actions/EmoticonData

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/EmoticonData`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `emoticons[]` | array | `TODO` |
> | `emoticons[].name` | string | The name |
> | `emoticons[].count` | number | The number of items |
> | `emoticons[].time_last_used` | number | Unix timestamp when last used |
> | `emoticons[].use_count` | number | The number of times used |
> | `emoticons[].time_received` | number | Unix timestamp when received |
> | `emoticons[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `success` | number | Whether the request was successful |
> | `rwgrsn` | number | The revision number (internal) |

## Example
```
GET https://steamcommunity.com/actions/EmoticonData
```
```json
{
    "emoticons": [
        {
            "name": ":sadrandy:",
            "count": 1,
            "time_last_used": 1670440451,
            "use_count": 8,
            "time_received": 1478101022,
            "appid": 385200
        },
        {
            "name": ":osher:",
            "count": 1,
            "time_last_used": 1722443274,
            "use_count": 31,
            "time_received": 1481734515,
            "appid": 291030
        },
        {
            "name": ":bsskull:",
            "count": 1,
            "time_last_used": 1657843101,
            "use_count": 4,
            "time_received": 1477315165,
            "appid": 263060
        },
        {
            "name": ":hatanon:",
            "count": 1,
            "time_last_used": 1665105724,
            "use_count": 6,
            "time_received": 1593176394,
            "appid": 348020
        },
        {
            "name": ":bandit:",
            "count": 1,
            "time_last_used": 1714790447,
            "use_count": 25,
            "time_received": 1606432186,
            "appid": 49520
        },
        {
            "name": ":fingerscrossed:",
            "count": 1,
            "time_last_used": 1737983172,
            "use_count": 5,
            "time_received": 1641910541,
            "appid": 265550
        },
        {
            "name": ":emofdr:",
            "count": 1,
            "time_last_used": 1667245041,
            "use_count": 48,
            "time_received": 1507281606,
            "appid": 70000
        },
        {
            "name": ":ts2021br68:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028009,
            "appid": 1524940
        },
        {
            "name": ":ts2021emdf7:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028007,
            "appid": 1524940
        },
        {
            "name": ":tsw2br377:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028005,
            "appid": 1877660
        },
        {
            "name": ":tsw2dbbr422:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028003,
            "appid": 1877660
        },
        {
            "name": ":TSClass390:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027999,
            "appid": 2294820
        },
        {
            "name": ":TSIceT:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027998,
            "appid": 2294820
        },
        {
            "name": ":TSW3ICE1:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027994,
            "appid": 2294820
        },
        {
            "name": ":TSW3Javelin:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027992,
            "appid": 2294820
        },
        {
            "name": ":TSW3es44c4:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027996,
            "appid": 2294820
        },
        {
            "name": ":TSac4400cw:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028001,
            "appid": 2294820
        },
        {
            "name": ":gr_pease:",
            "count": 1,
            "time_last_used": 1771526000,
            "use_count": 22,
            "time_received": 1488300645,
            "appid": 346210
        },
        {
            "name": ":gin_speed:",
            "count": 1,
            "time_last_used": 1562325838,
            "use_count": 1,
            "time_received": 1774027967,
            "appid": 507390
        },
        {
            "name": ":hrx_hunterrole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028024,
            "appid": 1195760
        },
        {
            "name": ":hrx_sol:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028020,
            "appid": 1195760
        },
        {
            "name": ":hrx_solorole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028022,
            "appid": 1195760
        },
        {
            "name": ":lunar2025snakeinablanket:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1739919169,
            "appid": 3472480
        },
        {
            "name": ":lunar2019coolpig:",
            "count": 1,
            "time_last_used": 1577644707,
            "use_count": 3,
            "time_received": 1560792787,
            "appid": 1017190
        },
        {
            "name": ":lunar2019crylaughingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1549886404,
            "appid": 1017190
        },
        {
            "name": ":lunar2019deadpanpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1549886400,
            "appid": 1017190
        },
        {
            "name": ":lunar2019grinningpig:",
            "count": 1,
            "time_last_used": 1722108116,
            "use_count": 5,
            "time_received": 1549886397,
            "appid": 1017190
        },
        {
            "name": ":lunar2019laughingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1560792831,
            "appid": 1017190
        },
        {
            "name": ":lunar2019madpig:",
            "count": 1,
            "time_last_used": 1585953808,
            "use_count": 6,
            "time_received": 1560792808,
            "appid": 1017190
        },
        {
            "name": ":lunar2019piginablanket:",
            "count": 1,
            "time_last_used": 1617265169,
            "use_count": 4,
            "time_received": 1560792825,
            "appid": 1017190
        },
        {
            "name": ":lunar2019scowlingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1560792817,
            "appid": 1017190
        },
        {
            "name": ":lunar2019shockedpig:",
            "count": 1,
            "time_last_used": 1761031647,
            "use_count": 10,
            "time_received": 1560792782,
            "appid": 1017190
        },
        {
            "name": ":lunar2019sleepingpig:",
            "count": 1,
            "time_last_used": 1702577490,
            "use_count": 1,
            "time_received": 1560792795,
            "appid": 1017190
        },
        {
            "name": ":lunar2019smilingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1549886407,
            "appid": 1017190
        },
        {
            "name": ":lunar2019wavingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1560792814,
            "appid": 1017190
        },
        {
            "name": ":FreedomofLife:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027964,
            "appid": 343360
        },
        {
            "name": ":p2aperture:",
            "count": 1,
            "time_last_used": 1562325883,
            "use_count": 2,
            "time_received": 1570198058,
            "appid": 620
        },
        {
            "name": ":cleancake:",
            "count": 1,
            "time_last_used": 1654187967,
            "use_count": 4,
            "time_received": 1559053478,
            "appid": 1083560
        },
        {
            "name": ":cleandino:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028027,
            "appid": 1083560
        },
        {
            "name": ":cleanfloppy:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028026,
            "appid": 1083560
        },
        {
            "name": ":cleanhourglass:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028029,
            "appid": 866860
        },
        {
            "name": ":cleankey:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1527184043,
            "appid": 866860
        },
        {
            "name": ":dustpan:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028031,
            "appid": 866860
        },
        {
            "name": ":featherduster:",
            "count": 1,
            "time_last_used": 1533758366,
            "use_count": 1,
            "time_received": 1774028033,
            "appid": 866860
        },
        {
            "name": ":love_seagull:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1722679449,
            "appid": 2861690
        },
        {
            "name": ":poop:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1722679301,
            "appid": 113200
        },
        {
            "name": ":tga_drop:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028018,
            "appid": 1205490
        },
        {
            "name": ":tga_trophy:",
            "count": 2,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774028014,
            "appid": 1205490
        },
        {
            "name": ":cozybethesda:",
            "count": 1,
            "time_last_used": 1761161189,
            "use_count": 489,
            "time_received": 1545765258,
            "appid": 991980
        },
        {
            "name": ":cozycastondeath:",
            "count": 1,
            "time_last_used": 1597965428,
            "use_count": 5,
            "time_received": 1546046174,
            "appid": 991980
        },
        {
            "name": ":cozyspaceengineersb:",
            "count": 1,
            "time_last_used": 1725044910,
            "use_count": 36,
            "time_received": 1546399452,
            "appid": 991980
        },
        {
            "name": ":TF2_Jack:",
            "count": 1,
            "time_last_used": 1622248579,
            "use_count": 1,
            "time_received": 1593189940,
            "appid": 1237970
        },
        {
            "name": ":TF1_Mill:",
            "count": 1,
            "time_last_used": 1622248449,
            "use_count": 2,
            "time_received": 1606677844,
            "appid": 1454890
        },
        {
            "name": ":luv:",
            "count": 1,
            "time_last_used": 1783008628,
            "use_count": 27,
            "time_received": 1600278888,
            "appid": 431960
        },
        {
            "name": ":BlitzLOL:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027983,
            "appid": 2306810
        },
        {
            "name": ":BlitzNoBro:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027988,
            "appid": 2306810
        },
        {
            "name": ":BlitzOnMyWay:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027990,
            "appid": 2306810
        },
        {
            "name": ":BlitzRoasted:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027981,
            "appid": 2306810
        },
        {
            "name": ":BlitzWeHaveAProblem:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1774027986,
            "appid": 2306810
        },
        {
            "name": ":steambored:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamfacepalm:",
            "count": 1,
            "time_last_used": 1744570192,
            "use_count": 5,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamhappy:",
            "count": 1,
            "time_last_used": 1770497293,
            "use_count": 20,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steammocking:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamsad:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamsalty:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamthis:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1608055200,
            "appid": 0
        },
        {
            "name": ":steamthumbsdown:",
            "count": 1,
            "time_last_used": 1707072804,
            "use_count": 4,
            "time_received": 1608055200,
            "appid": 0
        },
        {
            "name": ":steamthumbsup:",
            "count": 1,
            "time_last_used": 1788274331,
            "use_count": 37,
            "time_received": 1608055200,
            "appid": 0
        }
    ],
    "success": 1,
    "rwgrsn": -2
}
```