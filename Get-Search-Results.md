# GET /search/results

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/search/results/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `filter` | string | No | `TODO` |
> | `ignore_preferences` | string | No | `TODO` |
> | `category1` | string | No | `998` for games, `994` for software, `21` for dlcs, `10` for demos, `990` for soundtracks, `989` for playtests, `997` for mods, `993` for hardware, `996` for bundles. Can be any combination of them joined by (%2C) `,` |
> | `descids[]` | string | No | `TODO` |
> | `list_of_subs` | string | No | CSV of Steam SubIDs to return apps of. |
> | `sort_by` | string | No | Determine the ordering.  |
> | `json` | number | No | Determines whether returned JSON data is an HTML string or JSON. Either `0` (default), or `1`. |
> | `term` | string | No | Search term. |
> | `supportedlang` | string | No | Language the app needs to support e.g english%2Cgerman |
> | `os` | string | No | Either `win`, `mac`, `linux` |
> | `tags` | string | No | Tags to narrow down search e.g 19 for action |
> | `specials` | number | No | Show specials only. Either `0` (default), or `1`. |
> | `hidef2p` | number | No | Hide Free to Play apps. Either `0` (default), or `1`. |
> | `maxprice` | number | No | Filter app by max price |



## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `desc` | string | `TODO` |
> | `items[]` | array | `TODO` |
> | `items[].name` | string | `TODO` |
> | `items[].logo` | string | `TODO` |

