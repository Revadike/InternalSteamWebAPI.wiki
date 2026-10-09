# GET /contenthub/querypaginated/tags/TopRated/render

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/contenthub/querypaginated/tags/TopRated/render/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `query` | string | Yes | The search query |
> | `start` | string | No | The starting offset |
> | `count` | string | Yes | The number of items |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `v` | string | No | Version, used for cache-control (any other key name would suffice too) |
> | `tag` | string | No | `TODO` |
> | `tagid` | string | No | The tag ID |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `start` | number | The starting offset |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of items |
> | `rgSolrFacetCounts` | object | Facet counts, keyed by tag ID |
> | `rgSolrFacetCounts.:tagid` | string | The number of items with this tag |
> | `results_html` | string | HTML of the results |

## Example
```
GET https://store.steampowered.com/contenthub/querypaginated/tags/TopRated/render/?query=&start=15&count=15&cc=NL&l=english&v=4&tag=Magic&tagid=4057
```
```json
{
    "success": true,
    "start": 15,
    "pagesize": 15,
    "total_count": 40,
    "rgSolrFacetCounts": {
        "9": "10",
        "19": "19",
        "21": "26",
        "113": "6",
        "122": "24",
        "128": "2",
        "492": "21",
        "493": "7",
        "597": "10",
        "599": "6",
        "1625": "2",
        "1643": "2",
        "1645": "1",
        "1646": "4",
        "1651": "1",
        "1654": "1",
        "1659": "1",
        "1663": "1",
        "1664": "5",
        "1666": "4",
        "1667": "2",
        "1669": "2",
        "1670": "1",
        "1676": "2",
        "1677": "3",
        "1680": "1",
        "1684": "35",
        "1685": "10",
        "1687": "2",
        "1693": "3",
        "1695": "7",
        "1697": "6",
        "1698": "2",
        "1702": "4",
        "1708": "1",
        "1710": "1",
        "1714": "1",
        "1716": "5",
        "1718": "1",
        "1719": "7",
        "1720": "5",
        "1721": "1",
        "1723": "1",
        "1734": "1",
        "1736": "2",
        "1741": "3",
        "1742": "12",
        "1743": "2",
        "1751": "2",
        "1756": "4",
        "1759": "2",
        "1770": "1",
        "1773": "2",
        "1774": "1",
        "1775": "7",
        "3798": "2",
        "3799": "6",
        "3810": "3",
        "3814": "3",
        "3834": "9",
        "3839": "5",
        "3841": "7",
        "3843": "4",
        "3854": "3",
        "3859": "15",
        "3871": "14",
        "3878": "1",
        "3916": "2",
        "3934": "1",
        "3942": "2",
        "3952": "1",
        "3959": "3",
        "3964": "8",
        "3968": "3",
        "3993": "2",
        "4004": "6",
        "4026": "3",
        "4046": "3",
        "4057": "40",
        "4085": "4",
        "4094": "1",
        "4106": "4",
        "4136": "9",
        "4155": "4",
        "4166": "10",
        "4172": "9",
        "4175": "1",
        "4182": "32",
        "4191": "9",
        "4195": "3",
        "4202": "1",
        "4231": "7",
        "4236": "3",
        "4252": "1",
        "4305": "9",
        "4325": "6",
        "4342": "2",
        "4345": "4",
        "4376": "1",
        "4434": "2",
        "4474": "3",
        "4486": "2",
        "4562": "3",
        "4604": "6",
        "4608": "4",
        "4667": "2",
        "4695": "1",
        "4711": "6",
        "4726": "5",
        "4747": "4",
        "4777": "1",
        "4791": "4",
        "4840": "1",
        "4878": "2",
        "4885": "1",
        "4947": "5",
        "4975": "2",
        "5055": "1",
        "5094": "2",
        "5125": "4",
        "5153": "1",
        "5228": "1",
        "5230": "1",
        "5350": "6",
        "5379": "1",
        "5395": "2",
        "5411": "2",
        "5537": "1",
        "5547": "1",
        "5608": "2",
        "5611": "2",
        "5708": "2",
        "5711": "3",
        "5716": "4",
        "5796": "1",
        "5851": "2",
        "5900": "1",
        "5923": "4",
        "5984": "3",
        "6426": "3",
        "6506": "1",
        "6650": "4",
        "6691": "2",
        "6815": "3",
        "6869": "1",
        "6915": "1",
        "6971": "3",
        "7107": "2",
        "7108": "1",
        "7113": "1",
        "7208": "3",
        "7250": "3",
        "7368": "7",
        "7481": "5",
        "7948": "2",
        "9130": "2",
        "9204": "3",
        "9541": "1",
        "9551": "5",
        "10235": "1",
        "10397": "1",
        "10695": "4",
        "10808": "2",
        "10816": "2",
        "11014": "1",
        "11123": "1",
        "11333": "1",
        "12057": "1",
        "12095": "4",
        "12472": "1",
        "13782": "1",
        "14139": "3",
        "14720": "3",
        "15045": "1",
        "15172": "3",
        "16094": "2",
        "17305": "2",
        "17389": "1",
        "17770": "1",
        "19995": "1",
        "21725": "1",
        "21978": "2",
        "24904": "1",
        "25085": "1",
        "31275": "2",
        "31579": "1",
        "32322": "1",
        "42804": "3",
        "44868": "2",
        "87918": "1",
        "176981": "3",
        "454187": "2",
        "791774": "2",
        "916648": "2",
        "1084988": "1",
        "1091588": "1"
    },
    "results_html": "\t<a href=\"https://store.steampowered.com/app/529660/Mages_of_Mystralia/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"529660\" data-ds-itemkey=\"App_529660\" data-ds-tagids=\"[21,19,492,4057,7208,1684,122]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:529660,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/529660/capsule_184x69.jpg?t=1549569331\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Mages of Mystralia</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Adventure</span><span class=\"top_tag\">, Action</span><span class=\"top_tag\">, Indie</span><span class=\"top_tag\">, Magic</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1360450/Runeverse_The_Card_Game/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1360450\" data-ds-itemkey=\"App_1360450\" data-ds-tagids=\"[9,791774,4191,1684,4057,4325,32322]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1360450,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1360450/capsule_184x69.jpg?t=1618927930\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Runeverse: The Card Game</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Strategy</span><span class=\"top_tag\">, Card Battler</span><span class=\"top_tag\">, 3D</span><span class=\"top_tag\">, Fantasy</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/2100/Dark_Messiah_of_Might__Magic/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"2100\" data-ds-itemkey=\"App_2100\" data-ds-tagids=\"[122,3839,19,1684,4604,21,4608]\" data-ds-crtrids=\"[33075774]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:2100,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/2100/capsule_184x69.jpg?t=1447350903\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Dark Messiah of Might &amp; Magic</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">RPG</span><span class=\"top_tag\">, First-Person</span><span class=\"top_tag\">, Action</span><span class=\"top_tag\">, Fantasy</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/319250/Magicmaker/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"319250\" data-ds-itemkey=\"App_319250\" data-ds-tagids=\"[4057,21,492,122,19,4747,1625]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:319250,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/319250/capsule_184x69.jpg?t=1618250830\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Magicmaker</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Magic</span><span class=\"top_tag\">, Adventure</span><span class=\"top_tag\">, Indie</span><span class=\"top_tag\">, RPG</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/204120/LEGO_Harry_Potter_Years_57/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"204120\" data-ds-itemkey=\"App_204120\" data-ds-tagids=\"[1736,21,4057,3841,5350,19,1684]\" data-ds-crtrids=\"[34133273]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:204120,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/204120/capsule_184x69.jpg?t=1573494086\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">LEGO® Harry Potter: Years 5-7</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">LEGO</span><span class=\"top_tag\">, Adventure</span><span class=\"top_tag\">, Magic</span><span class=\"top_tag\">, Local Co-Op</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1270210/Love_of_Magic/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1270210\" data-ds-itemkey=\"App_1270210\" data-ds-tagids=\"[6650,4947,3799,12095,1742,791774,4057]\" data-ds-descids=\"[1,3,5]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1270210,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1270210/capsule_184x69.jpg?t=1629172528\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1249\"><div class=\"discount_prices\"><div class=\"discount_final_price\">12,49€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Love of Magic</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Nudity</span><span class=\"top_tag\">, Romance</span><span class=\"top_tag\">, Visual Novel</span><span class=\"top_tag\">, Sexual Content</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1114220/Gedonia/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1114220\" data-ds-itemkey=\"App_1114220\" data-ds-tagids=\"[122,1695,493,1697,4046,4057,4172]\" data-ds-crtrids=\"[33429885]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1114220,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1114220/capsule_184x69.jpg?t=1629537644\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Gedonia</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">RPG</span><span class=\"top_tag\">, Open World</span><span class=\"top_tag\">, Early Access</span><span class=\"top_tag\">, Third Person</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/360620/Spellsworn/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"360620\" data-ds-itemkey=\"App_360620\" data-ds-tagids=\"[4057,113,19,3859,492,493,4604]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:360620,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/360620/capsule_184x69.jpg?t=1626936727\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Spellsworn</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"platform_img linux\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Magic</span><span class=\"top_tag\">, Free to Play</span><span class=\"top_tag\">, Action</span><span class=\"top_tag\">, Multiplayer</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1338460/Jiangshi_x_Daoshi/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1338460\" data-ds-itemkey=\"App_1338460\" data-ds-tagids=\"[19,3799,1751,4057,4608,5716,5923]\" data-ds-descids=\"[1,2,5]\" data-ds-crtrids=\"[4220499]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1338460,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1338460/capsule_184x69.jpg?t=1605896731\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Jiangshi x Daoshi</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Action</span><span class=\"top_tag\">, Visual Novel</span><span class=\"top_tag\">, Comic Book</span><span class=\"top_tag\">, Magic</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1094390/Waltz_of_the_Wizard_Natural_Magic/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1094390\" data-ds-itemkey=\"App_1094390\" data-ds-tagids=\"[599,19,3993,4057,21978,4166,1684]\" data-ds-crtrids=\"[33019425]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1094390,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1094390/capsule_184x69.jpg?t=1628007145\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1699\"><div class=\"discount_prices\"><div class=\"discount_final_price\">16,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Waltz of the Wizard: Natural Magic</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"vr_required\">VR Only</span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Simulation</span><span class=\"top_tag\">, Action</span><span class=\"top_tag\">, Combat</span><span class=\"top_tag\">, Magic</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1271280/Rift_Wizard/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1271280\" data-ds-itemkey=\"App_1271280\" data-ds-tagids=\"[493,4747,1716,1720,1759,1677,4057]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1271280,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1271280/capsule_184x69.jpg?t=1616716970\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1249\"><div class=\"discount_prices\"><div class=\"discount_final_price\">12,49€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Rift Wizard</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Early Access</span><span class=\"top_tag\">, Character Customization</span><span class=\"top_tag\">, Roguelike</span><span class=\"top_tag\">, Dungeon Crawler</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/211340/Magical_Diary_Horse_Hall/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"211340\" data-ds-itemkey=\"App_211340\" data-ds-tagids=\"[3799,9551,4085,7208,122,492,1684]\" data-ds-crtrids=\"[32939083,34224829]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:211340,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/211340/capsule_184x69.jpg?t=1608933995\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"1299\"><div class=\"discount_prices\"><div class=\"discount_final_price\">12,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Magical Diary: Horse Hall</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Visual Novel</span><span class=\"top_tag\">, Dating Sim</span><span class=\"top_tag\">, Anime</span><span class=\"top_tag\">, Female Protagonist</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1623880/Noob__Les_SansFactions/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1623880\" data-ds-itemkey=\"App_1623880\" data-ds-tagids=\"[122,21,4325,1742,17305,4004,4474]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1623880,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1623880/capsule_184x69.jpg?t=1625184466\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"2500\"><div class=\"discount_prices\"><div class=\"discount_final_price\">25,--€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Noob - Les Sans-Factions</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">RPG</span><span class=\"top_tag\">, Adventure</span><span class=\"top_tag\">, Turn-Based Combat</span><span class=\"top_tag\">, Story Rich</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1112930/Dredgers/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1112930\" data-ds-itemkey=\"App_1112930\" data-ds-tagids=\"[42804,454187,1646,4155,1720,4057,1716]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1112930,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1112930/capsule_184x69.jpg?t=1574471156\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">Dredgers</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">Action Roguelike</span><span class=\"top_tag\">, Traditional Roguelike</span><span class=\"top_tag\">, Hack and Slash</span><span class=\"top_tag\">, Class-Based</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t\t<a href=\"https://store.steampowered.com/app/1536070/_/?snr=1_241_4_magic_tab-TopRated_2\" class=\"tab_item  \"  data-ds-appid=\"1536070\" data-ds-itemkey=\"App_1536070\" data-ds-tagids=\"[122,1742,6971,4182,4191,1684,16094]\" data-ds-crtrids=\"[34975675]\" onmouseover=\"GameHover( this, event, 'global_hover', {&quot;type&quot;:&quot;app&quot;,&quot;id&quot;:1536070,&quot;params&quot;:{&quot;bDisableHover&quot;:false},&quot;v6&quot;:1} );\" onmouseout=\"HideGameHover( this, event, 'global_hover' )\">\r\n\t\t<div class=\"tab_item_cap\">\r\n\t\t\t<img class=\"tab_item_cap_img\" src=\"https://cdn.akamai.steamstatic.com/steam/apps/1536070/capsule_184x69.jpg?t=1627366653\" >\r\n\t\t</div>\r\n\t\t\t\t<div class=\"discount_block tab_item_discount no_discount\" data-price-final=\"659\"><div class=\"discount_prices\"><div class=\"discount_final_price\">6,59€</div></div></div>\t\t<div class=\"tab_item_content\">\r\n\t\t\t<div class=\"tab_item_name\">仙剑奇侠传三</div>\r\n\t\t\t<div class=\"tab_item_details\">\r\n\t\t\t\t<span class=\"platform_img win\"></span>\t\t\t\t<div class=\"tab_item_top_tags\"><span class=\"top_tag\">RPG</span><span class=\"top_tag\">, Story Rich</span><span class=\"top_tag\">, Multiple Endings</span><span class=\"top_tag\">, Singleplayer</span></div>\r\n\t\t\t</div>\r\n\t\t</div>\r\n\t\t<div style=\"clear: both;\"></div>\r\n\t</a>\r\n\t"
}
```