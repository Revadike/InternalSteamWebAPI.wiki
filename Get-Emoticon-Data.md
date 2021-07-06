# GET /actions/EmoticonData
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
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
> | `emoticons[].name` | string | `TODO` |
> | `emoticons[].count` | number | `TODO` |
> | `emoticons[].time_last_used` | number | `TODO` |
> | `emoticons[].use_count` | number | `TODO` |
> | `emoticons[].time_received` | number | `TODO` |
> | `emoticons[].appid` | number | `TODO` |
> | `[]name` | string | `TODO` |
> | `[]count` | number | `TODO` |
> | `[]time_last_used` | number | `TODO` |
> | `[]use_count` | number | `TODO` |
> | `[]time_received` | number | `TODO` |
> | `[]appid` | number | `TODO` |
> | `success` | number | `TODO` |
> | `rwgrsn` | number | `TODO` |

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
            "time_last_used": 1610560199,
            "use_count": 7,
            "time_received": 1478101022,
            "appid": 385200
        },
        {
            "name": ":osher:",
            "count": 1,
            "time_last_used": 1618321206,
            "use_count": 24,
            "time_received": 1481734515,
            "appid": 291030
        },
        {
            "name": ":bsskull:",
            "count": 1,
            "time_last_used": 1570148910,
            "use_count": 3,
            "time_received": 1477315165,
            "appid": 263060
        },
        {
            "name": ":hatanon:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1593176394,
            "appid": 348020
        },
        {
            "name": ":bandit:",
            "count": 1,
            "time_last_used": 1624321667,
            "use_count": 22,
            "time_received": 1606432186,
            "appid": 49520
        },
        {
            "name": ":emofdr:",
            "count": 1,
            "time_last_used": 1624803008,
            "use_count": 42,
            "time_received": 1507281606,
            "appid": 70000
        },
        {
            "name": ":ts2021br68:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611516331,
            "appid": 1524940
        },
        {
            "name": ":ts2021dbbr648:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611516331,
            "appid": 1524940
        },
        {
            "name": ":ts2021emdf7:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611516331,
            "appid": 1524940
        },
        {
            "name": ":tsw21972:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611261267,
            "appid": 1524940
        },
        {
            "name": ":tsw2ac4400:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611261267,
            "appid": 1524940
        },
        {
            "name": ":tsw2ice3m:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1611261267,
            "appid": 1524940
        },
        {
            "name": ":gr_pease:",
            "count": 1,
            "time_last_used": 1618175811,
            "use_count": 15,
            "time_received": 1488300645,
            "appid": 346210
        },
        {
            "name": ":gin_speed:",
            "count": 1,
            "time_last_used": 1562325838,
            "use_count": 1,
            "time_received": 1477314929,
            "appid": 507390
        },
        {
            "name": ":hrx_hunterrole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1573959542,
            "appid": 1195760
        },
        {
            "name": ":hrx_junglerole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1573959246,
            "appid": 1195760
        },
        {
            "name": ":hrx_midrole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1573958631,
            "appid": 1195760
        },
        {
            "name": ":hrx_sol:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1573960155,
            "appid": 1195760
        },
        {
            "name": ":hrx_solorole:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1573958331,
            "appid": 1195760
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
            "time_last_used": 1585940712,
            "use_count": 3,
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
            "time_last_used": 1585596922,
            "use_count": 9,
            "time_received": 1560792782,
            "appid": 1017190
        },
        {
            "name": ":lunar2019sleepingpig:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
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
            "time_received": 1561581225,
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
            "name": ":magicnumber:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1596906501,
            "appid": 1388210
        },
        {
            "name": ":transtargourmand:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1596906501,
            "appid": 1388210
        },
        {
            "name": ":handsup:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1477314920,
            "appid": 356040
        },
        {
            "name": ":cleancake:",
            "count": 1,
            "time_last_used": 1623005355,
            "use_count": 2,
            "time_received": 1559053478,
            "appid": 1083560
        },
        {
            "name": ":cleandino:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1558804610,
            "appid": 1083560
        },
        {
            "name": ":cleanfloppy:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1561581223,
            "appid": 1083560
        },
        {
            "name": ":cleanhourglass:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1527184043,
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
            "time_received": 1561581220,
            "appid": 866860
        },
        {
            "name": ":featherduster:",
            "count": 1,
            "time_last_used": 1533758366,
            "use_count": 1,
            "time_received": 1527184043,
            "appid": 866860
        },
        {
            "name": ":goldfeatherduster:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1561581218,
            "appid": 866860
        },
        {
            "name": ":tga_drop:",
            "count": 2,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1576107856,
            "appid": 1205490
        },
        {
            "name": ":tga_trophy:",
            "count": 2,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1576107856,
            "appid": 1205490
        },
        {
            "name": ":cozybethesda:",
            "count": 1,
            "time_last_used": 1625511755,
            "use_count": 173,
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
            "time_last_used": 1624233443,
            "use_count": 13,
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
            "time_last_used": 1625421085,
            "use_count": 5,
            "time_received": 1600278888,
            "appid": 431960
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
            "time_last_used": 1571492976,
            "use_count": 1,
            "time_received": 0,
            "appid": 0
        },
        {
            "name": ":steamhappy:",
            "count": 1,
            "time_last_used": 1617265299,
            "use_count": 15,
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
            "time_last_used": null,
            "use_count": null,
            "time_received": 1608055200,
            "appid": 0
        },
        {
            "name": ":steamthumbsup:",
            "count": 1,
            "time_last_used": null,
            "use_count": null,
            "time_received": 1608055200,
            "appid": 0
        }
    ],
    "success": 1,
    "rwgrsn": -2
}
```