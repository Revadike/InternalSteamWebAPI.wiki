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
> | `filter` | string | No | The filter |
> | `ignore_preferences` | string | No | `TODO` |
> | `category1` | string | No | `998` for games, `994` for software, `21` for dlcs, `10` for demos, `990` for soundtracks, `989` for playtests, `997` for mods, `993` for hardware, `996` for bundles. Can be any combination of them joined by (%2C) `,` |
> | `descids[]` | string | No | Array of description IDs |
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
> | `items[]` | array | The items |
> | `items[].name` | string | The name |
> | `items[].logo` | string | URL of the logo |

## Example
```
GET https://store.steampowered.com/search/results/?filter=globaltopsellers&ignore_preferences=1&category1=992%2C994%2C998&descids%5B%5D=3&json=1
```
```json
{
    "desc": "",
    "items": [
        {
            "name": "Stranded &amp; Naked",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3155980/2a3c2b32a947504016006d8c0068901995bbd828/capsule_sm_120.jpg?t=1791555944"
        },
        {
            "name": "Much Bigger Than my Boyfriend",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4718490/3f26693f1bcd8eaae0c28d0555582ebe005fe4b5/capsule_sm_120.jpg?t=1791538580"
        },
        {
            "name": "Isekai: Waifu Overlord",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3850550/026eb679d36b5bdfe93d156d3ed3121b45a49752/capsule_sm_120_alt_assets_3.jpg?t=1791194710"
        },
        {
            "name": "LoveCraft",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2692440/7a2322e1fdb60d17cdfcbf0c6ed612748ac7ca51/capsule_sm_120.jpg?t=1784221940"
        },
        {
            "name": "MalO On Camera Deluxxx",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4321030/37287cfaafdc31851289141dbff4ebd806fea400/capsule_sm_120.jpg?t=1791518760"
        },
        {
            "name": "Lust Goddess",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2808930/f5397798b257db65e1b97a3c7d20fb2e54953918/capsule_sm_120.jpg?t=1785489797"
        },
        {
            "name": "Sex, Secrets &amp; Used Tech",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3576350/a65b8d42121106c09d5264c025bf751c7a003c27/capsule_sm_120.jpg?t=1790694689"
        },
        {
            "name": "Drag'n Wash",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4739660/bc50d239d78353955d8afdd241ceccaeb92e93d2/capsule_sm_120.jpg?t=1789341978"
        },
        {
            "name": "Ark Re:Code",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3587140/dab7d2957258d7a7afe57d6767093bb344148fdc/capsule_sm_120.jpg?t=1790580056"
        },
        {
            "name": "Being a DIK - Season 1",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1126320/e714c1b5cde88d0113abfe7e1bfff4b3ff282904/capsule_sm_120.jpg?t=1788193057"
        },
        {
            "name": "Lifeguard Holic",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4090260/509f94dc6e4e136a92f19bdc6524fd2cef03e227/capsule_sm_120.jpg?t=1790126933"
        },
        {
            "name": "Reclaiming the Lost",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3112280/6f1df5183ada5bb5e5d94addc6afe6d2da3462c5/capsule_sm_120.jpg?t=1790020482"
        },
        {
            "name": "Train45",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3711590/ba866dee75da0e5121e7518c35791bd09f28f2a3/capsule_sm_120.jpg?t=1783375187"
        },
        {
            "name": "Aeons Echo",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2832330/e85786b6188e9b7d30e7e4e9fcf983b966aa7bf4/capsule_sm_120.jpg?t=1790580033"
        },
        {
            "name": "Room 404: Erotic Massage",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4110220/a3c2052c8cd379fc8592bdee4f41865ee58b5a66/capsule_sm_120.jpg?t=1789619164"
        },
        {
            "name": "Anomalous Coffee Machine",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3173560/fe92aec71948ecfb813a01d0d98821d370c35c21/capsule_sm_120.jpg?t=1772704558"
        },
        {
            "name": "Rise of Eros",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2346550/capsule_sm_120.jpg?t=1785386776"
        },
        {
            "name": "コイカツ！ / Koikatsu Party",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1073440/capsule_sm_120.jpg?t=1779379786"
        },
        {
            "name": "TACOS - The Adventurous Couple's Original Story Season 1",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3962840/77f4697e4c0de0fa3fc743a384d4a1801e7348f9/capsule_sm_120.jpg?t=1789490949"
        },
        {
            "name": "Stripjong - Super Real Mahjong Venus Returns",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3718190/43a0eb04bf1b304cad6639ceee775fe99ba61086/capsule_sm_120.jpg?t=1788231586"
        },
        {
            "name": "Throne of Desire",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4496710/3b175fbd8183a2e072e54b9b9d0933df1f80015a/capsule_sm_120.jpg?t=1790298962"
        },
        {
            "name": "Rebirth Pub",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3236900/5d38818459b11f1effd1859537a715894dbbad03/capsule_sm_120.jpg?t=1786804921"
        },
        {
            "name": "Everlusting Life",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3218710/9af78de80ff92cc51163e269b8b40b1d2bdd6355/capsule_sm_120_alt_assets_2.jpg?t=1791566902"
        },
        {
            "name": "DARK HUNTER KURO",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4150170/bc0e2bf3b9ab12b6c519895e7df02a383c63962e/capsule_sm_120.jpg?t=1790580737"
        },
        {
            "name": "FEMBOY FUTA HOUSE",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3602290/b3d0983c45feef3b160e53c96311220d13da3554/capsule_sm_120.jpg?t=1787152759"
        },
        {
            "name": "Aquilon: Lust Guild",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4529700/e101311f156ad17c53a4c5df8e9b8a4b92d201a5/capsule_sm_120.jpg?t=1791558017"
        },
        {
            "name": "My Sweet Waifu Konko",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3099780/8b1ba3d3853c368c0d3be5c4c10e2bd1158ee280/capsule_sm_120.jpg?t=1791432331"
        },
        {
            "name": "Secret Glory Hole",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3192650/36198bd73225b4ef1f7ca4aab56256e5f0ffb1b1/capsule_sm_120.jpg?t=1791051373"
        },
        {
            "name": "The Censor DX Edition",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2755480/61ba93b8e6c43b81b94e9575a3d1250f9cbfd8cc/capsule_sm_120.jpg?t=1780026620"
        },
        {
            "name": "SPITE: Taking the Boss's Wife, Sister and Mother",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4242290/eecd72b3f3ad30dce54b5ed93e3af836bccb34b3/capsule_sm_120.jpg?t=1788746594"
        },
        {
            "name": "Summer Clover",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2458860/capsule_sm_120.jpg?t=1787936457"
        },
        {
            "name": "Anthro Heat",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2236060/c00edd03bd5c2e9e9c15a51934b70f2b432940e0/capsule_sm_120.jpg?t=1782407016"
        },
        {
            "name": "Desert Stalker",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2899050/6adfa5289aaeb4b1796a032746d10f9e6042b272/capsule_sm_120.jpg?t=1766504818"
        },
        {
            "name": "Sin Spire",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3221770/6fda7078e177b91ddd8f9057a39a4aaedbae2610/capsule_sm_120.jpg?t=1769446868"
        },
        {
            "name": "WebCam: Behind The Screen",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4341260/6b9176115776de8aa6ad38d49f72e93cbfa143bc/capsule_sm_120.jpg?t=1787819002"
        },
        {
            "name": "Prince of Suburbia - Part 1",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1896170/capsule_sm_120.jpg?t=1790322555"
        },
        {
            "name": "Passion Industry",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3738950/e02f9d1670a4ebc88c8276b6556ed38ae6335971/capsule_sm_120_alt_assets_7.jpg?t=1791349345"
        },
        {
            "name": "Moka Love Relive♪",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4033150/1c5c9fbdfa7713cb0a7195fce43d1f40c8aa0e06/capsule_sm_120.jpg?t=1790737130"
        },
        {
            "name": "With the Devilish Her…",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4321510/52697aa74f2d1431aa4f4590352634d89b825425/capsule_sm_120.jpg?t=1788165264"
        },
        {
            "name": "HoneySelect2Libido DX",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1631080/capsule_sm_120.jpg?t=1666075237"
        },
        {
            "name": "Carnal Instinct",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1495320/c01f0122df7c7c287bef426ac2fa246d54f15e20/capsule_sm_120.jpg?t=1779296360"
        },
        {
            "name": "Desire Empire",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4651940/96ec7b120f442fc4ee77dd381a53255dffb5c809/capsule_sm_120.jpg?t=1784817385"
        },
        {
            "name": "Karryn's Prison",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1619750/2879784ef98a2be70820c7d08e4a8822e80b6640/capsule_sm_120.jpg?t=1791003438"
        },
        {
            "name": "Eropsychosis: The Project Elysiara",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3464000/1cb38a2ecab6904de8b475b418a51e7cdd085101/capsule_sm_120.jpg?t=1790668829"
        },
        {
            "name": "Mad Island",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2739590/capsule_sm_120.jpg?t=1747326361"
        },
        {
            "name": "Risky Business",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4147190/5d267c6d780c913b38a674ea71266bdcbd882abb/capsule_sm_120.jpg?t=1789392588"
        },
        {
            "name": "Horny Villa",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2903690/33c491a39bf39236a6d61e65fc334c0bd41fc5b6/capsule_sm_120_alt_assets_1.jpg?t=1790580305"
        },
        {
            "name": "Murders &amp; Mistresses",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3740030/80244beafe63cef56d359b6c2f056f458c9dc171/capsule_sm_120.jpg?t=1791015740"
        },
        {
            "name": "Succubus Successor: Delilah's Juicy Journey",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3628950/e87e800acd164d959b18b8d8784b51b4e8249533/capsule_sm_120_alt_assets_0.jpg?t=1790314010"
        },
        {
            "name": "Lewd Massage 💦🔞",
            "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4373950/d8f6e8eeb20e6171354903dbe94067901a9fd324/capsule_sm_120.jpg?t=1791477425"
        }
    ]
}
```