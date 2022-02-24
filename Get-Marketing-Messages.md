# GET /api/messages

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/messages/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | `TODO` | Country code |
> | `l` | string | `TODO` | Language |
> | `gids` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]gid` | string | `TODO` |
> | `[]linkurl` | string | `TODO` |
> | `[]button_text` | string | `TODO` |
> | `[]partner` | string | `TODO` |
> | `[]legal_text` | string | `TODO` |
> | `[]image` | string | `TODO` |
> | `[]association` | object | `TODO` |
> | `[]association.type` | number | `TODO` |
> | `[]association.id` | number | `TODO` |
> | `[]windows` | boolean | `TODO` |
> | `[]mac` | boolean | `TODO` |
> | `[]linux` | boolean | `TODO` |
> | `[]full_gamepad` | boolean | `TODO` |

## Example
```
GET https://store.steampowered.com/api/messages/?cc=NL&l=english&gids=8289723263287473132,542019106170184148,6484294142004217414,3454401088400800498,4912530843213122558,1959368132383897997,6041881567964389239,3048274785051851576,1991333140448571214,2010781778034165194,4528256959408042268,6199387039066139790,2071330774527610964,6105827301041667419
```
```json
[
    {
        "gid": "8289723263287473132",
        "linkurl": "https://store.steampowered.com/app/768520",
        "button_text": "Click for details",
        "partner": "505 Games",
        "legal_text": "&copy; 2021 Valve Corporation and 505 Games.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/8289723263287473132/images/english.gif",
        "association": {
            "type": 1,
            "id": 768520
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": false
    },
    {
        "gid": "542019106170184148",
        "linkurl": "https://store.steampowered.com/app/1634040",
        "button_text": "Click for details",
        "partner": "",
        "legal_text": "© Valve Corporation\r\n©CAPCOM CO., LTD. ALL RIGHTS RESERVED.\r\n©2015-2021 and BEHAVIOUR, DEAD BY DAYLIGHT and other related trademarks and logos belong to Behaviour Interactive Inc. All rights reserved",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/542019106170184148/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1634040
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "6484294142004217414",
        "linkurl": "https://store.steampowered.com/sale/BandaiNamcoPublisherWeekend2021",
        "button_text": "Click for details",
        "partner": "BANDAI NAMCO Entertainment",
        "legal_text": "&copy; 2021 Valve Corporation and BANDAI NAMCO Entertainment.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/6484294142004217414/images/message_image.gif"
    },
    {
        "gid": "3454401088400800498",
        "linkurl": "https://store.steampowered.com/app/1076200",
        "button_text": "Play now",
        "partner": " Nacon",
        "legal_text": "&copy; 2021 Valve Corporation and  Nacon.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/3454401088400800498/images/message_image.gif",
        "association": {
            "type": 1,
            "id": 1076200
        },
        "windows": true,
        "mac": true,
        "linux": false,
        "full_gamepad": false
    },
    {
        "gid": "4912530843213122558",
        "linkurl": "https://store.steampowered.com/sale/SeasonOfPride2021",
        "button_text": "Click for details",
        "partner": "Midboss",
        "legal_text": "&copy; 2021 Valve Corporation and Midboss.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/4912530843213122558/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1352490
        },
        "windows": true,
        "mac": true,
        "linux": true,
        "full_gamepad": false
    },
    {
        "gid": "1959368132383897997",
        "linkurl": "https://store.steampowered.com/app/1445990",
        "button_text": "Click for details",
        "partner": "Electronic Arts",
        "legal_text": "&copy; 2021 Valve Corporation and Electronic Arts.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/1959368132383897997/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1445990
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "6041881567964389239",
        "linkurl": "https://store.steampowered.com/app/1519350",
        "button_text": "Click for details",
        "partner": "Electronic Arts",
        "legal_text": "&copy; 2021 Valve Corporation and Electronic Arts.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/6041881567964389239/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1519350
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "3048274785051851576",
        "linkurl": "https://store.steampowered.com/app/1601350",
        "button_text": "Click for details",
        "partner": "Paradox Interactive",
        "legal_text": "&copy; 2021 Valve Corporation and Paradox Interactive.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/3048274785051851576/images/SteamIM_PA_SC.gif",
        "association": {
            "type": 1,
            "id": 1601350
        },
        "windows": true,
        "mac": true,
        "linux": true,
        "full_gamepad": false
    },
    {
        "gid": "1991333140448571214",
        "linkurl": "https://store.steampowered.com/app/945360",
        "button_text": "Click for details",
        "partner": " Innersloth",
        "legal_text": "&copy; 2021 Valve Corporation and  Innersloth.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/1991333140448571214/images/english.jpg",
        "association": {
            "type": 1,
            "id": 945360
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": false
    },
    {
        "gid": "2010781778034165194",
        "linkurl": "https://store.steampowered.com/app/1634040",
        "button_text": "Click for details",
        "partner": "",
        "legal_text": "© Valve Corporation\r\n©CAPCOM CO., LTD. ALL RIGHTS RESERVED.\r\n©2015-2021 and BEHAVIOUR, DEAD BY DAYLIGHT and other related trademarks and logos belong to Behaviour Interactive Inc. All rights reserved",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/2010781778034165194/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1634040
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "4528256959408042268",
        "linkurl": "https://store.steampowered.com/app/1088850",
        "button_text": "Pre-Purchase Now",
        "partner": "Square Enix",
        "legal_text": "&copy; 2021 Valve Corporation and Square Enix.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/4528256959408042268/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1088850
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "6199387039066139790",
        "linkurl": "https://store.steampowered.com/app/1265920",
        "button_text": "Click for details",
        "partner": " Square Enix",
        "legal_text": "&copy; 2021 Valve Corporation and  Square Enix.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/6199387039066139790/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1265920
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "2071330774527610964",
        "linkurl": "https://store.steampowered.com/app/1643320",
        "button_text": "Click for details",
        "partner": " GSC Game World",
        "legal_text": "&copy; 2021 Valve Corporation and  GSC Game World.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/2071330774527610964/images/english.jpg",
        "association": {
            "type": 1,
            "id": 1643320
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": true
    },
    {
        "gid": "6105827301041667419",
        "linkurl": "https://store.steampowered.com/app/109600",
        "button_text": "Click for details",
        "partner": "Perfect World Entertainment",
        "legal_text": "&copy; 2021 Valve Corporation and Perfect World Entertainment.<br />\r\nAll Trademarks are property of their respective owners in the US and other countries.",
        "image": "https://cdn.akamai.steamstatic.com/steam/marketing/6105827301041667419/images/english.jpg",
        "association": {
            "type": 1,
            "id": 109600
        },
        "windows": true,
        "mac": false,
        "linux": false,
        "full_gamepad": false
    }
]
```