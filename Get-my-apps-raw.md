# GET /updated/ajaxgetmyappsraw

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/updated/ajaxgetmyappsraw`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `origin` | `TODO` | no | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `1` if successful |
> | `apps[]` | array | `array of apps` |
> | `apps[].appid` | string | `The Steam` [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `apps[].date` | number | `timestamp when it was updated` |
> | `apps[].can_play` | bool | `indicates it can be played?` |
> | `apps[].playtime` | number | `total playtime of the app` |
> | `apps[].announcementid` | number | `id of the announcement` |

## Example
```
GET https://store.steampowered.com/updated/ajaxgetmyappsraw
```
```json
{
    "success": 1,
    "apps": [
        {
            "appid": 1201240,
            "date": 1625447633,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5652561542224316798"
        },
        {
            "appid": 1617190,
            "date": 1625277303,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2971794942849114632"
        },
        {
            "appid": 670720,
            "date": 1625159751,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2960535943785909077"
        },
        {
            "appid": 1376070,
            "date": 1625098202,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2980802142097067595"
        },
        {
            "appid": 1140630,
            "date": 1625059667,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3030341104951690112"
        },
        {
            "appid": 1436650,
            "date": 1625024032,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3001068340399489928"
        },
        {
            "appid": 1269620,
            "date": 1624993601,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2969543143029480387"
        },
        {
            "appid": 957830,
            "date": 1624990860,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2988683441437911145"
        },
        {
            "appid": 761890,
            "date": 1624989264,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2970669042935979488"
        },
        {
            "appid": 364210,
            "date": 1624985545,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3011200806536226870"
        },
        {
            "appid": 1463920,
            "date": 1624968039,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2985305741704527319"
        },
        {
            "appid": 1586830,
            "date": 1624963713,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3006697206872626643"
        },
        {
            "appid": 1577970,
            "date": 1624949170,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2981928041997635193"
        },
        {
            "appid": 1444670,
            "date": 1624949126,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2966165443302939968"
        },
        {
            "appid": 1359300,
            "date": 1624948982,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2999942440507151251"
        },
        {
            "appid": 1503540,
            "date": 1624948846,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2976298542463450367"
        },
        {
            "appid": 1555380,
            "date": 1624948733,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3001068340413982267"
        },
        {
            "appid": 1208830,
            "date": 1624904703,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2958284143961569548"
        },
        {
            "appid": 1432710,
            "date": 1624871727,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2961661843680595249"
        },
        {
            "appid": 1384550,
            "date": 1624824759,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3005571940036154268"
        },
        {
            "appid": 874400,
            "date": 1624807675,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3003320140221765432"
        },
        {
            "appid": 1368950,
            "date": 1624757199,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2997690640684253819"
        },
        {
            "appid": 1135680,
            "date": 1624561779,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3013452606336201007"
        },
        {
            "appid": 1177720,
            "date": 1624555234,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3024711605420905150"
        },
        {
            "appid": 1326220,
            "date": 1624529698,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2985305741699114749"
        },
        {
            "appid": 802200,
            "date": 1624497303,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3006697839929313907"
        },
        {
            "appid": 215830,
            "date": 1624453692,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3030341104956186558"
        },
        {
            "appid": 1281080,
            "date": 1624448733,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3052854028496511541"
        },
        {
            "appid": 442080,
            "date": 1624443359,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2999942440485372410"
        },
        {
            "appid": 1529860,
            "date": 1624405014,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3021333905700412938"
        },
        {
            "appid": 280790,
            "date": 1624397961,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3023585705518651131"
        },
        {
            "appid": 1362420,
            "date": 1624361066,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3026963405238289526"
        },
        {
            "appid": 1528080,
            "date": 1624355977,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2993186408016839945"
        },
        {
            "appid": 1510570,
            "date": 1624350732,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3001065803752575665"
        },
        {
            "appid": 1428610,
            "date": 1624350666,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3006695303279669531"
        },
        {
            "appid": 1457430,
            "date": 1624350128,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2980801691049220941"
        },
        {
            "appid": 1541250,
            "date": 1624288260,
            "can_play": true,
            "playtime": 0,
            "announcementid": "4817143808388010918"
        },
        {
            "appid": 1353300,
            "date": 1624229366,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2980801691034593267"
        },
        {
            "appid": 1502660,
            "date": 1624193690,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3005571306980931703"
        },
        {
            "appid": 339160,
            "date": 1624133329,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2998815907539871076"
        },
        {
            "appid": 1346120,
            "date": 1624082265,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3026963405226638905"
        },
        {
            "appid": 1346850,
            "date": 1624036634,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2990934608189799587"
        },
        {
            "appid": 1582960,
            "date": 1624032522,
            "can_play": true,
            "playtime": 0,
            "announcementid": "2985305108655663638"
        },
        {
            "appid": 218620,
            "date": 1624017050,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3026962135267757677"
        },
        {
            "appid": 1494390,
            "date": 1623920430,
            "can_play": true,
            "playtime": 0,
            "announcementid": "4975895695815362437"
        },
        {
            "appid": 1494950,
            "date": 1623859414,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3003319507153706931"
        },
        {
            "appid": 304050,
            "date": 1623859290,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5396982262662050598"
        },
        {
            "appid": 1569820,
            "date": 1623802874,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5464536257073166369"
        },
        {
            "appid": 386360,
            "date": 1623778275,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5392478663054107749"
        },
        {
            "appid": 844380,
            "date": 1623767172,
            "can_play": true,
            "playtime": 0,
            "announcementid": "4357776645097807397"
        },
        {
            "appid": 1469160,
            "date": 1623749084,
            "can_play": true,
            "playtime": 0,
            "announcementid": "4357776645096982443"
        },
        {
            "appid": 201790,
            "date": 1623691404,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5652561542236419219"
        },
        {
            "appid": 1181790,
            "date": 1623580193,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3025836235368445864"
        },
        {
            "appid": 412220,
            "date": 1623491424,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5464536257060855359"
        },
        {
            "appid": 216150,
            "date": 1623457289,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3041598834074502490"
        },
        {
            "appid": 1542010,
            "date": 1623457015,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5653687442132048201"
        },
        {
            "appid": 1306580,
            "date": 1623451443,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3067493264357048317"
        },
        {
            "appid": 302670,
            "date": 1623443975,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5465662156965213080"
        },
        {
            "appid": 1369320,
            "date": 1623390335,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3053984370218318383"
        },
        {
            "appid": 1352540,
            "date": 1623272635,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3038221771540888980"
        },
        {
            "appid": 439350,
            "date": 1623243659,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3034844071818910838"
        },
        {
            "appid": 109600,
            "date": 1623187167,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3016829036127967525"
        },
        {
            "appid": 1101910,
            "date": 1623085173,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3040472934143624832"
        },
        {
            "appid": 1230430,
            "date": 1623007687,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3053983733035200390"
        },
        {
            "appid": 1128630,
            "date": 1623007646,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3026962135270980243"
        },
        {
            "appid": 1214320,
            "date": 1623007617,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3059613232571499430"
        },
        {
            "appid": 1152840,
            "date": 1623007591,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3021332635737798068"
        },
        {
            "appid": 1212330,
            "date": 1623007548,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3057361432757760787"
        },
        {
            "appid": 1209300,
            "date": 1623007511,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3024710335459316733"
        },
        {
            "appid": 1200990,
            "date": 1623007481,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3026962135270906429"
        },
        {
            "appid": 1494440,
            "date": 1622932063,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3059613232569320372"
        },
        {
            "appid": 436160,
            "date": 1622877884,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3016829036112398224"
        },
        {
            "appid": 1494920,
            "date": 1622869004,
            "can_play": true,
            "playtime": 0,
            "announcementid": "3044976533781337464"
        }
    ]
}
```