## Example
```
GET https://store.steampowered.com/search/results/?filter=globaltopsellers&ignore_preferences=1&category1=992%2C994%2C998&descids%5B%5D=3&json=1
```
```json
{
    "desc": "",
    "items": [
        {
            "name": "コイカツ！ / Koikatsu Party",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1073440/capsule_sm_120.jpg?t=1617946786"
        },
        {
            "name": "Lust Theory Season 1",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1607130/capsule_sm_120.jpg?t=1629976181"
        },
        {
            "name": "Claire's Quest: GOLD",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1418760/capsule_sm_120.jpg?t=1630033599"
        },
        {
            "name": "She Will Punish Them",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1213740/capsule_sm_120.jpg?t=1629449988"
        },
        {
            "name": "Carnal Instinct",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1495320/capsule_sm_120.jpg?t=1624557009"
        },
        {
            "name": "Cloud Meadow",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1223750/capsule_sm_120.jpg?t=1623866572"
        },
        {
            "name": "Being a DIK - Season 1",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1126320/capsule_sm_120.jpg?t=1620489521"
        },
        {
            "name": "HuniePop 2: Double Date",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/930210/capsule_sm_120.jpg?t=1617259121"
        },
        {
            "name": "Subverse",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1034140/capsule_sm_120.jpg?t=1617793402"
        },
        {
            "name": "Succubus Cafe",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1520500/capsule_sm_120.jpg?t=1629380729"
        },
        {
            "name": "College Kings - Act I",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1463120/capsule_sm_120.jpg?t=1622832584"
        },
        {
            "name": "Sweet Shine",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1636420/capsule_sm_120.jpg?t=1629967847"
        },
        {
            "name": "Robolife-Days with Aino",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1477810/capsule_sm_120.jpg?t=1626685143"
        },
        {
            "name": "Man of the House",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1148150/capsule_sm_120.jpg?t=1582237044"
        },
        {
            "name": "Booty Calls",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/823550/capsule_sm_120.jpg?t=1628680223"
        },
        {
            "name": "VR HOT",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1571340/capsule_sm_120.jpg?t=1624526361"
        },
        {
            "name": "Living together with Fox Demon",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1528560/capsule_sm_120.jpg?t=1628943593"
        },
        {
            "name": "Acting Lessons",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1045520/capsule_sm_120.jpg?t=1595330837"
        },
        {
            "name": "BoneTown: The Second Coming Edition",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/288080/capsule_sm_120.jpg?t=1629753086"
        },
        {
            "name": "City of Broken Dreamers: Book One",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1358250/capsule_sm_120.jpg?t=1596799493"
        },
        {
            "name": "Meltys Quest",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/723090/capsule_sm_120.jpg?t=1620056789"
        },
        {
            "name": "BustyBiz",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1443820/capsule_sm_120.jpg?t=1620818714"
        },
        {
            "name": "Taimanin Collection: Battle Arena",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1330250/capsule_sm_120.jpg?t=1597997592"
        },
        {
            "name": "Fake Lay",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1191420/capsule_sm_120.jpg?t=1629191123"
        },
        {
            "name": "S.H.E.L.T.E.R. - An Apocalyptic Tale",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1394100/capsule_sm_120.jpg?t=1624555248"
        },
        {
            "name": "Project Venus.RP",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1678710/capsule_sm_120.jpg?t=1630070569"
        },
        {
            "name": "PerfectLover",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1181140/capsule_sm_120.jpg?t=1629380730"
        },
        {
            "name": "VR Paradise",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/896890/capsule_sm_120.jpg?t=1622120888"
        },
        {
            "name": "Princess &amp; Conquest",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1083880/capsule_sm_120.jpg?t=1624343861"
        },
        {
            "name": "ISEKAI QUEST",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1268110/capsule_sm_120.jpg?t=1628565384"
        },
        {
            "name": "SWORD x HIME",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1384630/capsule_sm_120.jpg?t=1620461910"
        },
        {
            "name": "Summer with Mia Season 1",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1571170/capsule_sm_120.jpg?t=1627570356"
        },
        {
            "name": "Third Crisis",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1260820/capsule_sm_120.jpg?t=1627825516"
        },
        {
            "name": "Negligee: Spring Clean",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/511280/capsule_sm_120.jpg?t=1629496600"
        },
        {
            "name": "Love &amp; Sex: Second Base",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1264710/capsule_sm_120.jpg?t=1628842164"
        },
        {
            "name": "Hunt and Snare",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/944330/capsule_sm_120.jpg?t=1623280354"
        },
        {
            "name": "Lust from Beyond",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1035120/capsule_sm_120.jpg?t=1630067099"
        },
        {
            "name": "Hentai Femdom Sim: Femdom University",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1485100/capsule_sm_120.jpg?t=1628117631"
        },
        {
            "name": "Seed of the Dead",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/958480/capsule_sm_120.jpg?t=1624117228"
        },
        {
            "name": "HoneyHoneyHoney!",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1709590/capsule_sm_120.jpg?t=1629696806"
        },
        {
            "name": "Manor of Mystic Courtesans",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1180330/capsule_sm_120.jpg?t=1616563502"
        },
        {
            "name": "Heavy Metal Babes",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1386950/capsule_sm_120.jpg?t=1621595972"
        },
        {
            "name": "Sexorcist Academy",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1571690/capsule_sm_120.jpg?t=1621330772"
        },
        {
            "name": "Fetish Locator Week One - Extended Edition",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1360980/capsule_sm_120.jpg?t=1629723301"
        },
        {
            "name": "Futa Fix Dick Dine and Dash",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1173400/capsule_sm_120.jpg?t=1616149560"
        },
        {
            "name": "Sylphine",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1561400/capsule_sm_120.jpg?t=1622506554"
        },
        {
            "name": "Corruption of Champions II",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1292690/capsule_sm_120.jpg?t=1621890761"
        },
        {
            "name": "OPPAI Academy Big, Bouncy, Booby Babes!",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1590600/capsule_sm_120.jpg?t=1623654444"
        },
        {
            "name": "Devil Girl",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1466180/capsule_sm_120.jpg?t=1629404234"
        },
        {
            "name": "Picture Perfect",
            "logo": "https://cdn.akamai.steamstatic.com/steam/apps/1357670/capsule_sm_120.jpg?t=1623796316"
        }
    ]
}
```