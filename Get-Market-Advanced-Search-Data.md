# GET /market/advancedsearchdata

Returns the app metadata used by advanced market search.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/advancedsearchdata`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | The action name (`Load`) |
> | `qp` | string | Yes | URL-encoded JSON array of positional arguments (empty) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.rgApps[]` | array | The Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) that participate in advanced search |
> | `data.appData` | object | The app metadata, keyed by `:appid` |
> | `data.appData.:appid.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.appData.:appid.name` | string | The app name |
> | `data.appData.:appid.icon` | string | URL of the app icon |
> | `data.rgSuggested[]` | array | The suggested Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Example
```
GET https://steamcommunity.com/market/advancedsearchdata?q=Load&qp=%5B%5D
```
```json
{
    "data": {
        "rgApps": [
            730,
            440,
            570,
            4891320,
            252490,
            3678970,
            590830,
            5449680,
            5195600,
            578080,
            1203220,
            4623570,
            5045040,
            3301840,
            5052450,
            322330,
            431240,
            4952980,
            4903220,
            753,
            4920,
            207140,
            216150,
            218620,
            225600,
            227300,
            230410,
            232090,
            238460,
            238960,
            244850,
            250820,
            253230,
            263920,
            264710,
            269210,
            270450,
            270880,
            274940,
            278970,
            282800,
            290340,
            299740,
            302670,
            304930,
            308080,
            321360,
            321400,
            323850,
            328070,
            338170,
            348670,
            363360,
            364640,
            366440,
            369990,
            374280,
            381250,
            391240,
            391460,
            397900,
            401190,
            405680,
            411480,
            417860,
            418030,
            424370,
            429780,
            431960,
            433530,
            440730,
            447820,
            450860,
            451600,
            454580,
            457960,
            464350,
            471550,
            485610,
            489940,
            496960,
            506730,
            508710,
            513510,
            517710,
            518150,
            528970,
            529240,
            529840,
            530300,
            530630,
            531960,
            534210,
            544840,
            546930,
            550650,
            552990,
            562260,
            571740,
            574180,
            575950,
            581740,
            582810,
            583950,
            588120,
            590790,
            598780,
            602770,
            614910,
            615050,
            616830,
            618140,
            625340,
            634340,
            643270,
            654700,
            656610,
            663690,
            663920,
            665360,
            665550,
            667530,
            672490,
            679990,
            684130,
            684580,
            703280,
            704020,
            705710,
            706990,
            707590,
            709840,
            709870,
            722670,
            722960,
            724430,
            736590,
            749820,
            749830,
            764030,
            771950,
            774861,
            781790,
            787760,
            800280,
            805270,
            829080,
            832680,
            839330,
            840140,
            842130,
            842980,
            843660,
            844870,
            845870,
            854770,
            859700,
            866510,
            871160,
            874400,
            875670,
            876780,
            885570,
            890180,
            890710,
            894010,
            894060,
            911230,
            914260,
            922130,
            931360,
            936800,
            949000,
            961210,
            979530,
            986220,
            1003070,
            1007950,
            1026670,
            1030430,
            1033410,
            1067810,
            1070330,
            1073130,
            1086410,
            1092140,
            1097430,
            1098130,
            1105130,
            1107440,
            1128980,
            1134150,
            1142220,
            1155580,
            1156670,
            1163690,
            1177540,
            1179010,
            1187920,
            1190990,
            1209140,
            1213530,
            1219480,
            1265510,
            1280770,
            1284150,
            1285870,
            1297090,
            1303670,
            1350560,
            1350570,
            1353670,
            1362990,
            1371580,
            1389270,
            1391070,
            1400080,
            1403280,
            1412190,
            1417420,
            1427640,
            1427760,
            1448230,
            1462860,
            1464540,
            1480930,
            1488310,
            1503400,
            1506810,
            1511410,
            1513860,
            1520380,
            1521580,
            1530440,
            1541850,
            1557990,
            1572120,
            1575870,
            1584830,
            1587070,
            1590030,
            1596950,
            1628760,
            1635450,
            1644200,
            1651680,
            1680550,
            1706770,
            1742110,
            1743390,
            1747430,
            1782210,
            1809420,
            1840660,
            1845830,
            1855180,
            1858710,
            1859860,
            1862210,
            1878170,
            1882880,
            1886120,
            1893350,
            1894470,
            1904820,
            1922740,
            1929530,
            1943710,
            1949740,
            1959380,
            1980390,
            1980420,
            1986390,
            2006160,
            2024950,
            2055500,
            2084940,
            2088330,
            2092560,
            2124390,
            2125160,
            2126790,
            2142370,
            2150950,
            2154190,
            2169000,
            2172630,
            2175780,
            2180890,
            2184560,
            2188670,
            2202770,
            2205600,
            2214170,
            2218460,
            2242090,
            2249700,
            2251380,
            2257910,
            2266190,
            2267870,
            2271320,
            2285150,
            2288310,
            2306590,
            2336720,
            2347910,
            2352810,
            2373450,
            2373990,
            2376170,
            2386560,
            2390260,
            2407300,
            2407780,
            2408310,
            2414190,
            2427700,
            2462430,
            2487680,
            2504090,
            2504460,
            2551020,
            2578820,
            2585860,
            2587950,
            2595860,
            2602010,
            2618710,
            2625420,
            2631240,
            2641180,
            2656740,
            2667970,
            2686690,
            2699240,
            2716030,
            2732980,
            2744880,
            2755450,
            2773280,
            2776480,
            2782530,
            2784840,
            2794860,
            2796010,
            2799360,
            2808270,
            2811500,
            2826540,
            2827560,
            2845250,
            2845270,
            2854290,
            2857580,
            2863000,
            2882870,
            2886660,
            2923300,
            2932930,
            2936160,
            2953230,
            2957110,
            2962300,
            2963550,
            2965660,
            2968430,
            2977660,
            2986340,
            2987860,
            2989720,
            2989820,
            2996990,
            3013470,
            3015610,
            3017120,
            3022640,
            3022740,
            3037060,
            3037410,
            3046430,
            3047030,
            3048820,
            3050010,
            3050630,
            3054490,
            3055390,
            3056370,
            3056600,
            3056640,
            3057390,
            3057850,
            3057940,
            3058030,
            3058500,
            3058700,
            3058790,
            3058800,
            3059220,
            3059300,
            3059750,
            3059840,
            3060080,
            3060200,
            3060300,
            3061500,
            3061650,
            3062030,
            3062410,
            3062580,
            3062750,
            3063130,
            3064010,
            3064160,
            3064270,
            3064610,
            3064950,
            3065090,
            3065860,
            3065920,
            3066120,
            3066230,
            3066320,
            3066470,
            3066830,
            3067050,
            3067650,
            3067770,
            3068100,
            3068320,
            3069470,
            3069530,
            3069620,
            3069860,
            3069890,
            3069990,
            3070180,
            3070310,
            3070330,
            3070500,
            3070830,
            3070890,
            3070920,
            3071010,
            3071740,
            3072000,
            3072100,
            3073460,
            3073680,
            3074090,
            3074340,
            3075690,
            3075700,
            3076110,
            3076350,
            3076520,
            3077030,
            3077280,
            3077360,
            3077710,
            3077780,
            3077790,
            3078390,
            3079150,
            3080790,
            3082960,
            3083090,
            3083200,
            3083270,
            3083880,
            3084590,
            3084990,
            3085950,
            3088770,
            3088990,
            3089760,
            3090790,
            3090870,
            3090990,
            3092750,
            3093850,
            3094350,
            3095590,
            3097670,
            3099540,
            3101160,
            3102030,
            3102380,
            3103760,
            3104570,
            3105620,
            3105670,
            3105760,
            3108710,
            3109050,
            3109830,
            3111510,
            3114470,
            3114760,
            3118290,
            3119520,
            3120010,
            3120700,
            3121070,
            3122740,
            3125030,
            3126880,
            3131610,
            3144410,
            3151710,
            3154360,
            3154520,
            3156590,
            3161510,
            3165510,
            3166930,
            3167710,
            3169620,
            3171620,
            3173050,
            3182800,
            3185460,
            3188910,
            3190900,
            3196080,
            3198240,
            3206030,
            3213300,
            3217180,
            3218580,
            3218600,
            3220730,
            3221750,
            3231090,
            3231850,
            3235040,
            3243860,
            3244210,
            3248550,
            3249680,
            3251130,
            3263320,
            3278860,
            3279000,
            3284020,
            3301260,
            3301740,
            3321180,
            3332640,
            3332730,
            3338320,
            3347520,
            3354260,
            3359260,
            3369300,
            3372040,
            3374340,
            3376470,
            3376850,
            3380740,
            3381010,
            3381130,
            3383130,
            3383430,
            3383700,
            3399950,
            3401350,
            3402210,
            3406910,
            3407570,
            3411670,
            3412270,
            3413340,
            3419250,
            3419430,
            3427660,
            3433030,
            3439250,
            3454830,
            3466320,
            3468420,
            3474060,
            3479160,
            3490740,
            3505930,
            3523390,
            3526120,
            3538100,
            3541450,
            3552910,
            3557090,
            3566300,
            3569590,
            3572410,
            3573800,
            3601600,
            3601700,
            3611950,
            3619310,
            3621150,
            3628960,
            3679380,
            3683690,
            3688330,
            3688790,
            3690460,
            3692260,
            3700450,
            3701320,
            3702960,
            3705350,
            3714370,
            3716880,
            3720040,
            3737600,
            3742120,
            3749270,
            3752500,
            3759390,
            3771350,
            3804790,
            3806060,
            3820630,
            3828430,
            3832630,
            3832650,
            3836520,
            3843070,
            3857120,
            3861430,
            3863380,
            3868850,
            3879670,
            3880640,
            3890170,
            3892360,
            3901850,
            3914380,
            3918190,
            3933360,
            3936900,
            3942610,
            3947490,
            3955660,
            3959890,
            3965810,
            3982450,
            3992170,
            3995470,
            4009030,
            4019450,
            4032260,
            4033920,
            4038990,
            4044170,
            4049910,
            4057330,
            4079960,
            4088870,
            4090390,
            4096710,
            4108460,
            4154270,
            4160160,
            4179520,
            4201710,
            4230350,
            4233550,
            4261820,
            4266960,
            4280100,
            4281140,
            4281800,
            4289850,
            4297360,
            4300620,
            4314050,
            4322960,
            4335620,
            4348640,
            4350900,
            4358260,
            4362600,
            4383450,
            4401660,
            4429430,
            4453600,
            4503420,
            4504890,
            4515550,
            4525920,
            4529840,
            4546840,
            4554770,
            4557100,
            4564320,
            4567300,
            4579750,
            4595550,
            4643090,
            4667860,
            4672510,
            4685210,
            4688280,
            4737980,
            4753760,
            4790620,
            4790970,
            4794380,
            4798740,
            4828570,
            4830880,
            4836510,
            4842670,
            4851300,
            4855670,
            4866160,
            4879340,
            4892010,
            4898890,
            4904570,
            4914750,
            4922900,
            4927420,
            4956830,
            4957510,
            4958470,
            4980490,
            4997960,
            5000470,
            5009220,
            5011370,
            5015480,
            5021400,
            5033210,
            5036140,
            5036970,
            5053560,
            5068630,
            5077450,
            5079490,
            5084200,
            5093280,
            5135440,
            5135810,
            5142580,
            5164660,
            5168580,
            5180840,
            5188560,
            5194330,
            5203260,
            5205880,
            5212010,
            5220530,
            5227830,
            5228240,
            5238690,
            5264330,
            5278650,
            5284480,
            5325220,
            5327880,
            5332430,
            5336280,
            5339360,
            5380070,
            5389120,
            5399160,
            5400300,
            5426960,
            5468140,
            5489780,
            5515850,
            5530970,
            5531990,
            5533560,
            5579070,
            5603920
        ],
        "appData": {
            "440": {
                "appid": 440,
                "name": "Team Fortress 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg"
            },
            "570": {
                "appid": 570,
                "name": "Dota 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/570/48eb825bb93787945065b460bdc109e395384ebf.jpg"
            },
            "730": {
                "appid": 730,
                "name": "Counter-Strike 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg"
            },
            "753": {
                "appid": 753,
                "name": "Steam",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg"
            },
            "4920": {
                "appid": 4920,
                "name": "Natural Selection 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4920/6c2af07776e2042ee63bc3b6aeda129b88939829.jpg"
            },
            "207140": {
                "appid": 207140,
                "name": "SpeedRunners",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/207140/65cfa21149c415430fe36d83c23e079e6db476cc.jpg"
            },
            "216150": {
                "appid": 216150,
                "name": "MapleStory",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/216150/263753195620210c0947ff3be2cb6b8d835bca23.jpg"
            },
            "218620": {
                "appid": 218620,
                "name": "PAYDAY 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/218620/8fce45cbb0dee03e87cd30b96ac5e5c3d4b2c494.jpg"
            },
            "225600": {
                "appid": 225600,
                "name": "Blade Symphony",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/225600/808b009cee829b5b77f05c5bb4ae0099df728da7.jpg"
            },
            "227300": {
                "appid": 227300,
                "name": "Euro Truck Simulator 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/227300/adc18a4fc9adc0330144b76d61cbda68bb2394a0.jpg"
            },
            "230410": {
                "appid": 230410,
                "name": "Warframe",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/230410/22064646470f4c53388ba87774c7ac10f0a91ffa.jpg"
            },
            "232090": {
                "appid": 232090,
                "name": "Killing Floor 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/232090/15837cefb378766e9916548f8591b6eb490b9e52.jpg"
            },
            "238460": {
                "appid": 238460,
                "name": "BattleBlock Theater",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/238460/2f258aaff583d797812cdcf24830d5992f48733b.jpg"
            },
            "238960": {
                "appid": 238960,
                "name": "Path of Exile",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/238960/1110764aac57ac28d7ffd8c43071c75d5482a9c9.jpg"
            },
            "244850": {
                "appid": 244850,
                "name": "Space Engineers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/244850/f9856a90000d88e9a89441a7381fe9877e91eaca.jpg"
            },
            "250820": {
                "appid": 250820,
                "name": "SteamVR",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/250820/7f286d5ee22905b51663e0cea505e1c2f7500f36.jpg"
            },
            "252490": {
                "appid": 252490,
                "name": "Rust",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/252490/820be4782639f9c4b64fa3ca7e6c26a95ae4fd1c.jpg"
            },
            "253230": {
                "appid": 253230,
                "name": "A Hat in Time",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/253230/7b934282eeb45507669ed7c08378c51bb902721f.jpg"
            },
            "263920": {
                "appid": 263920,
                "name": "Zombie Grinder",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/263920/8cf701256f4e5e2e4b993b39441955c028326530.jpg"
            },
            "264710": {
                "appid": 264710,
                "name": "Subnautica",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/264710/8a14ceef6e230330a916d7a6324b8c52d464d569.jpg"
            },
            "269210": {
                "appid": 269210,
                "name": "Hero Siege",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/269210/c787f8aa68ebb1426c5a9633b7609d7e849c1bc2.jpg"
            },
            "270450": {
                "appid": 270450,
                "name": "Robot Roller-Derby Disco Dodgeball",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/270450/69897578c5bc80d5cf91636e68029a1017a2bc9b.jpg"
            },
            "270880": {
                "appid": 270880,
                "name": "American Truck Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/270880/2aec8af4b4b23cb6054d9aea06194621cdd66945.jpg"
            },
            "274940": {
                "appid": 274940,
                "name": "Depth",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/274940/0c711a26af920e93af7cf0fc797fbb200367105e.jpg"
            },
            "278970": {
                "appid": 278970,
                "name": "DiggerOnline",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/278970/3b736ea88dec4bc04326192c7516619f7320f415.jpg"
            },
            "282800": {
                "appid": 282800,
                "name": "100% Orange Juice",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/282800/baaf4be38deeb8a631567ee6c651ca23b65c834a.jpg"
            },
            "290340": {
                "appid": 290340,
                "name": "Armello",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/290340/1eb84eb6e2f5e611c16e13b380b38d15cbfcabd1.jpg"
            },
            "299740": {
                "appid": 299740,
                "name": "Miscreated",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/299740/aa5ad156c129a711b82f0a324bb46137947d1307.jpg"
            },
            "302670": {
                "appid": 302670,
                "name": "Call to Arms",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/302670/fa5660b5faf34a918f24c076f839357023a1deb8.jpg"
            },
            "304930": {
                "appid": 304930,
                "name": "Unturned",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/304930/e18009fb628b35953826efe47dc3be556b689f4c.jpg"
            },
            "308080": {
                "appid": 308080,
                "name": "Wing Breakers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/308080/abac09ae1c6f58d52312b03b726bdde402a6afdb.jpg"
            },
            "321360": {
                "appid": 321360,
                "name": "Primal Carnage: Extinction",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/321360/0c9f64ffe631efcc1c7367742e0a57258cb6278e.jpg"
            },
            "321400": {
                "appid": 321400,
                "name": "Supraball",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/321400/b1a38c4f768289b87d6dad77d72d13684180848c.jpg"
            },
            "322330": {
                "appid": 322330,
                "name": "Don't Starve Together",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/322330/a80aa6cff8eebc1cbc18c367d9ab063e1553b0ee.jpg"
            },
            "323850": {
                "appid": 323850,
                "name": "Move or Die",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/323850/3998d6f23592638da8d080825cc5da2e6cd4ffa3.jpg"
            },
            "328070": {
                "appid": 328070,
                "name": "Reflex Arena",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/328070/b7525b4a0e74c70a49741199b2e61ee3f3b90bf6.jpg"
            },
            "338170": {
                "appid": 338170,
                "name": "Ratz Instagib",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/338170/c04acf376ac615261d07a0afcfa641b5815e5030.jpg"
            },
            "348670": {
                "appid": 348670,
                "name": "Immune",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/348670/bb22d60b0934a8c810781f8a60cbd5bf83e15a9d.jpg"
            },
            "363360": {
                "appid": 363360,
                "name": "Interstellar Rift",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/363360/ff551d68002a67543bfc6943f436f7ace42c21db.jpg"
            },
            "364640": {
                "appid": 364640,
                "name": "FreeCell Quest",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/364640/42899074f9b5e95c0ecc867af65db80c692f714e.jpg"
            },
            "366440": {
                "appid": 366440,
                "name": "Savage Resurrection",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/366440/14d04bdbfc25b5618ae98d77f2c772ba09e39c88.jpg"
            },
            "369990": {
                "appid": 369990,
                "name": "Gremlins, Inc.",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/369990/b09c60a3c63c5feb3a683510883416d9301a6a5b.jpg"
            },
            "374280": {
                "appid": 374280,
                "name": "Hired Ops",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/374280/9b75f63571655cdb3d849856259d38e97bdb4b66.jpg"
            },
            "381250": {
                "appid": 381250,
                "name": "Stardrift Nomads",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/381250/2b0aabfac87a3f14ec9f5d8e66ada32c6176c225.jpg"
            },
            "391240": {
                "appid": 391240,
                "name": "Forgotten Lore",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/391240/46a382857c4a35abc7e11ffb685b552892476927.jpg"
            },
            "391460": {
                "appid": 391460,
                "name": "WARMODE",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/391460/e42a4a7627c4806f29d40e4564d3b20092e16b2a.jpg"
            },
            "397900": {
                "appid": 397900,
                "name": "Business Tour - Online Multiplayer Board Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/397900/b6ce52a576e99f54c5d18f675540b9c3ee70ed47.jpg"
            },
            "401190": {
                "appid": 401190,
                "name": "Dinosaur Hunt",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/401190/c2a483224906b5f8aad8a46529304a8f6047607b.jpg"
            },
            "405680": {
                "appid": 405680,
                "name": "Sentou Gakuen: Revival",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/405680/7f71f7dcb3cd0b0e3ad35ec3cb6a72e4fe0b048f.jpg"
            },
            "411480": {
                "appid": 411480,
                "name": "BATTLECREW Space Pirates",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/411480/57ea7e24ccc42a2134c761fbe6a9ea9adffaba69.jpg"
            },
            "417860": {
                "appid": 417860,
                "name": "Emily is Away",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/417860/51909ffd578abe91b984f60c9cfe90ec74845608.jpg"
            },
            "418030": {
                "appid": 418030,
                "name": "Subsistence",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/418030/bcacfec2c9cc86b66c7792590644aa66225c408e.jpg"
            },
            "424370": {
                "appid": 424370,
                "name": "Wolcen: Lords of Mayhem",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/424370/d38c80d8bc7d6bb1a01ea92a30276f4631072bcb.jpg"
            },
            "429780": {
                "appid": 429780,
                "name": "Bunny Hop League",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/429780/8fd90e2353c1dd4c3da85e20db3515607d139b45.jpg"
            },
            "431240": {
                "appid": 431240,
                "name": "Golf With Your Friends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/431240/c6379c8ec66ac02565f1155bf3821b846164d93c.jpg"
            },
            "431960": {
                "appid": 431960,
                "name": "Wallpaper Engine",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/431960/72edaed9d748c6cf7397ffb1c83f0b837b9ebd9d.jpg"
            },
            "433530": {
                "appid": 433530,
                "name": "Heliborne Collection",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/433530/3a1f3cea21f41f3dba8a518f8576b88892bd8a45.jpg"
            },
            "440730": {
                "appid": 440730,
                "name": "Survival Zombies The Inverted Evolution",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440730/8b949e91fd2fad529dffbe3e34e7e50d4f5daca4.jpg"
            },
            "447820": {
                "appid": 447820,
                "name": "Day of Infamy",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/447820/e28d7cd84bd3d535a7cac4f2d5faa7b10f6a05ba.jpg"
            },
            "450860": {
                "appid": 450860,
                "name": "Andarilho",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/450860/f256696001abe2e15d23f6e73f2e6cbe6ee2648d.jpg"
            },
            "451600": {
                "appid": 451600,
                "name": "CounterAttack: Uprising",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/451600/630ae019c39332e7bc7808cfd286d16e3edfb7b8.jpg"
            },
            "454580": {
                "appid": 454580,
                "name": "Spider Wars",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/454580/f7bd6843244a3ed74232f3f5b50d91faebaa79f2.jpg"
            },
            "457960": {
                "appid": 457960,
                "name": "Holopoint",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/457960/9cff8bb1dbb3601d732d82f22d257bb51b19675e.jpg"
            },
            "464350": {
                "appid": 464350,
                "name": "Screeps: World",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/464350/607cef48a9d49b4d31b967dd426e75cc876c9fdb.jpg"
            },
            "471550": {
                "appid": 471550,
                "name": "Nine Parchments",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/471550/0b634db73b3ad763a837ae9fbee2038bb4a08919.jpg"
            },
            "485610": {
                "appid": 485610,
                "name": "Soccer Online: Ball 3D",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/485610/39d36ecf21c2578e8b095c9db735f2c0822962dc.jpg"
            },
            "489940": {
                "appid": 489940,
                "name": "BATTALION: Legacy",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/489940/56876299e611314a6e0857e3996ba1c204b24249.jpg"
            },
            "496960": {
                "appid": 496960,
                "name": "Shoot Mania VR: Fun Zombies",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/496960/6c6a360bf2294e27a9991c9ff38d8e1a4e900870.jpg"
            },
            "506730": {
                "appid": 506730,
                "name": "Dinosaur Forest",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/506730/b70067f577b005ee5c814440fe6439b7d27cae5a.jpg"
            },
            "508710": {
                "appid": 508710,
                "name": "Project Lounge",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/508710/600aa9b0257a446c3afd53e891821d3a93bfc513.jpg"
            },
            "513510": {
                "appid": 513510,
                "name": "Intralism",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/513510/3f94582f921c9f738d6b9089ac11c8b349afd1d8.jpg"
            },
            "517710": {
                "appid": 517710,
                "name": "Redout: Enhanced Edition",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/517710/547fb524b6431e1d57d1461451ef715d17a61e45.jpg"
            },
            "518150": {
                "appid": 518150,
                "name": "Intruder",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/518150/df1535a0f79188f103ec3337a0c1e7a5a4307770.jpg"
            },
            "528970": {
                "appid": 528970,
                "name": "SosSurvival",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/528970/d802a9444a425c4d06284ea59f00a9f2d60e4e09.jpg"
            },
            "529240": {
                "appid": 529240,
                "name": "Creature Clicker - Capture, Train, Ascend!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/529240/d11742c5bdd915b4d0a9bc036cbcc0ec3acea8ea.jpg"
            },
            "529840": {
                "appid": 529840,
                "name": "Brawl of Ages",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/529840/f870b788f012ec58d215cfebaca625215982e6ee.jpg"
            },
            "530300": {
                "appid": 530300,
                "name": "Slymes",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/530300/c4d4544e1702d00c1ac9796a396f7777cc8c662c.jpg"
            },
            "530630": {
                "appid": 530630,
                "name": "Empires Apart",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/530630/28e6122b5b5b795eac57ead9c04283db416caafc.jpg"
            },
            "531960": {
                "appid": 531960,
                "name": "Bloody Walls",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/531960/ee9c659d9f3b613d8cd768b123665193cbaac7c8.jpg"
            },
            "534210": {
                "appid": 534210,
                "name": "MegaRats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/534210/f93ab08739c8b48e5bbd8312277322b41aeddc95.jpg"
            },
            "544840": {
                "appid": 544840,
                "name": "Children of Orc",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/544840/f298f983e793d984615a23e843c7f82e51c381dd.jpg"
            },
            "546930": {
                "appid": 546930,
                "name": "Machine Hunt",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/546930/a34842a65cdf9ab579e4238e0dc1930f59edd48e.jpg"
            },
            "550650": {
                "appid": 550650,
                "name": "Black Squad",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/550650/213a736d8c5b75998b671de25e6621d1e7bc122a.jpg"
            },
            "552990": {
                "appid": 552990,
                "name": "World of Warships",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/552990/023b6bb5bcf82f9222d70cd38fdb18a899bd67e8.jpg"
            },
            "562260": {
                "appid": 562260,
                "name": "WAVESHAPER",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/562260/6b505f92f863977b2c1451a770e7b6f2a6308435.jpg"
            },
            "571740": {
                "appid": 571740,
                "name": "Golf It!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/571740/70b58cf94333587a69cf93c7e4a4241500928251.jpg"
            },
            "574180": {
                "appid": 574180,
                "name": "Rem Survival",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/574180/213b30636e5b359c00887458771ffc83dfc3806b.jpg"
            },
            "575950": {
                "appid": 575950,
                "name": "Blood Feed",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/575950/36238b10e7ccd1b73cab38a8f7f098de0fa81be2.jpg"
            },
            "578080": {
                "appid": 578080,
                "name": "PUBG: BATTLEGROUNDS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/578080/609f27278aa70697c13bf99f32c5a0248c381f9d.jpg"
            },
            "581740": {
                "appid": 581740,
                "name": "HUNGER",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/581740/5502e25ca03a316105e141b9efadaebeceb231dc.jpg"
            },
            "582810": {
                "appid": 582810,
                "name": "Awesome Metal Detecting",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/582810/b4f98ca7f277badd0e21002b0aed05e019d92a59.jpg"
            },
            "583950": {
                "appid": 583950,
                "name": "Artifact Classic",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/583950/dee44586fb8e07add8b86bfb59c958071d08b0e2.jpg"
            },
            "588120": {
                "appid": 588120,
                "name": "Capsa",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/588120/d75f5a6c0eb60a65b04a2d979af16c07d20b7224.jpg"
            },
            "590790": {
                "appid": 590790,
                "name": "Snowballer",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/590790/94f5225da1b67321fea37e3d36a6a8f7003e7697.jpg"
            },
            "590830": {
                "appid": 590830,
                "name": "s&box",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/590830/07c8144ef8eb4b0522e7a64429f8f187ff01ee25.jpg"
            },
            "598780": {
                "appid": 598780,
                "name": "Boreal Blade",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/598780/2e8c6237c614e3d54e44bedcc1757d933244f0cc.jpg"
            },
            "602770": {
                "appid": 602770,
                "name": "Clatter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/602770/2f0fa06ff909c57540777ed7a7e6854ddbc2f571.jpg"
            },
            "614910": {
                "appid": 614910,
                "name": "#monstercakes",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/614910/c6f1651397f184591392261660b11ac2aa03d694.jpg"
            },
            "615050": {
                "appid": 615050,
                "name": "Burst The Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/615050/4d475b7f54a427ee149b4c8e9cdffb1eedd4c13b.jpg"
            },
            "616830": {
                "appid": 616830,
                "name": "Cartoon Strike",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/616830/7a76b76b0896a9ecadd576edc4e541637ac9dd52.jpg"
            },
            "618140": {
                "appid": 618140,
                "name": "Barro",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/618140/d096b0cbb1a0121d28d6224f4ae32816cd53eb29.jpg"
            },
            "625340": {
                "appid": 625340,
                "name": "XERA: Survival",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/625340/efc58ad262c99d59c18fe5a8f041715c38d6122a.jpg"
            },
            "634340": {
                "appid": 634340,
                "name": "Legend of Himari",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/634340/3d716f2e3b531f3e06b677220f7a017278390271.jpg"
            },
            "643270": {
                "appid": 643270,
                "name": "OLDTV",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/643270/4555f4368ea7296dde5d65a2188884e6c073a6de.jpg"
            },
            "654700": {
                "appid": 654700,
                "name": "Unearthing Process",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/654700/29ebbd649740f80f851b601153bd3549c2b3332f.jpg"
            },
            "656610": {
                "appid": 656610,
                "name": "Red Wake Carnage",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/656610/e9eb39d65d445e84be26a6385d8a97bf9d43560e.jpg"
            },
            "663690": {
                "appid": 663690,
                "name": "Rival Rampage",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/663690/2bfe61537f03faef01fa874e2015e02ee1f71a43.jpg"
            },
            "663920": {
                "appid": 663920,
                "name": "Died Of Fear",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/663920/cb903ab823a73c680ef4cd0f723cf852456c8c27.jpg"
            },
            "665360": {
                "appid": 665360,
                "name": "Comedy Night",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/665360/adeee993be9886ca04225bbd04e5d296597d2698.jpg"
            },
            "665550": {
                "appid": 665550,
                "name": "Death Runner",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/665550/b3e63a29571b5177d850c4852c73a4377d32d760.jpg"
            },
            "667530": {
                "appid": 667530,
                "name": "Drunken Wrestlers 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/667530/6da15813e889c58a020544700f417f993fff5261.jpg"
            },
            "672490": {
                "appid": 672490,
                "name": "DeDrive",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/672490/7e3186a5955fa72ad791f653993a727ebc61b659.jpg"
            },
            "679990": {
                "appid": 679990,
                "name": "Half-Life: C.A.G.E.D.",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/679990/e02e574dade2fcdd3082d3c2c3741d4ab056b31a.jpg"
            },
            "684130": {
                "appid": 684130,
                "name": "Desert Strait: Operation Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/684130/70adce32ca907edcffa2bf9a2aa496f345ccd3f9.jpg"
            },
            "684580": {
                "appid": 684580,
                "name": "Shoppe Keep 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/684580/28a441f26716e042e0c49d02cf5502c9f70ddfaa.jpg"
            },
            "703280": {
                "appid": 703280,
                "name": "Zeal",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/703280/a8cc7680646ddcba631f855decaa79ead0770fc4.jpg"
            },
            "704020": {
                "appid": 704020,
                "name": "Master Arena",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/704020/0c83461af50501013ac94c08dccad929c3c407f4.jpg"
            },
            "705710": {
                "appid": 705710,
                "name": "Sense of The Devil",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/705710/252a591e16290e57b0ae8d02b3e5045ea26fd930.jpg"
            },
            "706990": {
                "appid": 706990,
                "name": "BLOCKPOST LEGACY",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/706990/84e0869208df5df1d65605ebb5bb0b95d6f2d596.jpg"
            },
            "707590": {
                "appid": 707590,
                "name": "Defense Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/707590/0a2d21423d66e1f9db27897dc997a1e3dd77fcbd.jpg"
            },
            "709840": {
                "appid": 709840,
                "name": "Bloody Glimpse",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/709840/1b2300eaf5c6224fbe1a8fd6be08a68e6caa1277.jpg"
            },
            "709870": {
                "appid": 709870,
                "name": "West of Red",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/709870/a007a7272809bed7e8fc16751d38a58b8f4f28ad.jpg"
            },
            "722670": {
                "appid": 722670,
                "name": "Chinese Chess",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/722670/7fc9701351c9265c9310ff3d8dd330c29dac58cf.jpg"
            },
            "722960": {
                "appid": 722960,
                "name": "CASE 2: Animatronics Survival",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/722960/ed05131df5d74c7dc0f67fa8d004e3916549b540.jpg"
            },
            "724430": {
                "appid": 724430,
                "name": "Knights Hunt",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/724430/01a6effff7dbc0fbb1e10c428a2e0a998f6c0314.jpg"
            },
            "736590": {
                "appid": 736590,
                "name": "Operation: Harsh Doorstop",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/736590/c6bab4b59297f21d7c58195d2de0054662ec47d4.jpg"
            },
            "749820": {
                "appid": 749820,
                "name": "Villages™",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/749820/21e0eff4176f72219489583d5940e289d8675b92.jpg"
            },
            "749830": {
                "appid": 749830,
                "name": "Moon Bullet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/749830/d493067258bbc673a0ff8144f584c54b69bd975f.jpg"
            },
            "764030": {
                "appid": 764030,
                "name": "Realm Revolutions",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/764030/5c27cc0078ab74cc47f13ee20a39adcca15b522f.jpg"
            },
            "771950": {
                "appid": 771950,
                "name": "→SUMETRICK←",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/771950/527ac00409a5187aa7f800f14b52570e0d4141ef.jpg"
            },
            "774861": {
                "appid": 774861,
                "name": "Project Winter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/774861/c6991b5658dcefeb09f867784b8b4780f4ad2d7c.jpg"
            },
            "781790": {
                "appid": 781790,
                "name": "Wanted in Hell",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/781790/54b67d64e1ea4a23e8e3ab7a65657b374b0550bf.jpg"
            },
            "787760": {
                "appid": 787760,
                "name": "Toribash Next",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/787760/4339813cce6db7dadc89aa09caf6e9b7ec2dafb0.jpg"
            },
            "800280": {
                "appid": 800280,
                "name": "FLYVALNY 20!8",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/800280/b3d64b49877f5dabb2fed2247d7838403ed69131.jpg"
            },
            "805270": {
                "appid": 805270,
                "name": "Playcraft",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/805270/c49ea9f3f07097c7726dc42c0359b86c23b766ab.jpg"
            },
            "829080": {
                "appid": 829080,
                "name": "Burst Into",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/829080/b59c2677ef594b771babf2e00e011337515b8e73.jpg"
            },
            "832680": {
                "appid": 832680,
                "name": "Darts and Friends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/832680/fc4cb44637ab3be6c28fb09cf78c06132445b748.jpg"
            },
            "839330": {
                "appid": 839330,
                "name": "Catch Me If You Can",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/839330/549b891a570e44d4109781578cf2ee66bc725afd.jpg"
            },
            "840140": {
                "appid": 840140,
                "name": "武侠乂",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/840140/a04a67e6031e09d3ab1b58dd59b533955baf5e69.jpg"
            },
            "842130": {
                "appid": 842130,
                "name": "Achievement Smiles",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/842130/2d6fe1a92f5a0c0250209f8ae2d4d213775344e6.jpg"
            },
            "842980": {
                "appid": 842980,
                "name": "Dungeon Crusher: Soul Hunters",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/842980/424ca6c5e19522a94d019c89a71dd3e01d529aed.jpg"
            },
            "843660": {
                "appid": 843660,
                "name": "Rogue Agent",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/843660/d662fbfdb2538acdb43bf8ff3ad144392c9e5379.jpg"
            },
            "844870": {
                "appid": 844870,
                "name": "KurtzPel",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/844870/2947d156a2633c9a5c092d2a14890bc56a342b70.jpg"
            },
            "845870": {
                "appid": 845870,
                "name": "Black_Faith.",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/845870/c67bc5e9490c101fd7ca8a6bdf7e2de44411e869.jpg"
            },
            "854770": {
                "appid": 854770,
                "name": "WTF",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/854770/e59b10b7126f8c9ad5ec65212519ac5bc058834a.jpg"
            },
            "859700": {
                "appid": 859700,
                "name": "USA 2020",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/859700/716ada8ba24086e15f4ac9faec0d3dd374a23685.jpg"
            },
            "866510": {
                "appid": 866510,
                "name": "!Anyway!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/866510/7cf8f282dabdd1f7f33a02653f877551632e6ecd.jpg"
            },
            "871160": {
                "appid": 871160,
                "name": "Loop Craft",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/871160/bd0bcf7870ee70a643f49027d4abca405d308af6.jpg"
            },
            "874400": {
                "appid": 874400,
                "name": "Dinosaur Hunt Puzzle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/874400/0c79611f1924fb1fc8383f55aa27b05ffb1ddcbd.jpg"
            },
            "875670": {
                "appid": 875670,
                "name": "Sophisticated Puzzles",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/875670/9f72a7c65b34605e8beff46e1d7810ac7fbab301.jpg"
            },
            "876780": {
                "appid": 876780,
                "name": "Kronorite",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/876780/2f025e953bf73890dfbe45fa0410a3d87fecab0a.jpg"
            },
            "885570": {
                "appid": 885570,
                "name": "Nova-Life: Amboise",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/885570/369bbac0f0c947590db98cfd9e0a359bcb053b06.jpg"
            },
            "890180": {
                "appid": 890180,
                "name": "Ecchi Cards",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/890180/5e5e4e67329bac316f58d414c058e39d469f5c41.jpg"
            },
            "890710": {
                "appid": 890710,
                "name": "Ecchi Puzzle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/890710/e73ae82a0c567413119c7c84560826c392b856d2.jpg"
            },
            "894010": {
                "appid": 894010,
                "name": "Battle Of Worldviews",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/894010/5c47c7a0242f4b299fccb6a4b0dcf2b17c6a63f8.jpg"
            },
            "894060": {
                "appid": 894060,
                "name": "Watch",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/894060/1667f8d9c38fb2fe1736a8ae06c1b520c8952eda.jpg"
            },
            "911230": {
                "appid": 911230,
                "name": "Running Man 3D",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/911230/cfe49bcd04dc3da76f87056763edb875eccd1ab2.jpg"
            },
            "914260": {
                "appid": 914260,
                "name": "HALF DEAD 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/914260/55364aa297fee7c4786d255817479dd820d338b3.jpg"
            },
            "922130": {
                "appid": 922130,
                "name": "Land of Puzzles: Knights",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/922130/491840279e36617892d1eb8a02b6c49d6202d842.jpg"
            },
            "931360": {
                "appid": 931360,
                "name": "Land of Puzzles: Battles",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/931360/1c5241cda31290cc03bd7858a4d1096e7e97ca36.jpg"
            },
            "936800": {
                "appid": 936800,
                "name": "Professor Watts Memory Match: Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/936800/00c7dafdd18b19faf890f7a33a237d7ba3f0f5ee.jpg"
            },
            "949000": {
                "appid": 949000,
                "name": "Marble Combat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/949000/71febfeb28eff438e718996cb25a8b6260bad443.jpg"
            },
            "961210": {
                "appid": 961210,
                "name": "7-minute HOP",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/961210/633e723ff6a89be189ce23b661a11f3450138d34.jpg"
            },
            "979530": {
                "appid": 979530,
                "name": "Endless Maneuver",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/979530/301e9b21227d9f7aac4b7e8f47cdf33e8ffa5b83.jpg"
            },
            "986220": {
                "appid": 986220,
                "name": "Lost Islands",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/986220/56bc1579dd04ee4501ef6b20a69e34294350f758.jpg"
            },
            "1003070": {
                "appid": 1003070,
                "name": "Groomer",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1003070/17a722203f0a863257bf6d48fb445575732fe281.jpg"
            },
            "1007950": {
                "appid": 1007950,
                "name": "Birchian Flight Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1007950/6b4a61a15241d8a9b6dc966c35624727914b07bf.jpg"
            },
            "1026670": {
                "appid": 1026670,
                "name": "PanChira Concentration",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1026670/f8fd471d3e01ceed6ad29734cd44bc1a95902fa3.jpg"
            },
            "1030430": {
                "appid": 1030430,
                "name": "ARCADE",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1030430/368110ae739f62d9cadb55db10121dc3f748cefa.jpg"
            },
            "1033410": {
                "appid": 1033410,
                "name": "Fragsurf",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1033410/95b05f90558045dab0b34058fd68a685ec15d837.jpg"
            },
            "1067810": {
                "appid": 1067810,
                "name": "First Day",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1067810/b3e6965a05ee64ac09389d059acb7aa7f531f5fd.jpg"
            },
            "1070330": {
                "appid": 1070330,
                "name": "Russian Life Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1070330/41e1a7721ee76c3beab84b01f8fe8c83c9802a93.jpg"
            },
            "1073130": {
                "appid": 1073130,
                "name": "Rivals Squad",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1073130/a08ff7176460daddd81c0512cb63e4ca30fe1b76.jpg"
            },
            "1086410": {
                "appid": 1086410,
                "name": "Golf Around!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1086410/437a798f2051b748fed81921b2916af73b73f08c.jpg"
            },
            "1092140": {
                "appid": 1092140,
                "name": "Exit From",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1092140/79f624c960980d12a0d578d241bef8c9c55c677b.jpg"
            },
            "1097430": {
                "appid": 1097430,
                "name": "Book of Yog Idle RPG",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1097430/6174bbc1fbc78f0bebbd2c02ba16057701882e1b.jpg"
            },
            "1098130": {
                "appid": 1098130,
                "name": "Get Stuffed!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1098130/a4e0c0b321382f9d6a1b39c746ddf5793df85b14.jpg"
            },
            "1105130": {
                "appid": 1105130,
                "name": "Arcadius",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1105130/4b54af91c7151c5278d11f6ab7b6c9076f72649f.jpg"
            },
            "1107440": {
                "appid": 1107440,
                "name": "Last Warrior",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1107440/906ecf7751309595cd9ac5dcfa213e6cb773e6bf.jpg"
            },
            "1128980": {
                "appid": 1128980,
                "name": "Banana 2: Fruit",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1128980/9faffb436ab7dfab0020903d73bf504fb5ffd44c.jpg"
            },
            "1134150": {
                "appid": 1134150,
                "name": "X Wars Deluxe",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1134150/d5783bae9c8cc759aaf0f3d46392b4670ef2f711.jpg"
            },
            "1142220": {
                "appid": 1142220,
                "name": "Beat Aim",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1142220/281dba76d71ccf8b51a4ce7444c40ba9a838c350.jpg"
            },
            "1155580": {
                "appid": 1155580,
                "name": "Drone Wars",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1155580/f62014b4d7595b4fda6f203d941cf6bcb940c307.jpg"
            },
            "1156670": {
                "appid": 1156670,
                "name": "Balls!🤬🍆",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1156670/a12d2141e50a7b389da600ae05b6bf012804b36e.jpg"
            },
            "1163690": {
                "appid": 1163690,
                "name": "Wizards",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1163690/bfceb39cb0c20a6a5eeeefb6676c9f46cd4cc407.jpg"
            },
            "1177540": {
                "appid": 1177540,
                "name": "Fabergegg",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1177540/71bfb57894bf84b31ccdf751ad1c6720fa307082.jpg"
            },
            "1179010": {
                "appid": 1179010,
                "name": "Rollers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1179010/a6fbb6c0b6d044766b3fb5bbe192ac8ce778a119.jpg"
            },
            "1187920": {
                "appid": 1187920,
                "name": "Countrified",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1187920/de10727c9a027ce608bb2bf97256a58887e2ed77.jpg"
            },
            "1190990": {
                "appid": 1190990,
                "name": "Colormeleons",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1190990/bc3ebce0cd888e090bfa7a208459e08f5f8882eb.jpg"
            },
            "1203220": {
                "appid": 1203220,
                "name": "NARAKA: BLADEPOINT",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1203220/8055e7baa81ce2084d7daa42233983967956abb0.jpg"
            },
            "1209140": {
                "appid": 1209140,
                "name": "Peace Data",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1209140/f45152f3dc169f9288c0df3552ad65d6d949f482.jpg"
            },
            "1213530": {
                "appid": 1213530,
                "name": "Smerch Battle Arena",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1213530/aa905bef36a2579fd4aef23834da2c40c4c72ad3.jpg"
            },
            "1219480": {
                "appid": 1219480,
                "name": "Poly Squad",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1219480/6f3fabcf8dd9f375461ea77d9c4737074b0c49de.jpg"
            },
            "1265510": {
                "appid": 1265510,
                "name": "Machinist",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1265510/503bc2124b88ac3e7eada104be94723bf443c821.jpg"
            },
            "1280770": {
                "appid": 1280770,
                "name": "Redmatch 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1280770/a40efa7f154decf48622a25f8b4fe9b67929d7e3.jpg"
            },
            "1284150": {
                "appid": 1284150,
                "name": "Danger Zombies",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1284150/2165bb6364e25991cc7c8a57bc3efe72e6c0f3ae.jpg"
            },
            "1285870": {
                "appid": 1285870,
                "name": "Little Bunny",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1285870/dc529e60217a34b1a7bf51658abdfaf5bee00843.jpg"
            },
            "1297090": {
                "appid": 1297090,
                "name": "Stack Up (or dive trying)",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1297090/73e95140a110d6db9f448af8afbf2b96adb2a7dc.jpg"
            },
            "1303670": {
                "appid": 1303670,
                "name": "World of Art - learn with Jigsaw Puzzles",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1303670/4be9811725050bbf75342f103fd2e572de989418.jpg"
            },
            "1350560": {
                "appid": 1350560,
                "name": "Catch It",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1350560/35723a723b6b640bdb2e74b8cede8d9a26e4e120.jpg"
            },
            "1350570": {
                "appid": 1350570,
                "name": "Missile Tank",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1350570/f4ea59c52e2349af3623b1b12677973efd58853d.jpg"
            },
            "1353670": {
                "appid": 1353670,
                "name": "Throw It",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1353670/da31b8735cf8e5ccddbb8d757d4cddcd17d9818e.jpg"
            },
            "1362990": {
                "appid": 1362990,
                "name": "Waifu Collector",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1362990/3c9e580b1ae0856bf71aca54f65aa60f3b65ae1e.jpg"
            },
            "1371580": {
                "appid": 1371580,
                "name": "Myth of Empires",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1371580/f8358bf999cd47e53f226602cfb2b12e59eba23b.jpg"
            },
            "1389270": {
                "appid": 1389270,
                "name": "Don't Crash - The Political Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1389270/f113e62349c4310381510b8c8fba185754437537.jpg"
            },
            "1391070": {
                "appid": 1391070,
                "name": "Stallion Squad",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1391070/66e566b29c224a8e1b000fb197cd506f394bbb46.jpg"
            },
            "1400080": {
                "appid": 1400080,
                "name": "Pre-Strike",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1400080/7e52214b97a6f437f3ba8976ad067a50c1dfbc73.jpg"
            },
            "1403280": {
                "appid": 1403280,
                "name": "Struggle Offensive",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1403280/15af014e95b0a9869084404166689828050dcea2.jpg"
            },
            "1412190": {
                "appid": 1412190,
                "name": "BEACHED",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1412190/96f225bcf2b6de216dc0b3c77700c985df968ba5.jpg"
            },
            "1417420": {
                "appid": 1417420,
                "name": "Endless Furry Killer 2020",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1417420/786abefbb4bbee16d59ebaca4944c00c5b28d255.jpg"
            },
            "1427640": {
                "appid": 1427640,
                "name": "All Time Battle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1427640/f0a52bd30bcfccc91098ccfdf45d78fe514d14bb.jpg"
            },
            "1427760": {
                "appid": 1427760,
                "name": "RoboSquare",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1427760/b6d91bda39060102d285af9ea1459b9265d09e41.jpg"
            },
            "1448230": {
                "appid": 1448230,
                "name": "Avalom: Ancestral Heroes",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1448230/c2f251907f4a306396e5ac49e2933a33577687ad.jpg"
            },
            "1462860": {
                "appid": 1462860,
                "name": "Dots!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1462860/73eae17bcc383a96d06a16bddcfaee0a022e1bd8.jpg"
            },
            "1464540": {
                "appid": 1464540,
                "name": "Anime Collector: Evo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1464540/39bac717400906b112765e6ffc37013245e394aa.jpg"
            },
            "1480930": {
                "appid": 1480930,
                "name": "Monkey Split",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1480930/9817ac1e60854ca17ea3fc782251f9844228c67e.jpg"
            },
            "1488310": {
                "appid": 1488310,
                "name": "Renown",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1488310/691e016df9cb0f56725ceefe58f24159981b8189.jpg"
            },
            "1503400": {
                "appid": 1503400,
                "name": "Temporal Purge: Z",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1503400/180613cf0e09da5f6e9040ec8189c8b964c7e094.jpg"
            },
            "1506810": {
                "appid": 1506810,
                "name": "Poop",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1506810/4413d66573cfa13666389a092ff667d0294e48bc.jpg"
            },
            "1511410": {
                "appid": 1511410,
                "name": "Grass Cutters Academy - Idle Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1511410/b1493886797f3bd916de13b9dec3dd1d89b3fc6d.jpg"
            },
            "1513860": {
                "appid": 1513860,
                "name": "Raptor Territory",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1513860/f0c9143727e3796458e142a8466a707f812e5676.jpg"
            },
            "1520380": {
                "appid": 1520380,
                "name": "HALF DEAD 3",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1520380/140c10541e2a17d373bb4d0115302db2ae44dc41.jpg"
            },
            "1521580": {
                "appid": 1521580,
                "name": "Perfect Heist 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1521580/78a54aba83ed0dc7039b2f3afd232dfc41f79c44.jpg"
            },
            "1530440": {
                "appid": 1530440,
                "name": "Balance Ball",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1530440/3bffe0cde632dbfd123821a22827fdbcb076edcb.jpg"
            },
            "1541850": {
                "appid": 1541850,
                "name": "Endless Furry Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1541850/537460a32fe6f53bd1dd0bb8955efa64535a47dc.jpg"
            },
            "1557990": {
                "appid": 1557990,
                "name": "Retail Royale",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1557990/d27b6eae14c5def08b641519c33726ccfbcf89fc.jpg"
            },
            "1572120": {
                "appid": 1572120,
                "name": "Unblock Me Car",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1572120/02b0f5658e621f6092ce30c03d137abb5f892190.jpg"
            },
            "1575870": {
                "appid": 1575870,
                "name": "UpGun",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1575870/8710c07d892e9068e9f33019589b4bd4d2308584.jpg"
            },
            "1584830": {
                "appid": 1584830,
                "name": "Duck Creator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1584830/89e62476a163ce8d78edc814a6f6f2b19d5d35a2.jpg"
            },
            "1587070": {
                "appid": 1587070,
                "name": "Fruits",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1587070/ce72cd41c81367fa108f6a63596a039b0f334e85.jpg"
            },
            "1590030": {
                "appid": 1590030,
                "name": "Endless Furry Ping-Pong",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1590030/b4fde78fe994c9d1d05d4bc6cc3a32263371c074.jpg"
            },
            "1596950": {
                "appid": 1596950,
                "name": "Frog Fighters",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1596950/fbf40943f96cbece1ad4646c71e6d7aed8ea489f.jpg"
            },
            "1628760": {
                "appid": 1628760,
                "name": "Kawaii Neko Girls",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1628760/f84eebd0e3c337eee3e1cc3470600e3f03533f86.jpg"
            },
            "1635450": {
                "appid": 1635450,
                "name": "Longvinter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1635450/dfc64c88d8df08c4084871663c8bc0a324a4f73e.jpg"
            },
            "1644200": {
                "appid": 1644200,
                "name": "Now you can't see me",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1644200/0a059447a2dd752b0caecc58474f379e48a10d90.jpg"
            },
            "1651680": {
                "appid": 1651680,
                "name": "The Colorful Creature",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1651680/20852f10b1129061474a56937a0c1b77498c219a.jpg"
            },
            "1680550": {
                "appid": 1680550,
                "name": "Impact Point",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1680550/a40efd8ede5984278b5c56ab077962dc97dc6ba0.jpg"
            },
            "1706770": {
                "appid": 1706770,
                "name": "Mazing",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1706770/c5fd8a6b83ab39ed02bfd3cb1eb66e9db88515f5.jpg"
            },
            "1742110": {
                "appid": 1742110,
                "name": "Demon Lord: Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1742110/7e5f652b909e106693649203560385d99cacdccb.jpg"
            },
            "1743390": {
                "appid": 1743390,
                "name": "YetiFree",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1743390/9cc04692641922c80f012f4a5e0d7d17605aa722.jpg"
            },
            "1747430": {
                "appid": 1747430,
                "name": "Bomberpet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1747430/5aaf2bb9bd46d2367e9c1f33f0d92ef524da1537.jpg"
            },
            "1782210": {
                "appid": 1782210,
                "name": "Crab Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1782210/e1afdaf96f55771d1d5ea4c9692d0f707ab0110b.jpg"
            },
            "1809420": {
                "appid": 1809420,
                "name": "Shankaram: CODE REBORN",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1809420/41794b05f5f8371b2bd82510ac6bf1bed2bb2cac.jpg"
            },
            "1840660": {
                "appid": 1840660,
                "name": "Mad Adventures",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1840660/9c3e3bc154081fbf601ba693e19d0747e1ccc856.jpg"
            },
            "1845830": {
                "appid": 1845830,
                "name": "LewdTube Studio",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1845830/12da73494e81f2aecae02ffa668372b372a730e4.jpg"
            },
            "1855180": {
                "appid": 1855180,
                "name": "TBTE - The Button Tycoon Experience",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1855180/fc0439e4d047ee06c980e22c83c678ff029b00b1.jpg"
            },
            "1858710": {
                "appid": 1858710,
                "name": "Deep Russian Depression",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1858710/16f38474a29336d4a436e921ae680ea7f8c0132a.jpg"
            },
            "1859860": {
                "appid": 1859860,
                "name": "Party Bots",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1859860/8a5237f625aa8b1eea341fed1956ecd3faed7fbf.jpg"
            },
            "1862210": {
                "appid": 1862210,
                "name": "Dodge It! 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1862210/5b46267b12fc83b784e0bbfb803b479d6b4aa62b.jpg"
            },
            "1878170": {
                "appid": 1878170,
                "name": "Escapers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1878170/4d888786afc05115876d88a5a1ed4ff4b973180a.jpg"
            },
            "1882880": {
                "appid": 1882880,
                "name": "Multi Idle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1882880/1d52dd3c5d17ecae3102ce01fd58cab27f8e0225.jpg"
            },
            "1886120": {
                "appid": 1886120,
                "name": "Voice of Chernobyl",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1886120/bad6769f1f37feceb4a63472af135f62aae5ae4e.jpg"
            },
            "1893350": {
                "appid": 1893350,
                "name": "ULTRARUSH",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1893350/c2a3e9d7c82f4bd5c12d1d037b62041467d09d4e.jpg"
            },
            "1894470": {
                "appid": 1894470,
                "name": "Pandaty",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1894470/cadde1a2e062a673d68b37e39e3843c6787d794b.jpg"
            },
            "1904820": {
                "appid": 1904820,
                "name": "Prison Life",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1904820/2e2895de83d0c5dadba313542cc304d5f236db45.jpg"
            },
            "1922740": {
                "appid": 1922740,
                "name": "Crisis in the Kremlin: The Cold War",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1922740/56308b459c4eab003288c49678aa33f1f33767bb.jpg"
            },
            "1929530": {
                "appid": 1929530,
                "name": "Tanxl",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1929530/f72facaaa2fa38ccfd568bfad155ad1fc7ad35fd.jpg"
            },
            "1943710": {
                "appid": 1943710,
                "name": "Meth Master",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1943710/f1e484563cf348bfa4ac39dfe01d3c6d4968875c.jpg"
            },
            "1949740": {
                "appid": 1949740,
                "name": "Banana Shooter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1949740/3cb7f556be4f82352943d5d031d507c5ea647cd1.jpg"
            },
            "1959380": {
                "appid": 1959380,
                "name": "C&T",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1959380/f0092cc1d6a66258c97d5c92b110c37a39d7f37c.jpg"
            },
            "1980390": {
                "appid": 1980390,
                "name": "Neighbor Fight",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1980390/581bea640efaef95e5c6797d342046593c37f0dc.jpg"
            },
            "1980420": {
                "appid": 1980420,
                "name": "Rounds of Zombies",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1980420/e04e05a80b3fffbaca633c455bc494818796197f.jpg"
            },
            "1986390": {
                "appid": 1986390,
                "name": "Passed Out",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/1986390/147e405f28ed10b019dfc931526bffb1c2112b44.jpg"
            },
            "2006160": {
                "appid": 2006160,
                "name": "Single-handedly Challenge Ultimate World",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2006160/8cbff39c172f4455c25dd5ec0a495f367fd79a0d.jpg"
            },
            "2024950": {
                "appid": 2024950,
                "name": "Rally 9000",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2024950/c637543e168ffcb7744171d9931e7af53689e46f.jpg"
            },
            "2055500": {
                "appid": 2055500,
                "name": "Repetendium",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2055500/c1ff03bfb3b906916ccc4243718bde2575a7cb32.jpg"
            },
            "2084940": {
                "appid": 2084940,
                "name": "Mysterious School",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2084940/4c85207c656bd5187130aea950902e2e9684449b.jpg"
            },
            "2088330": {
                "appid": 2088330,
                "name": "F2D - Steer to persevere",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2088330/9fb9ce432b6e721ce0d4ca0e00d9eac5b6de9ad0.jpg"
            },
            "2092560": {
                "appid": 2092560,
                "name": "Runscore",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2092560/fa3c1079729e856b5de2caa1068fc3ad15f52833.jpg"
            },
            "2124390": {
                "appid": 2124390,
                "name": "Flagi",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2124390/543cffc730ce7ce966714127bae642a42637bdb1.jpg"
            },
            "2125160": {
                "appid": 2125160,
                "name": "Prison Life 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2125160/8b045e727a293ae6ca60c1b1c6de30e9d7110712.jpg"
            },
            "2126790": {
                "appid": 2126790,
                "name": "HAXWARE COMGAM",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2126790/4025d8e4df5d41fc876efeb9cdb2dfeea34f469f.jpg"
            },
            "2142370": {
                "appid": 2142370,
                "name": "King Of Water",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2142370/7e334524bd3ef020b18bd091d16b693d5303223f.jpg"
            },
            "2150950": {
                "appid": 2150950,
                "name": "Paranormal Observation",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2150950/55d39b5957bccca58f5c64fdaf5895533a4e85cd.jpg"
            },
            "2154190": {
                "appid": 2154190,
                "name": "Stellar Fight",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2154190/432f98738a446957618d1d06ac172ea21b548549.jpg"
            },
            "2169000": {
                "appid": 2169000,
                "name": "TRACHI – ANARCHY",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2169000/ea7c0f5cc050f09e9d1c6a78e8720da104b76a54.jpg"
            },
            "2172630": {
                "appid": 2172630,
                "name": "Joy Flight",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2172630/072c42aef134ad2aa56ba7d59cf9cde06f0a2ede.jpg"
            },
            "2175780": {
                "appid": 2175780,
                "name": "Dominance",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2175780/def4599ddaa0ab8de3b8bd30c1010222dffe8488.jpg"
            },
            "2180890": {
                "appid": 2180890,
                "name": "Bunny Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2180890/03a493a9dcae67c2d90b6ac4c771837d55462ae4.jpg"
            },
            "2184560": {
                "appid": 2184560,
                "name": "DeadHex",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2184560/ec3c8d6360186329c461a6ee55c9b4caa3c5f4a1.jpg"
            },
            "2188670": {
                "appid": 2188670,
                "name": "After Dark",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2188670/84ee90cc2c042e9aefaeb794e9d27910894da7ea.jpg"
            },
            "2202770": {
                "appid": 2202770,
                "name": "Pizza Hero",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2202770/92f9f64fc7d1a203665e8c94981368a54ae5f473.jpg"
            },
            "2205600": {
                "appid": 2205600,
                "name": "Ojiv",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2205600/3a34ee21d7e37e841bc36dfdaf32cb3dca8518f0.jpg"
            },
            "2214170": {
                "appid": 2214170,
                "name": "Wyoming Winter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2214170/364ad090550368e456d77eb837b01334ea872d39.jpg"
            },
            "2218460": {
                "appid": 2218460,
                "name": "Bunny Guys!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2218460/ccdf521a210177005f1af13603930b15df7ab1fe.jpg"
            },
            "2242090": {
                "appid": 2242090,
                "name": "Midnight Alert",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2242090/dfc37c993886ad2d0a42e0c33243be640724313a.jpg"
            },
            "2249700": {
                "appid": 2249700,
                "name": "Bonfire And Tail",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2249700/18c3732abcd65fb983a99eee25c2ed8c47e60db2.jpg"
            },
            "2251380": {
                "appid": 2251380,
                "name": "Escape From Russia: Mobilization",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2251380/7dd99ac09b9461b0add7370b209bb202ac8f7dc1.jpg"
            },
            "2257910": {
                "appid": 2257910,
                "name": "Project Zero",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2257910/aa1feeb634f3aa8dc3328b441fa110a0ab1ab89f.jpg"
            },
            "2266190": {
                "appid": 2266190,
                "name": "finland corruption simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2266190/88394244f090dbbd7230f13efc93bec002e9ccbc.jpg"
            },
            "2267870": {
                "appid": 2267870,
                "name": "Stewart The Fox",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2267870/069f37fea0e7311423655c18b05bf7e00485fd69.jpg"
            },
            "2271320": {
                "appid": 2271320,
                "name": "Dodge It! Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2271320/782108c64a07591019c11f772daf27bdd14e7254.jpg"
            },
            "2285150": {
                "appid": 2285150,
                "name": "The Front",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2285150/b7b36c7cbae2ce11ad2551e99e7f851cf9d5817d.jpg"
            },
            "2288310": {
                "appid": 2288310,
                "name": "Five Nights at Tinky's",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2288310/499375fec2711edc35671fa09a22d55ce1f07451.jpg"
            },
            "2306590": {
                "appid": 2306590,
                "name": "Apewar",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2306590/2d6e3f12f17136f228f5af384e16fecd081ec005.jpg"
            },
            "2336720": {
                "appid": 2336720,
                "name": "Greed of Man",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2336720/303aef316e016b37875a2e7e89996d1309ae4182.jpg"
            },
            "2347910": {
                "appid": 2347910,
                "name": "Seal: WHAT the FUN",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2347910/ca2cf875497cbefe9f3aca2d0170d43c8ef37f37.jpg"
            },
            "2352810": {
                "appid": 2352810,
                "name": "Diggy Diggy Dwarf",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2352810/efe4d8e356888e04fe45a1bc74599346180caf0c.jpg"
            },
            "2373450": {
                "appid": 2373450,
                "name": "Watermelon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2373450/8fd59ef719136f3d9b8f28ec84ff114b38c67838.jpg"
            },
            "2373990": {
                "appid": 2373990,
                "name": "Solo Leveling: ARISE OVERDRIVE",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2373990/af61c5a19e582bacaa73cb7b50f448266ad1c441.jpg"
            },
            "2376170": {
                "appid": 2376170,
                "name": "Hamster Combat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2376170/e483432efc595e2f7c968ec64d0e67f11abd0a29.jpg"
            },
            "2386560": {
                "appid": 2386560,
                "name": "Carnage Cuisine",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2386560/2f2764a93ee0ff5d7057eb5c3f08d773317d76b5.jpg"
            },
            "2390260": {
                "appid": 2390260,
                "name": "Topple Tactics",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2390260/eef3959f8d04c79f878e4efc31168f6df508b6e2.jpg"
            },
            "2407300": {
                "appid": 2407300,
                "name": "Asteroids ++",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2407300/7eab43b4a9b834bc4e1bc0de7f4865e58728e05b.jpg"
            },
            "2407780": {
                "appid": 2407780,
                "name": "Gus Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2407780/00ff110d271a346dfd0bf4a696cf66895fd8175e.jpg"
            },
            "2408310": {
                "appid": 2408310,
                "name": "CAT",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2408310/fd6182f59616c94f57ab9c5b94005ae112165c00.jpg"
            },
            "2414190": {
                "appid": 2414190,
                "name": "You Must Become A Lich",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2414190/14245e39039c15616417b22b10e9f46507860b66.jpg"
            },
            "2427700": {
                "appid": 2427700,
                "name": "Backpack Battles",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2427700/852629f282e0dfc3e12da56ed5692043665cf9d3.jpg"
            },
            "2462430": {
                "appid": 2462430,
                "name": "Rogue Slots",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2462430/4384275e7134dbbf5c58296a11bb69bc43f5dd78.jpg"
            },
            "2487680": {
                "appid": 2487680,
                "name": "Burger Kombat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2487680/68240733794b7e5d0ac7adf09ab1560a7d1fdd97.jpg"
            },
            "2504090": {
                "appid": 2504090,
                "name": "Heroes of Valor",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2504090/c23abd78568dc683a82ce776c9f024e5d5909b1b.jpg"
            },
            "2504460": {
                "appid": 2504460,
                "name": "CSOL",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2504460/c8f8e8dd9de1b7bfef85efb272b3327b405dca20.jpg"
            },
            "2551020": {
                "appid": 2551020,
                "name": "One-armed robber",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2551020/810402b02588c37cc459b1a39896ab9377ba616a.jpg"
            },
            "2578820": {
                "appid": 2578820,
                "name": "Bombabomb!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2578820/8de30306cca290084baaeb06041256acbe14d7d6.jpg"
            },
            "2585860": {
                "appid": 2585860,
                "name": "Ruins To Fortress",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2585860/0d5317332853edff323df75a7b0ad51106f78d83.jpg"
            },
            "2587950": {
                "appid": 2587950,
                "name": "Isekai Hero",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2587950/07c3f7a767f65d7a29def3a91bd66cf319104b4e.jpg"
            },
            "2595860": {
                "appid": 2595860,
                "name": "Hitler is my crush",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2595860/9874e1552bb959343c8c2d3b39b9985a9fbcefc0.jpg"
            },
            "2602010": {
                "appid": 2602010,
                "name": "MechDrachen",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2602010/a939eccf37bb69c794882bc3745b2dd1014afdd2.jpg"
            },
            "2618710": {
                "appid": 2618710,
                "name": "Spaceport Trading Company",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2618710/47ce25289745824eb54289e0a9e6d2a6517ab7f3.jpg"
            },
            "2625420": {
                "appid": 2625420,
                "name": "Drive Beyond Horizons",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2625420/bfac1c95aea4dab62c5be349efe3210260ab4058.jpg"
            },
            "2631240": {
                "appid": 2631240,
                "name": "Grog",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2631240/86d405840a67ac3431f7cc8b13e5609dd638270d.jpg"
            },
            "2641180": {
                "appid": 2641180,
                "name": "The Rubro Rose's Castle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2641180/e8b3817cb797b1792feb7eb9558dd4c64e8c85b0.jpg"
            },
            "2656740": {
                "appid": 2656740,
                "name": "Endless Furry TD",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2656740/1996f2aec7b9906377a7839adaffce682636c188.jpg"
            },
            "2667970": {
                "appid": 2667970,
                "name": "100 Asian Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2667970/7c30a09d2894f26423426e713428b1636e57425d.jpg"
            },
            "2686690": {
                "appid": 2686690,
                "name": "Suika Shapes",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2686690/6bc6e722d4ea81d0ce9afe4df4472245a06d43be.jpg"
            },
            "2699240": {
                "appid": 2699240,
                "name": "Zomcats Invasion",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2699240/96c19ec062652265593541107acc3cfbb3a5c31b.jpg"
            },
            "2716030": {
                "appid": 2716030,
                "name": "Poly Plaza",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2716030/3d60c410bc3b700138a02aab962e41a99eba9356.jpg"
            },
            "2732980": {
                "appid": 2732980,
                "name": "Capybara: The story of Sisyphus",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2732980/1149cdb555f835e03fb0dddda1760986474536ad.jpg"
            },
            "2744880": {
                "appid": 2744880,
                "name": "Climber Animals: Together",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2744880/d61fbdf2a35e03754c842dbf57a0a0bae69baa2c.jpg"
            },
            "2755450": {
                "appid": 2755450,
                "name": "Aim Down Screen",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2755450/47ca7b71a5796b9dc88cbfd494ee439c98a66091.jpg"
            },
            "2773280": {
                "appid": 2773280,
                "name": "ANEURISM IV",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2773280/b1eeb415c1b44677b667de93549594d313e78a8b.jpg"
            },
            "2776480": {
                "appid": 2776480,
                "name": "ZomBay",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2776480/d7ad73c9155e84cf00c846f5369906b232726dc0.jpg"
            },
            "2782530": {
                "appid": 2782530,
                "name": "Shrimp.io",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2782530/aca9752f719b8d2b5203d1d4e96aa0fb1299e0c7.jpg"
            },
            "2784840": {
                "appid": 2784840,
                "name": "EGG",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2784840/b580f1f36b0b12cc937344858f03e25254573376.jpg"
            },
            "2794860": {
                "appid": 2794860,
                "name": "Grow a Carrot",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2794860/2953662fbe6dfe0a13f653a7a246cda8cef478c0.jpg"
            },
            "2796010": {
                "appid": 2796010,
                "name": "Party Club",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2796010/a80c96dde162ef5ed25704384b6e312b6b6cddf9.jpg"
            },
            "2799360": {
                "appid": 2799360,
                "name": "iZolated",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2799360/fda5230dfe8655eb38641b60e3cf9c5157bc5ec5.jpg"
            },
            "2808270": {
                "appid": 2808270,
                "name": "Buckshot With Friends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2808270/89e6a6f26b6b3bb8252797eac6a9e215a470b26c.jpg"
            },
            "2811500": {
                "appid": 2811500,
                "name": "UAV Operator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2811500/76dc30e019b0af4bbadcf2e51119702eba3e3b4a.jpg"
            },
            "2826540": {
                "appid": 2826540,
                "name": "Invaders Tower Defense Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2826540/277e873333f23f02feaf16d4bdf93307fcbeb369.jpg"
            },
            "2827560": {
                "appid": 2827560,
                "name": "100 Romantic Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2827560/3223ef9174bebb567d926f547f5385e628749b3e.jpg"
            },
            "2845250": {
                "appid": 2845250,
                "name": "100 Istanbul Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2845250/a4a17f61e07814df3dfb46f414b5c043ae36c93d.jpg"
            },
            "2845270": {
                "appid": 2845270,
                "name": "100 Aliens Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2845270/082756d06d9475c032c5199d2a189845d258081f.jpg"
            },
            "2854290": {
                "appid": 2854290,
                "name": "100 Space Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2854290/1fe5d6ef8171320a91c98123a006e3b27078c00e.jpg"
            },
            "2857580": {
                "appid": 2857580,
                "name": "God of fortune",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2857580/07447bb59f52707f7996005b85264d4a28e7f53b.jpg"
            },
            "2863000": {
                "appid": 2863000,
                "name": "The Hamster",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2863000/915dfda1a668f8461b1190588a2e371182e340e1.jpg"
            },
            "2882870": {
                "appid": 2882870,
                "name": "Doll Impostor",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2882870/12884d58bf4e77e9d3b726a687dae1494c2b98b8.jpg"
            },
            "2886660": {
                "appid": 2886660,
                "name": "Mokoko X: The First Date",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2886660/ad3ea896cd7e33dd9ec8ca7cfec00f43107b9ae4.jpg"
            },
            "2923300": {
                "appid": 2923300,
                "name": "Banana",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2923300/95e84fe8416438b23f3ddf850f85f3a2ca7eba83.jpg"
            },
            "2932930": {
                "appid": 2932930,
                "name": "100 Korea Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2932930/e89dfb79b26dfdbd47af91ea45bc5c5f6f7a9672.jpg"
            },
            "2936160": {
                "appid": 2936160,
                "name": "Pyramid Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2936160/c0dff276c653a620077994acacbb703d99743456.jpg"
            },
            "2953230": {
                "appid": 2953230,
                "name": "Pixel Paint Together",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2953230/b73ca905d0bc71670d475ea387261a16c44bd2fb.jpg"
            },
            "2957110": {
                "appid": 2957110,
                "name": "Fantasy Online 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2957110/b188d88ee2dc11cd3633e6137b531aa7024da283.jpg"
            },
            "2962300": {
                "appid": 2962300,
                "name": "Royal Quest Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2962300/c2df557759a85afae63f35337bf64d1d592b1c98.jpg"
            },
            "2963550": {
                "appid": 2963550,
                "name": "Game of Fate: Chasing Through Time",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2963550/329723b1e1fc8132948f1e7b3761635dfa11d2d1.jpg"
            },
            "2965660": {
                "appid": 2965660,
                "name": "PILGRIM",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2965660/b94438a985ef559cfc0a651b7ed8a66e7bb569df.jpg"
            },
            "2968430": {
                "appid": 2968430,
                "name": "Beer Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2968430/522f6e4bceb621dbf5f7c33fbe69181ce54029b9.jpg"
            },
            "2977660": {
                "appid": 2977660,
                "name": "Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2977660/e08134b51d0af920c18a75627a84ffc12dd9cf71.jpg"
            },
            "2986340": {
                "appid": 2986340,
                "name": "Flood",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2986340/4a2152e586c0289cbf43caddfee0b55e1ddbc401.jpg"
            },
            "2987860": {
                "appid": 2987860,
                "name": "Rock the Islands",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2987860/460e162b2f6ebce1889234ca24f6ac31898c858d.jpg"
            },
            "2989720": {
                "appid": 2989720,
                "name": "Item Tower",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2989720/81dfefe5e34c0dea2c7c018eaa8600bc487fc708.jpg"
            },
            "2989820": {
                "appid": 2989820,
                "name": "Pocket Waifu: Desktop Pet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2989820/8aad02218becce5da8408540f497b0c9017e1cc6.jpg"
            },
            "2996990": {
                "appid": 2996990,
                "name": "Flag Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/2996990/3a456e34650848a01f36eb5178ed31278b713c8d.jpg"
            },
            "3013470": {
                "appid": 3013470,
                "name": "Bananametr",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3013470/d93b843af71ecbb1d78aa0d2f7da2e5dce43d8b0.jpg"
            },
            "3015610": {
                "appid": 3015610,
                "name": "Cucumber",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3015610/4f83f5811ce8cccbaea850541d367bbb2da74e38.jpg"
            },
            "3017120": {
                "appid": 3017120,
                "name": "Egg Surprise",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3017120/07bada070978ca82c38e6efcced9ef8aa7fdfaaa.jpg"
            },
            "3022640": {
                "appid": 3022640,
                "name": "Loud Run",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3022640/7d4ad0412b2e54ac98024434e82465b756be608e.jpg"
            },
            "3022740": {
                "appid": 3022740,
                "name": "Heart Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3022740/33223fc9ef2945603bdaf50021b467f198d3e01a.jpg"
            },
            "3037060": {
                "appid": 3037060,
                "name": "100 Waiting Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3037060/3329a4bde8c27d9254f665018e37dc0a408aa668.jpg"
            },
            "3037410": {
                "appid": 3037410,
                "name": "Fish Idle 2: Underwater Mystery",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3037410/a08956e9225968fa9ae4b949450966a0b5e21d3b.jpg"
            },
            "3046430": {
                "appid": 3046430,
                "name": "Hamster",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3046430/a34de4fb56a66dea2dfe59c5d945b30ab08d022c.jpg"
            },
            "3047030": {
                "appid": 3047030,
                "name": "Tapple",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3047030/7274c94092c358d4d668818590bd7c970072817e.jpg"
            },
            "3048820": {
                "appid": 3048820,
                "name": "Raspberry",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3048820/33895c3df6f33e51a63fe28bcf3ab49f84b873a7.jpg"
            },
            "3050010": {
                "appid": 3050010,
                "name": "Platform Control",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3050010/8c5363a5b778606ca889d65c052423f689d361e2.jpg"
            },
            "3050630": {
                "appid": 3050630,
                "name": "Melon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3050630/4550759873758c79bdf8382bb296d4c361412252.jpg"
            },
            "3054490": {
                "appid": 3054490,
                "name": "Shrimp",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3054490/6e2c7cfb72112df254e512f1dc281fe87b311ab4.jpg"
            },
            "3055390": {
                "appid": 3055390,
                "name": "Giraffe",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3055390/b756189c31c6c32228fe286721389886d9893b0e.jpg"
            },
            "3056370": {
                "appid": 3056370,
                "name": "Honey Peach Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3056370/2e37de14477271f85d299bfe9b9dfacb6908efe9.jpg"
            },
            "3056600": {
                "appid": 3056600,
                "name": "Apple Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3056600/d299c2c5c9d023e12717abd7ab2413cd8aba9473.jpg"
            },
            "3056640": {
                "appid": 3056640,
                "name": "I Have More Hours Than You",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3056640/c0df6acdfab1235a667cb32d4dca8a2c8c1d7cda.jpg"
            },
            "3057390": {
                "appid": 3057390,
                "name": "Banana Monkeys",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3057390/f4e76cdb873de16ec674481d8494e9bbb3403357.jpg"
            },
            "3057850": {
                "appid": 3057850,
                "name": "Milk",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3057850/8f8e3595b935ca823a3521edbbcdd1914fa1a7a1.jpg"
            },
            "3057940": {
                "appid": 3057940,
                "name": "Ducks",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3057940/0404bf21d19d92d911b55f2992dc7e9eae2505f4.jpg"
            },
            "3058030": {
                "appid": 3058030,
                "name": "WEEB",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3058030/41b4be459404ab82e3c80dc8cb70fccc56a5eadc.jpg"
            },
            "3058500": {
                "appid": 3058500,
                "name": "Cucumber",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3058500/3daea734df37fe22aa84c6868d269d2f1f9131de.jpg"
            },
            "3058700": {
                "appid": 3058700,
                "name": "Banana Cat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3058700/521bc2459e695f6f4b0ad25235accfa28d2195c5.jpg"
            },
            "3058790": {
                "appid": 3058790,
                "name": "Diamond",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3058790/850b068a59d76e5f9cbe4b7b8ee0ca08405b0168.jpg"
            },
            "3058800": {
                "appid": 3058800,
                "name": "Orange",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3058800/7bd2972d721c710d6c89a266408e46d55dc4042b.jpg"
            },
            "3059220": {
                "appid": 3059220,
                "name": "Watermelon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3059220/d6b78d02d1e4a33bff86b343c6848d9f0a708750.jpg"
            },
            "3059300": {
                "appid": 3059300,
                "name": "DOG",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3059300/c5b9ff117fd7520af418f411b2984463872e1291.jpg"
            },
            "3059750": {
                "appid": 3059750,
                "name": "Cock",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3059750/ddf65625192cb30a8e0c4e1ff6a22b73e4ab825d.jpg"
            },
            "3059840": {
                "appid": 3059840,
                "name": "Car Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3059840/562f10af3133c7c9bbc4bf1384ddce65e1796248.jpg"
            },
            "3060080": {
                "appid": 3060080,
                "name": "Peach",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3060080/70c7afcf47af3a19f41ca71f06f47c8571de27db.jpg"
            },
            "3060200": {
                "appid": 3060200,
                "name": "Dogs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3060200/8627d7e5e41fe05ea674b1ebe69c14407c1c0353.jpg"
            },
            "3060300": {
                "appid": 3060300,
                "name": "POOP",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3060300/d565547e24c727a7965e885141cfa13caee6ece5.jpg"
            },
            "3061500": {
                "appid": 3061500,
                "name": "Mob Trader",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3061500/5a1716a69fbe3edd7559422076b442d6d080cee5.jpg"
            },
            "3061650": {
                "appid": 3061650,
                "name": "Frogs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3061650/2f504f09bac2eb4c2cbb0d984ade8b3f028a65a9.jpg"
            },
            "3062030": {
                "appid": 3062030,
                "name": "Idle Kitties Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3062030/400081b3bc99417951ed9c494b7071436dcd4c9a.jpg"
            },
            "3062410": {
                "appid": 3062410,
                "name": "Pizzeria",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3062410/aba9279a4fba467c17b19b06359fa5cf340f0593.jpg"
            },
            "3062580": {
                "appid": 3062580,
                "name": "Avocado",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3062580/0c3afbc7a27262e9e8621aa296a258db7703ed38.jpg"
            },
            "3062750": {
                "appid": 3062750,
                "name": "DUCKS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3062750/a578863b2cd9c77b40e62d316f574494af7ba1f8.jpg"
            },
            "3063130": {
                "appid": 3063130,
                "name": "Coconut",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3063130/16bde8b79cbd839096e0553b386a6a46f8523dbc.jpg"
            },
            "3064010": {
                "appid": 3064010,
                "name": "Pickle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3064010/290d68e4a53b5b4c453859171a8a880c9dfed624.jpg"
            },
            "3064160": {
                "appid": 3064160,
                "name": "SPINNERS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3064160/155d3aed46bd2a1c88303d85c6edb967351012f3.jpg"
            },
            "3064270": {
                "appid": 3064270,
                "name": "Letters",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3064270/af1256a0e5a43fc211407e56b7ab644349dfff1b.jpg"
            },
            "3064610": {
                "appid": 3064610,
                "name": "Rod Roll",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3064610/65628d56e7ba35f3a03d42182dc20508dbcd5e08.jpg"
            },
            "3064950": {
                "appid": 3064950,
                "name": "Crazy Corn",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3064950/ebd79fc8237700cef4ad025507b60062fe275cd0.jpg"
            },
            "3065090": {
                "appid": 3065090,
                "name": "Meh",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3065090/d86a0954e0c2e4a62966d0fd12cbbe3b9311745e.jpg"
            },
            "3065860": {
                "appid": 3065860,
                "name": "Coconut",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3065860/35d662b92cb635983e5251979fc767b45c1c12b3.jpg"
            },
            "3065920": {
                "appid": 3065920,
                "name": "Black Myth: Heaven",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3065920/535ac0df38c81e1234176009def95b90ab448111.jpg"
            },
            "3066120": {
                "appid": 3066120,
                "name": "KONCHI",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3066120/b7c17ce981b66ef23338890f3abe5f9e293f0fc6.jpg"
            },
            "3066230": {
                "appid": 3066230,
                "name": "Crypto Skoof Tycoon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3066230/66aebf7d919d293f6dabf07128dc6fc85748ff84.jpg"
            },
            "3066320": {
                "appid": 3066320,
                "name": "Seeds",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3066320/bfed858712418230e2b9ab16c63bf96f5e808c04.jpg"
            },
            "3066470": {
                "appid": 3066470,
                "name": "Apple Clicker!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3066470/6bbaa15611bc29635649c673a0f8cf96e223e7af.jpg"
            },
            "3066830": {
                "appid": 3066830,
                "name": "Lemon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3066830/8c8de68e86ea89a8d1a8b2dd8ded9254c689d34f.jpg"
            },
            "3067050": {
                "appid": 3067050,
                "name": "Pug'llector",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3067050/240a5de502e650f146dc3c1c6c61e1657a01c5aa.jpg"
            },
            "3067650": {
                "appid": 3067650,
                "name": "Tiny Dino: Royale",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3067650/48c6dd8fd441f4bca88574251bfc4629c43d000e.jpg"
            },
            "3067770": {
                "appid": 3067770,
                "name": "BUTT",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3067770/67eb0923a18466af6eab25d309044f8fcb257d27.jpg"
            },
            "3068100": {
                "appid": 3068100,
                "name": "Gold",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3068100/5ca733a83cf589fc14fbbcc496b0174ba08698ef.jpg"
            },
            "3068320": {
                "appid": 3068320,
                "name": "Pizza Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3068320/005f9378459d0d7d78219befdc23b97d301d4bd3.jpg"
            },
            "3069470": {
                "appid": 3069470,
                "name": "Dollar",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069470/2f0edd150befd693607bf60b5f05fe80fd80b55c.jpg"
            },
            "3069530": {
                "appid": 3069530,
                "name": "Oh, honey! Anime clicker!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069530/d47188a03c2baa45d8d42b96c97239c428c888c3.jpg"
            },
            "3069620": {
                "appid": 3069620,
                "name": "Dog",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069620/79723a1dc054a2774ea35a6acd9a4aee9a6e3b2d.jpg"
            },
            "3069860": {
                "appid": 3069860,
                "name": "Kawaii Slime",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069860/2e4b6b902fa7b78ee6311407dc35e2e370337562.jpg"
            },
            "3069890": {
                "appid": 3069890,
                "name": "Alon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069890/eed9c844491ce4f1ad0b1f35444c4496eec806e1.jpg"
            },
            "3069990": {
                "appid": 3069990,
                "name": "RantCPU Clickbait",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3069990/bea019b4017ac125e1618510db6a69773c269bd6.jpg"
            },
            "3070180": {
                "appid": 3070180,
                "name": "Aubergine",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070180/ffce349721c297abaaf33a9a84c609892f5dabf9.jpg"
            },
            "3070310": {
                "appid": 3070310,
                "name": "Tiny Fishing Club",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070310/7acbd4198130fb687a6fbd1dc6c94fc36a8e095f.jpg"
            },
            "3070330": {
                "appid": 3070330,
                "name": "Croissant",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070330/8c8f3b1f8997375ab443cd73f4d0ae37214eda4a.jpg"
            },
            "3070500": {
                "appid": 3070500,
                "name": "Coin",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070500/54ea5a54c36f1e7409d77125b72ca0c285997951.jpg"
            },
            "3070830": {
                "appid": 3070830,
                "name": "MOANera",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070830/660aea8beba60c6ac7bceaaea8a56f33f55bb83c.jpg"
            },
            "3070890": {
                "appid": 3070890,
                "name": "Clothing",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070890/cd810e4ae4a9d6774e1becc19b9e54b22a16c58b.jpg"
            },
            "3070920": {
                "appid": 3070920,
                "name": "Eggplant",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3070920/4a7ceb3c3b79e3cc39e2c5180ec6cfb29350e9dc.jpg"
            },
            "3071010": {
                "appid": 3071010,
                "name": "Collectibles!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3071010/6959acbd36bcc105862882bb0319c5a638fc29f4.jpg"
            },
            "3071740": {
                "appid": 3071740,
                "name": "Box Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3071740/7b7557ce396b577ce6f9b0be00f56011997e42d3.jpg"
            },
            "3072000": {
                "appid": 3072000,
                "name": "Literally Just Pixels On A Screen",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3072000/b52ffc0725cb7001d723f4c98f4ecf225ef7b5a7.jpg"
            },
            "3072100": {
                "appid": 3072100,
                "name": "Lemon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3072100/0a52194aa03b935e15966bf28861835324cdef3c.jpg"
            },
            "3073460": {
                "appid": 3073460,
                "name": "Broccoli",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3073460/1b594812327340ec556275b6614b97dc88031a44.jpg"
            },
            "3073680": {
                "appid": 3073680,
                "name": "Fish",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3073680/2169c04e654534107d790076fff4aa8674706420.jpg"
            },
            "3074090": {
                "appid": 3074090,
                "name": "Click the Chick",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3074090/ea933d59db10886a25ae490002b6f41bfdceac2f.jpg"
            },
            "3074340": {
                "appid": 3074340,
                "name": "VHS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3074340/1b94265e6900997ea03dabf3da99a0c34b9027c9.jpg"
            },
            "3075690": {
                "appid": 3075690,
                "name": "Pudding",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3075690/a2a9143e816fd66b09d168164d92be53ad187828.jpg"
            },
            "3075700": {
                "appid": 3075700,
                "name": "CoinForge",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3075700/0359f00840e3ed149322c83a5ef3adabb135cab3.jpg"
            },
            "3076110": {
                "appid": 3076110,
                "name": "Fruits & Vegetables",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3076110/60de7c4a2ed2b23f42c3cd85aab8af9df34cd452.jpg"
            },
            "3076350": {
                "appid": 3076350,
                "name": "Pixel Collector",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3076350/9c7658318b721a29527a09efc9e339e631b115c8.jpg"
            },
            "3076520": {
                "appid": 3076520,
                "name": "Dog",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3076520/11d4445e0be523d64e3daf0d11c08ff85f01fac0.jpg"
            },
            "3077030": {
                "appid": 3077030,
                "name": "Desktop Pets",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077030/25ef14afcce1460008b7beae11b6ce7621687f49.jpg"
            },
            "3077280": {
                "appid": 3077280,
                "name": "Just Pizza",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077280/660cd122da4e11ec5b78025ebd0d40b98e871739.jpg"
            },
            "3077360": {
                "appid": 3077360,
                "name": "Eggz - Collectible Eggs Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077360/9982c39de4b2616921b31c2add9cb6901b9575b1.jpg"
            },
            "3077710": {
                "appid": 3077710,
                "name": "Dice",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077710/d4157c8a34936100038b24b3c32b530efc1c72e6.jpg"
            },
            "3077780": {
                "appid": 3077780,
                "name": "Pupa",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077780/a63e24c87ddfe7e1db09c63f7c027cfb9de26bce.jpg"
            },
            "3077790": {
                "appid": 3077790,
                "name": "Banagine",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3077790/0d4bbb1f6d202bac4d09b5ed30a0ea6cd27ced68.jpg"
            },
            "3078390": {
                "appid": 3078390,
                "name": "CORN",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3078390/b4739863d56e1ccd027a64294ae68f3011411a8e.jpg"
            },
            "3079150": {
                "appid": 3079150,
                "name": "GuiGui",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3079150/daedc64ceec950fc1ada3630ee9b98a81ae5d384.jpg"
            },
            "3080790": {
                "appid": 3080790,
                "name": "Muggo Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3080790/f440edacd387ebe5ab8e359092fc5f9e0afb5f41.jpg"
            },
            "3082960": {
                "appid": 3082960,
                "name": "ICE!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3082960/442c760bfb15e4ead34edd5910c28aee77076946.jpg"
            },
            "3083090": {
                "appid": 3083090,
                "name": "Coins",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3083090/5ac2706b72f2bee71683c241fb0cd1dbd9df8533.jpg"
            },
            "3083200": {
                "appid": 3083200,
                "name": "Cats-Shaped",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3083200/9bf21b5769ad3dc36511dff2c583f3d82ffa4ad9.jpg"
            },
            "3083270": {
                "appid": 3083270,
                "name": "Dogs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3083270/a28272b4cec544a2da6aa1afd93d961c3b57b306.jpg"
            },
            "3083880": {
                "appid": 3083880,
                "name": "Too Angry To Die",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3083880/a3b22311a4e8f5c60f6b60662007215af0fdfbce.jpg"
            },
            "3084590": {
                "appid": 3084590,
                "name": "Banana Girls",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3084590/4c92c1a4ef96cdb49885fae867ff0a7930cbf989.jpg"
            },
            "3084990": {
                "appid": 3084990,
                "name": "Crypto Rush",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3084990/dbb8f079dfc4f7f430a9ac55cfe3f7e3297a17f7.jpg"
            },
            "3085950": {
                "appid": 3085950,
                "name": "Banana-Shaped",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3085950/f046c30c1915336ec97b7ccb36acb19438a6875b.jpg"
            },
            "3088770": {
                "appid": 3088770,
                "name": "Fish",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3088770/eb0c19d017f25d95992a727e0b5c6bd3b86ec259.jpg"
            },
            "3088990": {
                "appid": 3088990,
                "name": "Pets",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3088990/222aa630101ff22f13455fcd7a56eab41162c343.jpg"
            },
            "3089760": {
                "appid": 3089760,
                "name": "Fable Grove",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3089760/1dd39f17fac02a5128423714331536bb955234da.jpg"
            },
            "3090790": {
                "appid": 3090790,
                "name": "GibblePETS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3090790/d1982dce80556e426d40ed14f114bcb565360dd6.jpg"
            },
            "3090870": {
                "appid": 3090870,
                "name": "Greengrocer's",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3090870/84addeccb19510821de55eca7bb46afd30575ee5.jpg"
            },
            "3090990": {
                "appid": 3090990,
                "name": "Phat Phrog Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3090990/9030d7dab42cfd95e18a2806f6d750fcb23addbb.jpg"
            },
            "3092750": {
                "appid": 3092750,
                "name": "Aurye Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3092750/ebf66d864150b796f260a7b7800618c6ae469dd9.jpg"
            },
            "3093850": {
                "appid": 3093850,
                "name": "Spectralia",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3093850/2def23491ed9afc2bab8d1007dd86ef84fb9df07.jpg"
            },
            "3094350": {
                "appid": 3094350,
                "name": "Pedro clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3094350/ca4aab7d1abbfc9c79406be22c667f496d96fc21.jpg"
            },
            "3095590": {
                "appid": 3095590,
                "name": "ball",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3095590/ba959eb9e33701ad21b072d8c306c6ce34ae3884.jpg"
            },
            "3097670": {
                "appid": 3097670,
                "name": "Not A Banana: Capybara",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3097670/3424bb683d99770e0424b3eaee94c79ba2714c0b.jpg"
            },
            "3099540": {
                "appid": 3099540,
                "name": "Hero Pack",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3099540/294ea471b8cbbd54473323a14a6d4dca172af482.jpg"
            },
            "3101160": {
                "appid": 3101160,
                "name": "Banana & Tomato",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3101160/bb383930052ff34b74b5c824745862af4b7bddaf.jpg"
            },
            "3102030": {
                "appid": 3102030,
                "name": "GymBro",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3102030/8486d4a2e1fa29c721fba1498a702e35821f3d6e.jpg"
            },
            "3102380": {
                "appid": 3102380,
                "name": "Alphabet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3102380/f1ac9b44df9670a9ec086662f5a4ce2b5d9ebe1b.jpg"
            },
            "3103760": {
                "appid": 3103760,
                "name": "Animals",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3103760/ba7c85472b13e58d6406ad89477fa3bd6cd3283a.jpg"
            },
            "3104570": {
                "appid": 3104570,
                "name": "Monkeys",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3104570/858ca18d0eb52c52a40e7601e86a6d60ad7af3cc.jpg"
            },
            "3105620": {
                "appid": 3105620,
                "name": "Everseeker: Little Critters",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3105620/3b99ecb2655d4febc00e032d7b920897cada77e4.jpg"
            },
            "3105670": {
                "appid": 3105670,
                "name": "Nuts",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3105670/df170b7f5f7254cd338416491ccfc6fd82976864.jpg"
            },
            "3105760": {
                "appid": 3105760,
                "name": "Frog",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3105760/948fcf82844132c9b5a0f3e28d32ab6332d72072.jpg"
            },
            "3108710": {
                "appid": 3108710,
                "name": "Lootbawx",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3108710/ea81a648cd18cf5d19d79659508a864704ebd584.jpg"
            },
            "3109050": {
                "appid": 3109050,
                "name": "Waifu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3109050/6be9e822c518979a790c5889c55beb7d93cd2028.jpg"
            },
            "3109830": {
                "appid": 3109830,
                "name": "Peacequarium",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3109830/49b2c027c1e6c4ba423730a0cf4e1e173cdbd333.jpg"
            },
            "3111510": {
                "appid": 3111510,
                "name": "Aesthetic Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3111510/7fd465780663b142f90aa9caecdb76f5306e548d.jpg"
            },
            "3114470": {
                "appid": 3114470,
                "name": "Merge Donut",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3114470/d53f459fcb76f4f3f7f7be9e1494c7e9287f445e.jpg"
            },
            "3114760": {
                "appid": 3114760,
                "name": "Cactiverse",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3114760/17b156a3850f6b5abd12fcea1b12895500b2667b.jpg"
            },
            "3118290": {
                "appid": 3118290,
                "name": "Capybara",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3118290/6e0de6b1733826427d14c100a1e3952e61e58698.jpg"
            },
            "3119520": {
                "appid": 3119520,
                "name": "Waifu Closet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3119520/4944d01256c3b72c2364149dff708e339feb6dec.jpg"
            },
            "3120010": {
                "appid": 3120010,
                "name": "Kipple",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3120010/e41bd6379b9331c322e9f602a44638cacb0e1675.jpg"
            },
            "3120700": {
                "appid": 3120700,
                "name": "Farming",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3120700/8ffb96ff8f4e4d47cf668af9b8a0e554d42ca852.jpg"
            },
            "3121070": {
                "appid": 3121070,
                "name": "Loot Box",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3121070/620fb26dc871dd34a3190e26d243dd92f399bbba.jpg"
            },
            "3122740": {
                "appid": 3122740,
                "name": "Potato Vs Potato",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3122740/6e53c694c94167d84c2f6f54bb4e4f624953ae51.jpg"
            },
            "3125030": {
                "appid": 3125030,
                "name": "Peach Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3125030/549aacd24aa5f45132847ac879573ca5615b4b8f.jpg"
            },
            "3126880": {
                "appid": 3126880,
                "name": "Beneath The Six",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3126880/523e8bd471c3dafd7280cc56cf9b962d478317cb.jpg"
            },
            "3131610": {
                "appid": 3131610,
                "name": "Bread",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3131610/32fc8afab48388e3baf0ed49a13cf1fc3a367bcb.jpg"
            },
            "3144410": {
                "appid": 3144410,
                "name": "Winner In Life",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3144410/bcbab464861cfaf25e159c3fc7013f3326727d4e.jpg"
            },
            "3151710": {
                "appid": 3151710,
                "name": "Ace Squared",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3151710/794dca086a64fd7d22c361db00c982ccf38040f7.jpg"
            },
            "3154360": {
                "appid": 3154360,
                "name": "DropDisk",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3154360/3ba07caa9e58ae3d2e3a6addfe917ddfd81254c2.jpg"
            },
            "3154520": {
                "appid": 3154520,
                "name": "Blob",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3154520/fffbb7e47728fabea0d50910305216dc21ba02df.jpg"
            },
            "3156590": {
                "appid": 3156590,
                "name": "Banana 3D",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3156590/94edc8e20e99353154d6babedbba24c64d74554a.jpg"
            },
            "3161510": {
                "appid": 3161510,
                "name": "Hitler is My Crush: Love and Fascism",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3161510/6767fb9c98f1b968269c8b2807b5cdf7dceb8c8e.jpg"
            },
            "3165510": {
                "appid": 3165510,
                "name": "Anime Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3165510/07a112dc328b97b92a67895d992f7248a8c195b4.jpg"
            },
            "3166930": {
                "appid": 3166930,
                "name": "Fomon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3166930/5d5546f4509e89ec37bee04f5aae403e1aaa2386.jpg"
            },
            "3167710": {
                "appid": 3167710,
                "name": "Piworld",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3167710/8fc90333ad2caeff5eea6707530ef8423baf94e5.jpg"
            },
            "3169620": {
                "appid": 3169620,
                "name": "Catwifhat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3169620/846825e2759782989de8b03d56eac9bda1259869.jpg"
            },
            "3171620": {
                "appid": 3171620,
                "name": "Burger Wars",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3171620/47b24b75951ebd97b27e6bb0099f1a8dacb9b537.jpg"
            },
            "3173050": {
                "appid": 3173050,
                "name": "Jellitito",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3173050/ab9b646f46cd19425b1a6bba8ee00e07ec84b629.jpg"
            },
            "3182800": {
                "appid": 3182800,
                "name": "Eat That Ice Cream",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3182800/6ab0e9d0285710eb90b36ca7e061e3f2af6ea50e.jpg"
            },
            "3185460": {
                "appid": 3185460,
                "name": "Fap&Click",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3185460/a9353a3f7ffb41c24bd7d1840d15c8a9b08f501f.jpg"
            },
            "3188910": {
                "appid": 3188910,
                "name": "Waifu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3188910/0a43a42ed28e9b346f8d61eb125f8222de9122cd.jpg"
            },
            "3190900": {
                "appid": 3190900,
                "name": "Asteroid Mine",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3190900/d62b9f3f20d59943e77ce6d69a234693cc60167a.jpg"
            },
            "3196080": {
                "appid": 3196080,
                "name": "鸭蛋",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3196080/6cbbf4788075a391391136cbe13e3e54e27018a7.jpg"
            },
            "3198240": {
                "appid": 3198240,
                "name": "The Tower of Aether",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3198240/ef34015ce2dd710778ba2477d4113665ad5fe7ae.jpg"
            },
            "3206030": {
                "appid": 3206030,
                "name": "Element",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3206030/8a38231d2570703881081509c301f60ed8f5067b.jpg"
            },
            "3213300": {
                "appid": 3213300,
                "name": "DUST II | The Infinite Zero Point",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3213300/9e0f950dea6159d55879419e5a5ffb46c965ff31.jpg"
            },
            "3217180": {
                "appid": 3217180,
                "name": "Ananas - Pineapple",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3217180/c54f155554a10794323deced378e21095c15b10c.jpg"
            },
            "3218580": {
                "appid": 3218580,
                "name": "Cellveillance",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3218580/468c6fa991c3e592b55171a9310eb7af5bcb6fa5.jpg"
            },
            "3218600": {
                "appid": 3218600,
                "name": "Game of Fate 2: A Century's Promise",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3218600/21a1d8e293027d2690c2edc524050cc18da05f23.jpg"
            },
            "3220730": {
                "appid": 3220730,
                "name": "JAMs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3220730/2aeb9674f0ff0e52bf816c7f33eda31aea8e20b9.jpg"
            },
            "3221750": {
                "appid": 3221750,
                "name": "The RPG Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3221750/e3f263dac197991c3fa7b8eac55a332c68ca0ac5.jpg"
            },
            "3231090": {
                "appid": 3231090,
                "name": "Amarillo's Butt Slapper",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3231090/595f5760177ecfc8d0018ae8cb8eb28a632176dc.jpg"
            },
            "3231850": {
                "appid": 3231850,
                "name": "Cats Fishing for Cats",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3231850/d3bb10957611bd8b671bfabff6e69b66626b0429.jpg"
            },
            "3235040": {
                "appid": 3235040,
                "name": "Rubbish",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3235040/4d5253515d559dccf4a05bcb129c85affced4291.jpg"
            },
            "3243860": {
                "appid": 3243860,
                "name": "FISHERMAN",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3243860/9f83d7ab4fafbaa78b3210cc570e0d1a8e458a5e.jpg"
            },
            "3244210": {
                "appid": 3244210,
                "name": "Chonkers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3244210/2b476c615d978ddfeee9b42b5071cf469715a554.jpg"
            },
            "3248550": {
                "appid": 3248550,
                "name": "Pizza Empire",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3248550/a4492d77770bb0789662ca550611d1b36281f9e3.jpg"
            },
            "3249680": {
                "appid": 3249680,
                "name": "Bread",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3249680/9347794657190f5dd8696571555175c42896c9a1.jpg"
            },
            "3251130": {
                "appid": 3251130,
                "name": "Dark Goddess of Destruction: Idle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3251130/10b6bfdbe10303a651cbee8acd3c296ddc9d6b57.jpg"
            },
            "3263320": {
                "appid": 3263320,
                "name": "Carry The Glass",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3263320/30caae17dc829272011a7c557c36b5708c6497a7.jpg"
            },
            "3278860": {
                "appid": 3278860,
                "name": "Lucky Realtor",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3278860/89d85b561510c7e1f0ffc914da45bef3bc31095d.jpg"
            },
            "3279000": {
                "appid": 3279000,
                "name": "BYTEWORLD",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3279000/a70fe38fd5f29fc30c87f6d0d8e6a23066a23bf6.jpg"
            },
            "3284020": {
                "appid": 3284020,
                "name": "Cashrooms",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3284020/709b95382397c49ed3a254b2cb8d65132bdd337f.jpg"
            },
            "3301260": {
                "appid": 3301260,
                "name": "One Minute",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3301260/a954ba4a4b26350c9a1dc6c35b19c9e1fdf87188.jpg"
            },
            "3301740": {
                "appid": 3301740,
                "name": "TCG Master Trader",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3301740/acfefa6b91ca0b59fbe19dd93e2f9028838dde2e.jpg"
            },
            "3301840": {
                "appid": 3301840,
                "name": "fanxiu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3301840/687d0b1d4bf8dcd44cdf4c844997483b75296bd3.jpg"
            },
            "3321180": {
                "appid": 3321180,
                "name": "Undercover",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3321180/a3713074b891211b98bed0e95bd47214f6ae927f.jpg"
            },
            "3332640": {
                "appid": 3332640,
                "name": "女神氪金系统",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3332640/1625423c2bcd6a7e0e4dfa6ade63f697e041c331.jpg"
            },
            "3332730": {
                "appid": 3332730,
                "name": "Gnomich",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3332730/9dc50c27431edf2cfd5c1fb6216554f77a72f1b7.jpg"
            },
            "3338320": {
                "appid": 3338320,
                "name": "Snackdown",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3338320/b7e919c192c6ab6cb25aa123a369790b7926cd20.jpg"
            },
            "3347520": {
                "appid": 3347520,
                "name": "Mining",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3347520/bb1f3279f33087f9ecf48ac3ae9e63024b5ba27e.jpg"
            },
            "3354260": {
                "appid": 3354260,
                "name": "TCG Multiplayer Card Shop Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3354260/8470127ebff240a6a195f40b11430c13a3337203.jpg"
            },
            "3359260": {
                "appid": 3359260,
                "name": "Strawberry",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3359260/7b2839eb0b668deedcad12fd9c610cacd3f84dec.jpg"
            },
            "3369300": {
                "appid": 3369300,
                "name": "Well Dumb",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3369300/0acd607cb8c8f9281257fd80c4eb01b685077e38.jpg"
            },
            "3372040": {
                "appid": 3372040,
                "name": "TRAUMATA",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3372040/b2d44ad21e018dd6090e2f075f6c8633a47fc407.jpg"
            },
            "3374340": {
                "appid": 3374340,
                "name": "OPA: Super Janken",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3374340/a75bd6cd37ef34e2d363f62f3342e18938fd55a9.jpg"
            },
            "3376470": {
                "appid": 3376470,
                "name": "A Realm of Eternity",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3376470/8d34b8cd5385624d13207157969ad717f3c3d7f2.jpg"
            },
            "3376850": {
                "appid": 3376850,
                "name": "Bomb Vehicle Idle Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3376850/649fced563ed0372e448a86cc9bb687a596efe7c.jpg"
            },
            "3380740": {
                "appid": 3380740,
                "name": "Boo! Are you scared? The Chests Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3380740/7de7747ed91fc32376bc8f0055b83cd1df6e82c8.jpg"
            },
            "3381010": {
                "appid": 3381010,
                "name": "Catch Me",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3381010/1ee2bfe13ac03a68964793852308a7cd3d15215f.jpg"
            },
            "3381130": {
                "appid": 3381130,
                "name": "World of Eggs: Idle Adventures",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3381130/a4d3729f7763517a456ce06b7ef04688f8fe052f.jpg"
            },
            "3383130": {
                "appid": 3383130,
                "name": "Infinity R",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3383130/e9c58dabdc3209338d9267440e6bb12458659b87.jpg"
            },
            "3383430": {
                "appid": 3383430,
                "name": "Internet Fisherman",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3383430/27632711261c75f2cceeb7dab97f02f15909f177.jpg"
            },
            "3383700": {
                "appid": 3383700,
                "name": "Cards!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3383700/36b5886e4101cd6ea363e15046955ceb49290b07.jpg"
            },
            "3399950": {
                "appid": 3399950,
                "name": "Your Mother",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3399950/e5f8e23271a593ab1967c302c060e00e86499965.jpg"
            },
            "3401350": {
                "appid": 3401350,
                "name": "Clickoin",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3401350/f508c2c4ed99b89280341ef184f47747ba43e658.jpg"
            },
            "3402210": {
                "appid": 3402210,
                "name": "Football Life Simulator Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3402210/caa18e757343328a10234348a9b5135387c73c7e.jpg"
            },
            "3406910": {
                "appid": 3406910,
                "name": "Game Of Fate 3：Clash Of Crowns",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3406910/2fa88be57658c15e3b559b12ec8b011eb00f58e8.jpg"
            },
            "3407570": {
                "appid": 3407570,
                "name": "Pineapple",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3407570/2df2b4af9567b0026d1eeaea1beb2ca676087f8b.jpg"
            },
            "3411670": {
                "appid": 3411670,
                "name": "Dreams of Amelia",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3411670/8afc541f8a362510975b889e21c2a79b2b3f3b44.jpg"
            },
            "3412270": {
                "appid": 3412270,
                "name": "Encounter: The Lost Cards",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3412270/c72e1bd4d3418804ba77bc3c27f6ee8c6f43d4f9.jpg"
            },
            "3413340": {
                "appid": 3413340,
                "name": "Wallpaper Play",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3413340/4186eb260bb79cec7a2826a1f55e1bce7355c31a.jpg"
            },
            "3419250": {
                "appid": 3419250,
                "name": "Mid",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3419250/ce059f9eb0d5ca635a7b8ff0af863a25ca5e7211.jpg"
            },
            "3419430": {
                "appid": 3419430,
                "name": "Bongo Cat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3419430/b25d4b846c745bdf809f5657af00298e0ae62465.jpg"
            },
            "3427660": {
                "appid": 3427660,
                "name": "Waifusitter",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3427660/0e1a1a331e6e96579480e2b615df1260bbc934f0.jpg"
            },
            "3433030": {
                "appid": 3433030,
                "name": "Poker Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3433030/4778620c67b37dabafa7eab13b1bbf4b19d1d496.jpg"
            },
            "3439250": {
                "appid": 3439250,
                "name": "SteamForge",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3439250/799b836e724dfd7410948caa4a65a8ee8d135420.jpg"
            },
            "3454830": {
                "appid": 3454830,
                "name": "SurfsUp",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3454830/03058ee6cd24c9c653f3913ded8fb8bd4bf6957c.jpg"
            },
            "3466320": {
                "appid": 3466320,
                "name": "Vinyls",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3466320/493ff6260669df9636c904fe668419cd7dcbdb8d.jpg"
            },
            "3468420": {
                "appid": 3468420,
                "name": "Ominous Stew Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3468420/00efbfdf39aa0d1938aea3bbc74e64bd42a4e053.jpg"
            },
            "3474060": {
                "appid": 3474060,
                "name": "Relic Hunt",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3474060/8f6a44e8e0c0c76a3613f73a69c83af983ee1802.jpg"
            },
            "3479160": {
                "appid": 3479160,
                "name": "Holy Hoop",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3479160/d228dc8a8914d47f018b5bf61d471246ded79c0a.jpg"
            },
            "3490740": {
                "appid": 3490740,
                "name": "Cyber-ART",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3490740/d0bca53a438624d6c31b21beff7b216e9689b159.jpg"
            },
            "3505930": {
                "appid": 3505930,
                "name": "Skyline",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3505930/130fbd9cb8cdeaea5ebd03669bb3c964ef5a735f.jpg"
            },
            "3523390": {
                "appid": 3523390,
                "name": "Last hit titan",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3523390/401c133b61ab17f741a4a8d2049379639a9543b9.jpg"
            },
            "3526120": {
                "appid": 3526120,
                "name": "TCG Multiplayer Card Shop Simulator Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3526120/984b190e4f8e3b328bfce61238ece1f8dcfa32fe.jpg"
            },
            "3538100": {
                "appid": 3538100,
                "name": "Mouse",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3538100/768bac806f284aeeab5bbe1162ed66e755f03d6d.jpg"
            },
            "3541450": {
                "appid": 3541450,
                "name": "Dusty",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3541450/00ff8626c1425f0261fa787e1be9c1f9242eb5db.jpg"
            },
            "3552910": {
                "appid": 3552910,
                "name": "Random Deck",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3552910/02b0a29941a51f46e981eb450a3bb7db9b146400.jpg"
            },
            "3557090": {
                "appid": 3557090,
                "name": "Stick Figure Combat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3557090/21d7471852448e24a9d0418ba259fe6a605c86a2.jpg"
            },
            "3566300": {
                "appid": 3566300,
                "name": "My Building",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3566300/129cd6d43a89b77352aead6500e313fd08cc00c5.jpg"
            },
            "3569590": {
                "appid": 3569590,
                "name": "Newton Coin",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3569590/d92f489df482a77f44a32a768418d0205c175897.jpg"
            },
            "3572410": {
                "appid": 3572410,
                "name": "Dead Pixel",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3572410/da9b2a25c7735015c8ec02bad4a8fc4e77fd9987.jpg"
            },
            "3573800": {
                "appid": 3573800,
                "name": "Traffic Rivals: 1v1 Duels",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3573800/729acc248019afe3dba2d5111d1ec25748c220aa.jpg"
            },
            "3601600": {
                "appid": 3601600,
                "name": "Sudoku Bactron",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3601600/4e50c5fdac45d111b19d0b6f908033d504d81e76.jpg"
            },
            "3601700": {
                "appid": 3601700,
                "name": "Soul Slasher",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3601700/6d15a9757e62d4d4cebc380b7a2bc06be1f7c44b.jpg"
            },
            "3611950": {
                "appid": 3611950,
                "name": "Greatsword Point!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3611950/3d9ce90be492ccd67caad31aae1fd7f5c9ffacaa.jpg"
            },
            "3619310": {
                "appid": 3619310,
                "name": "Bingo Pet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3619310/9098d8a9ec867ecaea9e7fcd57fa1c17861b6f3b.jpg"
            },
            "3621150": {
                "appid": 3621150,
                "name": "Gunman Drift",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3621150/167ddddca8609a5ea367021e068c386c5203e51a.jpg"
            },
            "3628960": {
                "appid": 3628960,
                "name": "Miscrits: World of Creatures",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3628960/985bff7644aa7f28a1a5c79bcb4f5d3aa63c397a.jpg"
            },
            "3678970": {
                "appid": 3678970,
                "name": "TBH: Task Bar Hero",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3678970/293a05477b85149969a15de321eb0ed066187f51.jpg"
            },
            "3679380": {
                "appid": 3679380,
                "name": "Keyboard Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3679380/191550145e1496cb91d4ac7a046577bbce64741d.jpg"
            },
            "3683690": {
                "appid": 3683690,
                "name": "Bonki Bonk",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3683690/472e5e342fad5871058b98e39aa5a54c4231ad3b.jpg"
            },
            "3688330": {
                "appid": 3688330,
                "name": "Fishing Time!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3688330/0a3c3572431b8f24d57887e88bf5c84adb05bbbd.jpg"
            },
            "3688790": {
                "appid": 3688790,
                "name": "Stocks",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3688790/650bb6ac45bc338f42f7c5d5f871c0dfe504f179.jpg"
            },
            "3690460": {
                "appid": 3690460,
                "name": "Art of Solitaire",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3690460/c04ddc78491fa89f665c7c55aa0a8e126b25fd6a.jpg"
            },
            "3692260": {
                "appid": 3692260,
                "name": "Booster",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3692260/cdb200a579a5ff851ad5e2db9e42c1ed733a30fb.jpg"
            },
            "3700450": {
                "appid": 3700450,
                "name": "Lootimals",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3700450/9ceda882084d70745156d1827ee161e7a7be5003.jpg"
            },
            "3701320": {
                "appid": 3701320,
                "name": "The Last Guild",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3701320/8fee5521bdb5095dbf50f6e0b6b7b923cabe724d.jpg"
            },
            "3702960": {
                "appid": 3702960,
                "name": "Desktop Waifu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3702960/dba98fa9a8df2cf71556fec6d28b3b077fe516e2.jpg"
            },
            "3705350": {
                "appid": 3705350,
                "name": "Player's New World",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3705350/0d786c9c7f34efc51c236101b5a486f974f7e13c.jpg"
            },
            "3714370": {
                "appid": 3714370,
                "name": "NoSlack Pets: Lo-Fi Paws",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3714370/cb299a521a8d1a4ca80499dc3936d079c54beb11.jpg"
            },
            "3716880": {
                "appid": 3716880,
                "name": "Samurai's Path",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3716880/63e9b781300c75a01abac262080c82db5f6d36d9.jpg"
            },
            "3720040": {
                "appid": 3720040,
                "name": "Hide Zone",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3720040/13e22a5943ee28ebfcae4de2ba6b9ff0bedf12a4.jpg"
            },
            "3737600": {
                "appid": 3737600,
                "name": "Magnecube",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3737600/9457983559ab52aee78ce43c6a893d044cb712af.jpg"
            },
            "3742120": {
                "appid": 3742120,
                "name": "Hungry for Applez",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3742120/385d6afca7e82e6fcd9f65817e3cc09691ce4a8c.jpg"
            },
            "3749270": {
                "appid": 3749270,
                "name": "Free Lottery",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3749270/3db43473a9e741572d38748ce21bca9700bae98c.jpg"
            },
            "3752500": {
                "appid": 3752500,
                "name": "Anunaki Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3752500/30177289555861422ccb31bef83e5c022b4f8649.jpg"
            },
            "3759390": {
                "appid": 3759390,
                "name": "Waifu Quest",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3759390/a8d35f4c2e2b426796772a7bb0f2656aa6e6e4a9.jpg"
            },
            "3771350": {
                "appid": 3771350,
                "name": "Russian Survivors Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3771350/11d6706a2158185e2bf88da1a2ef4754bfa16f67.jpg"
            },
            "3804790": {
                "appid": 3804790,
                "name": "TBH: Task Bar Hero Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3804790/293a05477b85149969a15de321eb0ed066187f51.jpg"
            },
            "3806060": {
                "appid": 3806060,
                "name": "Stress Relief",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3806060/077d0a38b6ddf42708e41c7d6405eae1eebad524.jpg"
            },
            "3820630": {
                "appid": 3820630,
                "name": "Soluna's Mood",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3820630/de1fc185f65cbaf2c4f173e5be86d9a1ddc7a282.jpg"
            },
            "3828430": {
                "appid": 3828430,
                "name": "BIG BALLS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3828430/8df63a80d0c1a3f19051d71c207a5fcda1623019.jpg"
            },
            "3832630": {
                "appid": 3832630,
                "name": "Wheelchair Wizards",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3832630/01e362d8e57d0139363bea39506cb1d5f97f7853.jpg"
            },
            "3832650": {
                "appid": 3832650,
                "name": "SENSE: The Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3832650/f4e89cf18267b756180cdb1b3f6a2bb99939a2c5.jpg"
            },
            "3836520": {
                "appid": 3836520,
                "name": "Digging Dogs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3836520/7a837a2d187b7def0741af8185c20661a4c51cc1.jpg"
            },
            "3843070": {
                "appid": 3843070,
                "name": "Fasthand",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3843070/ad465909d4aeed47df8e63300a12aa34a3f0da8e.jpg"
            },
            "3857120": {
                "appid": 3857120,
                "name": "C4 Clicker: First Mint",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3857120/cd43399d5a7492bd3eceaaa4d7772aa9db7eb1c6.jpg"
            },
            "3861430": {
                "appid": 3861430,
                "name": "Bongo Waifu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3861430/cd57358cf4ee09b46850ac6e403e5f69bea48b1f.jpg"
            },
            "3863380": {
                "appid": 3863380,
                "name": "Word maker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3863380/f913cf0f5cc6a5bb0bc8c4412bd1866efb299982.jpg"
            },
            "3868850": {
                "appid": 3868850,
                "name": "MISHA",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3868850/c98e8c923fcf6035b288d651ea63d1d87a151796.jpg"
            },
            "3879670": {
                "appid": 3879670,
                "name": "RADIOACTIVE INC.",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3879670/81ec87b8765b092f7a4dd9919f562332396f96de.jpg"
            },
            "3880640": {
                "appid": 3880640,
                "name": "Katana",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3880640/c6b360762d53fff9cdfc4e489a03f813f8d2d7e0.jpg"
            },
            "3890170": {
                "appid": 3890170,
                "name": "Paw Loot",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3890170/c6421975750a10a2bebcfc50f560e473a37345b2.jpg"
            },
            "3892360": {
                "appid": 3892360,
                "name": "Happy Pinball",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3892360/39993961b0aecba981d4295dd75c1c5d6ebb9548.jpg"
            },
            "3901850": {
                "appid": 3901850,
                "name": "Desktop Duck",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3901850/eaf4700416e91f3f997185f5a0023d3e6dfa1fc6.jpg"
            },
            "3914380": {
                "appid": 3914380,
                "name": "Color Picker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3914380/fc516ee7df63f4cd54c5552ee3999f4c9cde2dde.jpg"
            },
            "3918190": {
                "appid": 3918190,
                "name": "Click Me Harder",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3918190/341683ef0bd0eeb0ca189215f25b067fd0da1d45.jpg"
            },
            "3933360": {
                "appid": 3933360,
                "name": "Rock and Stone",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3933360/2e5fa8fd6a504222dcbc098b6c18960a509634c6.jpg"
            },
            "3936900": {
                "appid": 3936900,
                "name": "Stacked!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3936900/6fd3430a33dd48f051f13cdcb361d2bf64891efa.jpg"
            },
            "3942610": {
                "appid": 3942610,
                "name": "DriveWave",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3942610/62d22a92154ba9a1e3c7fdd695437f8fc64eb405.jpg"
            },
            "3947490": {
                "appid": 3947490,
                "name": "Chicken Fren",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3947490/a04986c9529cb766fcb58e7ef851f4e64e69606a.jpg"
            },
            "3955660": {
                "appid": 3955660,
                "name": "Dangerous Mountain Together",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3955660/6009bb98f41f6c68dafeadbf1eb03cbdec2a063d.jpg"
            },
            "3959890": {
                "appid": 3959890,
                "name": "Tap Tap Loot",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3959890/4f95f5ab14779c0ed8c24fc9cf6f41e53e101e9d.jpg"
            },
            "3965810": {
                "appid": 3965810,
                "name": "Coin Pusher Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3965810/a5a6312a9b3c23c66d1691cef1ec4eb003b53871.jpg"
            },
            "3982450": {
                "appid": 3982450,
                "name": "HITLER WAIFU 2",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3982450/94a797ce0bcc17a86b01a38c33a74155ff57e3a4.jpg"
            },
            "3992170": {
                "appid": 3992170,
                "name": "Dungeon Run",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3992170/abdb03f844782e6d9ddf4ec332bf93c8a90d88e4.jpg"
            },
            "3995470": {
                "appid": 3995470,
                "name": "Coin idle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3995470/77ae9561206c5ebb24801e59b3095887e55bee8b.jpg"
            },
            "4009030": {
                "appid": 4009030,
                "name": "Lint",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4009030/eda1edad2143bbf589ea0f23ac66b7c3a57949b8.jpg"
            },
            "4019450": {
                "appid": 4019450,
                "name": "OROBOROS",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4019450/9da04de52a66bb92c0a6c069c11ce5dbabc73ab4.jpg"
            },
            "4032260": {
                "appid": 4032260,
                "name": "Rock Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4032260/44a6237541e1f8124414063d904ca013cfdbde26.jpg"
            },
            "4033920": {
                "appid": 4033920,
                "name": "Cursflip",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4033920/88245b3491931ae427525bd614579aecb73d4669.jpg"
            },
            "4038990": {
                "appid": 4038990,
                "name": "Crusaders Quest : Mini",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4038990/25148031c70eee5f8458c0d44866d7b81a86732d.jpg"
            },
            "4044170": {
                "appid": 4044170,
                "name": "Deskworm",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4044170/8404cbaba74900e0696baa622f3d7a4471316444.jpg"
            },
            "4049910": {
                "appid": 4049910,
                "name": "Nuclear Epoch",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4049910/67c6fe66c97608a9e7948af447cc4c1d08682afb.jpg"
            },
            "4057330": {
                "appid": 4057330,
                "name": "My Horny Anime Girls",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4057330/2e1beeb33675b88ab9b05a73b4f3313a9e15f741.jpg"
            },
            "4079960": {
                "appid": 4079960,
                "name": "Dicey Desk",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4079960/3e60913f4f103f003071c180635e5d50b20b7946.jpg"
            },
            "4088870": {
                "appid": 4088870,
                "name": "RoboSquare: Recharged",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4088870/66e48a0bb9707422487f8f913c18d4b3ddb7fa6e.jpg"
            },
            "4090390": {
                "appid": 4090390,
                "name": "OROBOROS Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4090390/9da04de52a66bb92c0a6c069c11ce5dbabc73ab4.jpg"
            },
            "4096710": {
                "appid": 4096710,
                "name": "KRONITE VOID",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4096710/e3887c91128032b4b7b213554ebeaca6c3cfacee.jpg"
            },
            "4108460": {
                "appid": 4108460,
                "name": "PatriotMemoirs",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4108460/c1767c63953c457a5fe3392ef9254f0ae0b5f694.jpg"
            },
            "4154270": {
                "appid": 4154270,
                "name": "The Interdependent View-Dimension: Zena",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4154270/8cdbb9afad3c7536956427ab2344af42f36310e1.jpg"
            },
            "4160160": {
                "appid": 4160160,
                "name": "Dumbubu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4160160/c32e15625b15666800d03f372fee4413a7f8a450.jpg"
            },
            "4179520": {
                "appid": 4179520,
                "name": "The Dinosaur League",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4179520/fbea14c92c85d0b9bdf4c7b8fbfa04208c5b4a0f.jpg"
            },
            "4201710": {
                "appid": 4201710,
                "name": "Meow My Crop!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4201710/c7ed7200520ba6466abe405fb4296ba3a93f1b28.jpg"
            },
            "4230350": {
                "appid": 4230350,
                "name": "Project: AFTERSHOCK",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4230350/e7486c5274b25bf4ad39a428bec3dae2556b8d9a.jpg"
            },
            "4233550": {
                "appid": 4233550,
                "name": "Brainrot Online",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4233550/7350a753c16786a391d62c4e34740ccfde89f459.jpg"
            },
            "4261820": {
                "appid": 4261820,
                "name": "Coination",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4261820/45ac2beb214c97fe52a49c8329ec6013e45225c5.jpg"
            },
            "4266960": {
                "appid": 4266960,
                "name": "AI Faith: Compute [>_AIFC]",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4266960/4dc756ada00d9ed24bb9919a101d1c64108073b7.jpg"
            },
            "4280100": {
                "appid": 4280100,
                "name": "Snap Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4280100/f39e93c20878d527f419b8cb80e8af828b34cf99.jpg"
            },
            "4281140": {
                "appid": 4281140,
                "name": "Hamster’s Sticker Book",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4281140/739db715333b06f2fb32ad4d1341d2a44b1bab7f.jpg"
            },
            "4281800": {
                "appid": 4281800,
                "name": "Windowed Realms",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4281800/cecfa32a458f0bf9cdf5daf1fe1f68804dd2969e.jpg"
            },
            "4289850": {
                "appid": 4289850,
                "name": "Rat of Infinity: Idle Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4289850/67ad156f72f38717ce08f0edff5c177ab61ccf8a.jpg"
            },
            "4297360": {
                "appid": 4297360,
                "name": "Burg Tag",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4297360/f1d22c113a1b7304b15ca668f80cd3b0b6253afd.jpg"
            },
            "4300620": {
                "appid": 4300620,
                "name": "KeyBreach",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4300620/912ad3666bc4c0c88acf3c8469ec89aab0c5115d.jpg"
            },
            "4314050": {
                "appid": 4314050,
                "name": "Soul Scroll",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4314050/4674e4c14f63230a09edb1bbb67cd238d2dbbd05.jpg"
            },
            "4322960": {
                "appid": 4322960,
                "name": "Trail & Error",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4322960/f19c5c5e8b26587ec292256451afc933b6c15e35.jpg"
            },
            "4335620": {
                "appid": 4335620,
                "name": "Lootborne",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4335620/74b941a7d998ec2050ffd3c879fdf4cb675ddebc.jpg"
            },
            "4348640": {
                "appid": 4348640,
                "name": "HALF BLOOD",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4348640/19a76f71d636469ee6ce6607e560d5e7889f3a3e.jpg"
            },
            "4350900": {
                "appid": 4350900,
                "name": "Just a Cat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4350900/40c1d506e60e5b94be268ed32f29102ac9d4680c.jpg"
            },
            "4358260": {
                "appid": 4358260,
                "name": "Drawn Together",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4358260/0f8da37ce0155a3c88bdc10fcffbde7c9aa2a1e9.jpg"
            },
            "4362600": {
                "appid": 4362600,
                "name": "Astralyte",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4362600/f669b9f084a0e65585baca863bd21547c7cbb2da.jpg"
            },
            "4383450": {
                "appid": 4383450,
                "name": "Drift Empire Demo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4383450/6689e70dbc2421768ca40a7b7ec89517163e3c83.jpg"
            },
            "4401660": {
                "appid": 4401660,
                "name": "Gorilla Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4401660/ea5578a93ce37699f55a6cb0742a35378cfe203f.jpg"
            },
            "4429430": {
                "appid": 4429430,
                "name": "Origins Trading Card Game",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4429430/9e8b55e58aa535e9ef87d838a312922b9b888e3c.jpg"
            },
            "4453600": {
                "appid": 4453600,
                "name": "Burnout",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4453600/638238f41f0a2b37b47ed81572c2e1b5935c1e85.jpg"
            },
            "4503420": {
                "appid": 4503420,
                "name": "D&B: Dice and Bots",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4503420/606637c5efb479349839f71ae6048a27d5ef5702.jpg"
            },
            "4504890": {
                "appid": 4504890,
                "name": "Dusties",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4504890/dcca045bb5004a3d49b00f674f1152ebcb226139.jpg"
            },
            "4515550": {
                "appid": 4515550,
                "name": "Desktop Pet: DonEatFish",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4515550/2f84e900d4cdcfd3963983ff505b02305ad0f07a.jpg"
            },
            "4525920": {
                "appid": 4525920,
                "name": "Gem Crush Match-3",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4525920/90496c53dc7e5ff47fed886b21547f4d09d00861.jpg"
            },
            "4529840": {
                "appid": 4529840,
                "name": "Desktop Driller",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4529840/46fb8f2c436649da4f3033b24742fa3f4b50062d.jpg"
            },
            "4546840": {
                "appid": 4546840,
                "name": "Community Button",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4546840/831a959abb67313ccf8558e9ade5dfa03ac7a178.jpg"
            },
            "4554770": {
                "appid": 4554770,
                "name": "Quacky",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4554770/eb7e961c00994a0cbebe1c45331d07abae6d6ce2.jpg"
            },
            "4557100": {
                "appid": 4557100,
                "name": "Lunaris",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4557100/e7bb115757c3c5cb06d1cc710575dc62816d91f7.jpg"
            },
            "4564320": {
                "appid": 4564320,
                "name": "With Your Coworker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4564320/e3c7e6ed6e509ea58b1b36ce1956275678349de1.jpg"
            },
            "4567300": {
                "appid": 4567300,
                "name": "Candy Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4567300/45c172414fb4db935509b159a43d6732d12be77a.jpg"
            },
            "4579750": {
                "appid": 4579750,
                "name": "Idle Knight",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4579750/9efc375937db864fe5ff3c4fbaf265ce59634734.jpg"
            },
            "4595550": {
                "appid": 4595550,
                "name": "Cozy Liora",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4595550/c449b606a8dfa4ff5a65eec0f04edebc2b814f5d.jpg"
            },
            "4623570": {
                "appid": 4623570,
                "name": "Deskrawl: Idle ARPG",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4623570/74a97f03b419307a7e12f1b3964ec4dd5eead2a4.jpg"
            },
            "4643090": {
                "appid": 4643090,
                "name": "The NOexistenceN of Lilith",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4643090/5e19e0dc72a2534dbf09714304e1a514fc53237f.jpg"
            },
            "4667860": {
                "appid": 4667860,
                "name": "Snt Plan",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4667860/2af2d716709711ad0cef6085f8fa660a101457ca.jpg"
            },
            "4672510": {
                "appid": 4672510,
                "name": "PlayIndex",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4672510/0827fed44394aa1593ba7e9c6f3f63dd52c71b48.jpg"
            },
            "4685210": {
                "appid": 4685210,
                "name": "ROCKS.EXE",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4685210/ae5ec9e679fe92f3a8fae9efa025bba39c854046.jpg"
            },
            "4688280": {
                "appid": 4688280,
                "name": "Desktop Oasis",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4688280/25683f3a4c0a2aa6579f2ffff1e5dfe0ab28351b.jpg"
            },
            "4737980": {
                "appid": 4737980,
                "name": "Potions & Passions: Therapist for Monsters",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4737980/6456fe472e2b96533dd289e6eb464b191077c49a.jpg"
            },
            "4753760": {
                "appid": 4753760,
                "name": "Your Fiancée",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4753760/7b495f59ca1907bd31eeffe612519088e6b45255.jpg"
            },
            "4790620": {
                "appid": 4790620,
                "name": "Daily Brew Idle: Milk Tea Tycoon",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4790620/51dc4e9ea4d4ffddbe0cc90ffd5974bc2e529656.jpg"
            },
            "4790970": {
                "appid": 4790970,
                "name": "Electronic Woodfish",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4790970/ec23ac633cd2470ca696adb2142d19997d921823.jpg"
            },
            "4794380": {
                "appid": 4794380,
                "name": "Thousand Floors",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4794380/cd482d2a26189fab0f6eee8d4c094011b7ed9098.jpg"
            },
            "4798740": {
                "appid": 4798740,
                "name": "Gemorium",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4798740/58b8bcacfee52d4d85e4d2f2dfc38665ba534146.jpg"
            },
            "4828570": {
                "appid": 4828570,
                "name": "Shanking Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4828570/0e791d7d82e298018cac106bfe2c3e718b4b8591.jpg"
            },
            "4830880": {
                "appid": 4830880,
                "name": "Task Bar of Ragnalis",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4830880/7e544486003072af42f06c2e3c8a041653a971d5.jpg"
            },
            "4836510": {
                "appid": 4836510,
                "name": "CryptoGrid",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4836510/fab720d1dce5af3e53b4bec45eca4aad80f19d7a.jpg"
            },
            "4842670": {
                "appid": 4842670,
                "name": "PC FISH",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4842670/2c723139cd35f189ab3e5f9967becbdd9028ccad.jpg"
            },
            "4851300": {
                "appid": 4851300,
                "name": "Pocket Pond",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4851300/c9e19bb9bb84a1f8706e36a70221f0014d4e5c89.jpg"
            },
            "4855670": {
                "appid": 4855670,
                "name": "idle koi!",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4855670/3d9c27cf4542cb3b4e082b88cfc836ff19415d00.jpg"
            },
            "4866160": {
                "appid": 4866160,
                "name": "XiuXian Idle Cultivation",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4866160/c27f1cc70e8b470df8c6b7dfd47842e732be96f7.jpg"
            },
            "4879340": {
                "appid": 4879340,
                "name": "Faintlight Traveler : Whisper",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4879340/cca0b440ffb54e088f7d8dc37cc9fb0bd08b7f88.jpg"
            },
            "4891320": {
                "appid": 4891320,
                "name": "[WoG] War of Genesis: Idle Loot",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4891320/a5e9a7dfae70da417c5cd8324ac58c7c0b5e04af.jpg"
            },
            "4892010": {
                "appid": 4892010,
                "name": "Bomb Farm",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4892010/b098985b28945b940f3015b54e30f3d297faab59.jpg"
            },
            "4898890": {
                "appid": 4898890,
                "name": "FIRE. HOLD. REPEAT.",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4898890/821bf302a3be09b740e3bfbf6fbeb0d373b8a353.jpg"
            },
            "4903220": {
                "appid": 4903220,
                "name": "TaskBound Saga",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4903220/9deac7717ef1d6c949bf31aba01887f9a84a7b8f.jpg"
            },
            "4904570": {
                "appid": 4904570,
                "name": "TBL: Taskbar Legends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4904570/82c23586fdba342db181ce2dc29903e61aa3c8b2.jpg"
            },
            "4914750": {
                "appid": 4914750,
                "name": "Sweet Corn Desktop Pet",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4914750/3ca2d8c6d22ba31fafbee22436cf9abc5b1f1a63.jpg"
            },
            "4922900": {
                "appid": 4922900,
                "name": "Beast Market",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4922900/52a34744f79f3ec0ab5f339105c7460080a03a84.jpg"
            },
            "4927420": {
                "appid": 4927420,
                "name": "Idle of the Dead",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4927420/07a3f46f190c88c41e4d6001407c900bdcf5dcf1.jpg"
            },
            "4952980": {
                "appid": 4952980,
                "name": "My Party Is Grinding",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4952980/7867041ad6e6b7f8713838004994f734fc7651a0.jpg"
            },
            "4956830": {
                "appid": 4956830,
                "name": "Gulugulu",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4956830/e6a1821871740d7ed1edb5fc47e898c6b4365075.jpg"
            },
            "4957510": {
                "appid": 4957510,
                "name": "Mochi",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4957510/c92826ae731b16bab4377626ee93e43b4628ebac.jpg"
            },
            "4958470": {
                "appid": 4958470,
                "name": "MarbleGo",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4958470/859ff7e99c168c579e60fb7dd685b25d8fc71e52.jpg"
            },
            "4980490": {
                "appid": 4980490,
                "name": "TDM : Task Drill Maniac",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4980490/d9027c7ebc3b8abc99e8b68440ae89643c6897dc.jpg"
            },
            "4997960": {
                "appid": 4997960,
                "name": "FarmWings",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/4997960/f87cb650f4b712f69622b1700fe05d6f2845dd5e.jpg"
            },
            "5000470": {
                "appid": 5000470,
                "name": "Roguelike Bricks",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5000470/751be1e600f2cf6a25ef3ea4d73c98bfc2837d24.jpg"
            },
            "5009220": {
                "appid": 5009220,
                "name": "Eclipsia",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5009220/d961eb1da4c30f8823de3955807e13efd3cb902d.jpg"
            },
            "5011370": {
                "appid": 5011370,
                "name": "Lowbar Legends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5011370/c26859c981dc88b872c8d98eeaa0c0dc3fd7965d.jpg"
            },
            "5015480": {
                "appid": 5015480,
                "name": "Beehive Simulator",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5015480/41a6e0907b40423e8d604184e82d471e469818e9.jpg"
            },
            "5021400": {
                "appid": 5021400,
                "name": "Coin2tools",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5021400/197ba3b620a39042b93aae032b730d4b827d51cd.jpg"
            },
            "5033210": {
                "appid": 5033210,
                "name": "Desk Top Racer",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5033210/4c0f536695fab9a836febe3a197eeea765f4d6a4.jpg"
            },
            "5036140": {
                "appid": 5036140,
                "name": "Aesthetic World Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5036140/efbc4de978ef4d656bcc484278ee9d006f96515c.jpg"
            },
            "5036970": {
                "appid": 5036970,
                "name": "AFKTower",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5036970/da343ac58b16cb8ec18a3e2f1d9106ae8f1a3c39.jpg"
            },
            "5045040": {
                "appid": 5045040,
                "name": "Traymon World: Taskbar Monster RPG",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5045040/e12e9bdbd22b01e7439ffd3fc0dbb1996241382e.jpg"
            },
            "5052450": {
                "appid": 5052450,
                "name": "Desktop Wallet Heroes",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5052450/8fefe2fb88161c7464f2222c772430799c1b4797.jpg"
            },
            "5053560": {
                "appid": 5053560,
                "name": "Fruit Swipe Match 3",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5053560/60feec68ca42e1dd781f1949e0addd93443822e8.jpg"
            },
            "5068630": {
                "appid": 5068630,
                "name": "小星光·甜甜",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5068630/7ea8475c45ef0d2d0b20ec57a64f2f06a84d91e0.jpg"
            },
            "5077450": {
                "appid": 5077450,
                "name": "TapyBuddy",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5077450/76783c22cd98476bcd9f662a21843f2e9debe90c.jpg"
            },
            "5079490": {
                "appid": 5079490,
                "name": "WDR:window rush",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5079490/3eb80b0265ce4f37cf3286b7ad3541718692e6ab.jpg"
            },
            "5084200": {
                "appid": 5084200,
                "name": "Task Bar Cube",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5084200/49b29a2f90dcae3bd9b5ab7d37ffefd5a22fc3d3.jpg"
            },
            "5093280": {
                "appid": 5093280,
                "name": "Aim Clicker",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5093280/f983cc66e3d2e59527de7ab2c993c4dc5c6b511a.jpg"
            },
            "5135440": {
                "appid": 5135440,
                "name": "DPS: Desktop Pension Squad",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5135440/1709167d96a52dc1fee2a1700e1a6ebbf7d9fed7.jpg"
            },
            "5135810": {
                "appid": 5135810,
                "name": "Desktop Trip",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5135810/80dd70dc98df4cc9d1bb2c4562edeb853c1bb1e0.jpg"
            },
            "5142580": {
                "appid": 5142580,
                "name": "Super Brik Brik",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5142580/fc40f49c5852dc91d7965f6da31041c7b8495337.jpg"
            },
            "5164660": {
                "appid": 5164660,
                "name": "Slime Trader",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5164660/969e6001907f19d5fb77883412b33449df579104.jpg"
            },
            "5168580": {
                "appid": 5168580,
                "name": "Blooby Idle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5168580/d367a64dbebf85d326f47dc6cfafa3f9a217a2de.jpg"
            },
            "5180840": {
                "appid": 5180840,
                "name": "Goliath Rogue",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5180840/0a042cb5479ea44aa888d84c942e8b03f1e5ed54.jpg"
            },
            "5188560": {
                "appid": 5188560,
                "name": "Idle Reef",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5188560/c9dffbf093bd9a367fb2eb1a2471983584c7893a.jpg"
            },
            "5194330": {
                "appid": 5194330,
                "name": "AFK - Army For Keyboard",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5194330/89238cb813edb50a6c3b008356e444d8dc5e7551.jpg"
            },
            "5195600": {
                "appid": 5195600,
                "name": "QuestAway",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5195600/fab71202d5a10b9de72445f0dc34eb8988c9c803.jpg"
            },
            "5203260": {
                "appid": 5203260,
                "name": "Card Dice",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5203260/11cefb29e16422ced0a3f4b7b7b8553de79e9017.jpg"
            },
            "5205880": {
                "appid": 5205880,
                "name": "Undealt",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5205880/cb3d298586c3fb188f10d7478b8686fc1f754bb0.jpg"
            },
            "5212010": {
                "appid": 5212010,
                "name": "DEPRECATED",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5212010/a56fe71b22b33d0c32f304a10514aca57d8b129b.jpg"
            },
            "5220530": {
                "appid": 5220530,
                "name": "There's a Cat in My PC",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5220530/c9294e37839aad4fb9211ac6f59fe684936ea965.jpg"
            },
            "5227830": {
                "appid": 5227830,
                "name": "Your City Coming",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5227830/291c52dbdd39003ef7b3cd2ba5e876c5276d865e.jpg"
            },
            "5228240": {
                "appid": 5228240,
                "name": "67",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5228240/72909519821d3b6dffe733ac7dd35bf5a19d1019.jpg"
            },
            "5238690": {
                "appid": 5238690,
                "name": "Idle Legions",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5238690/d81bdd47ef0a58fa34eae6e953cca9ba85e4e4e7.jpg"
            },
            "5264330": {
                "appid": 5264330,
                "name": "VibeMarket",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5264330/e26c84bab922c2dd699b4fada1ab2f5df4db10a0.jpg"
            },
            "5278650": {
                "appid": 5278650,
                "name": "Smash & Grab",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5278650/83a863991615352f071bbe0f59b51d03af0cbefb.jpg"
            },
            "5284480": {
                "appid": 5284480,
                "name": "À Deriva",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5284480/901665d45ab7f0871ff8f0333439fdc206ec2470.jpg"
            },
            "5325220": {
                "appid": 5325220,
                "name": "DeskHugs: Desktop Friends",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5325220/4393bd7df4f6f081f61081065c89b00f356b3bc2.jpg"
            },
            "5327880": {
                "appid": 5327880,
                "name": "Owl Skips",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5327880/3d61dc5cd9f1f6690f350c97ad9a73f2ab551821.jpg"
            },
            "5332430": {
                "appid": 5332430,
                "name": "Kur - Endless Descent",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5332430/5f925d70a07a292ccf18a445756bfc313976cf54.jpg"
            },
            "5336280": {
                "appid": 5336280,
                "name": "STICKSHOT: Comic War",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5336280/f5d44cbd23b5098cc7721a040f9a7c76a3b3032e.jpg"
            },
            "5339360": {
                "appid": 5339360,
                "name": "Your Cat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5339360/8c9be6d7271c484c7c03b0f5ca2f9bfb56755c9d.jpg"
            },
            "5380070": {
                "appid": 5380070,
                "name": "Last Evac",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5380070/9139b13ab18ce78bddba9b42a983b70a94bdd8f2.jpg"
            },
            "5389120": {
                "appid": 5389120,
                "name": "Bongo VPet - Taskbar Buddy",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5389120/2771fba66e893116a9d4de45688bd9364483e3a8.jpg"
            },
            "5399160": {
                "appid": 5399160,
                "name": "67 hidden 67´s",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5399160/b69455bcc82da695534a777409975412da59b6c3.jpg"
            },
            "5400300": {
                "appid": 5400300,
                "name": "Swornhand",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5400300/83eacc5bc7fc0c4b2760805e9e715e115ca80e82.jpg"
            },
            "5426960": {
                "appid": 5426960,
                "name": "Don't Splat",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5426960/8de0b0d1a5f01f253c25168da5c47e5e71e18a70.jpg"
            },
            "5449680": {
                "appid": 5449680,
                "name": "Mini Legends Idle",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5449680/892f50f3f72b235863be26345712bc4bb250c92f.jpg"
            },
            "5468140": {
                "appid": 5468140,
                "name": "Voxmons",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5468140/29dc144b4f3b0fc59918d3ba09abddb41b66e680.jpg"
            },
            "5489780": {
                "appid": 5489780,
                "name": "AEX: AFK EXOS HEROES",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5489780/2a36738a56c23619171291a1e31dd986f7618bdc.jpg"
            },
            "5515850": {
                "appid": 5515850,
                "name": "Gramps & Whiskers",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5515850/e3ab6ebbeb5b1a942e0130cacbb3fefc385da25c.jpg"
            },
            "5530970": {
                "appid": 5530970,
                "name": "Task Bar Quest",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5530970/75891109376bff47958336e5d7ce0634fa8a9aca.jpg"
            },
            "5531990": {
                "appid": 5531990,
                "name": "Rare on the Line",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5531990/cefefeaf3d2c54c0f77e33bc736adf087ba9f709.jpg"
            },
            "5533560": {
                "appid": 5533560,
                "name": "NAILONG BATTLE",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5533560/0d81825549b206758a6b86009fc1b96a7a7f1b21.jpg"
            },
            "5579070": {
                "appid": 5579070,
                "name": "Pocket Forge",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5579070/2fa279c565fa2d86fb9ae1c313c4f892da3a286b.jpg"
            },
            "5603920": {
                "appid": 5603920,
                "name": "I Shall Seek Immortality",
                "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/5603920/61bfcbde18680204f57f6420d3c2cb28a1745d94.jpg"
            }
        },
        "rgSuggested": [
            730,
            440,
            570,
            4891320,
            252490,
            3678970,
            590830,
            5449680,
            5195600,
            578080,
            1203220,
            4623570,
            5045040,
            3301840,
            5052450,
            322330,
            431240,
            4952980,
            4903220
        ]
    }
}
```
