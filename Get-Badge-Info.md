# GET /profiles/:steamid/ajaxgetbadgeinfo/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/profiles/:steamid/ajaxgetbadgeinfo/:appid`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `eresult` | number | The Steam result code |
> | `badgedata` | object | The badge data |
> | `badgedata.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `badgedata.border` | number | `TODO` |
> | `badgedata.series` | number | `TODO` |
> | `badgedata.level` | number | The level |
> | `badgedata.maxlevel` | number | The maximum badge level |
> | `badgedata.name` | string | The name |
> | `badgedata.xp` | number | The badge experience points |
> | `badgedata.nextlevelname` | string | The name of the next badge level |
> | `badgedata.nextlevelxp` | number | The experience points required for the next level |
> | `badgedata.iconurl` | string | URL of the icon |
> | `badgedata.bMaxed` | object | Whether the badge is maxed out |
> | `badgedata.rgCards[]` | array | The cards |
> | `badgedata.rgCards[].name` | string | The name |
> | `badgedata.rgCards[].title` | string | The title |
> | `badgedata.rgCards[].imgurl` | string | URL of the image |
> | `badgedata.rgCards[].arturl` | string | URL of the artwork |
> | `badgedata.rgCards[].owned` | number | The number owned |
> | `badgedata.rgCards[].markethash` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/my/ajaxgetbadgeinfo/440
```
```json
{
    "eresult": 1,
    "badgedata": {
        "appid": 440,
        "border": 0,
        "series": 1,
        "level": 0,
        "maxlevel": 5,
        "name": "",
        "xp": 0,
        "nextlevelname": "Sawmill Strongmann",
        "nextlevelxp": 100,
        "iconurl": "https://shared.fastly.steamstatic.com/community_assets/images/items/440/",
        "bMaxed": null,
        "rgCards": [
            {
                "name": "DEMOMAN",
                "title": "DEMOMAN",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_c-FlCSMRCfsLLwQL-_LTVTXLyMTOdenOLSFw7HrFaMTzb_GXz5uqWRmnMF-55EFxWeKIN8WVXfZfeKUBiltNeuVqxmkV6G0t4JZEeIFe9nndFaOt9mHRGd5NSmSP5csaP11lmbERrX-vuUL2Qadfzjm96CgwhEqLoEAcoCA",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/ab32553ad265d5c01c03a96f26e0886769e06fda.png",
                "owned": 0,
                "markethash": "440-DEMOMAN (Trading Card)"
            },
            {
                "name": "ENGINEER",
                "title": "ENGINEER",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_d81NES8BJCo3PzQT8pL_eTiCuPmTHeCWPGFxrHLBeZzuIrDqs4OmSFD6dFeEoEAsEeKYBp2BLI4nXaARvi8VfrneHnkl8GRN1IpISKF_jzCAQZ-RzkHFHcZlamST3L8CL0w1kbEJoW720X7rDPYfzxjFkA01xWa0Yq62lYyA",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/9290e23066984ba4076b3171d992af4cf7a02767.png",
                "owned": 0,
                "markethash": "440-ENGINEER (Trading Card)"
            },
            {
                "name": "MEDIC",
                "title": "MEDIC",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_V-FBERqNlNcrBxVj49OPZGCOuOGXGLXSNTFhsS-FWMG3aqzKn5uyQEWvOQOB6Sg4CL_EB7CQXat_bYFBpgcVkomi5kEEgTkF8KpUedlu4nC1Fae1wnHNKdZtVkHCicMbfgVtgaUM5U77mBLqUOZ_lzngyGxdlBawcnC0",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/5a7e9137f188f907f145dbbe052ed3751904de87.png",
                "owned": 0,
                "markethash": "440-MEDIC (Trading Card)"
            },
            {
                "name": "PYRO",
                "title": "PYRO",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_I5EZCI-xhOczDnVyr8bKMTiWiajOSenCNHl9tHLMPNzzZqjP05OjCFjDLFesoQVhQLvAasjoeK5vWfUZoluhSpmS_khktSUJwIp1AJAztkyJLYehxmnlCdZxbzXamdJLdgV1jbRVjXLm1UOqUccH7xzliUBjCN0pOFg",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/cdd878d99726ab6ebdf5c2a614f041285beb5d28.png",
                "owned": 0,
                "markethash": "440-PYRO (Trading Card)"
            },
            {
                "name": "SCOUT",
                "title": "SCOUT",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_L_ltYUaNlNcrBxViq8uOJSiLyMGKQenLaGgtuSuFWNjzR-WWjs-7BEzGaQe4kRVoDeKZW7CQXat_bYFBpgcVkomi5kEEgTkF8KpUedlu4nC1Fae1wnHNKdZtVkHCicMbfgVtgaUM5U77mBLqUOZ_lzngyGxdl8T4sVMI",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/8770a2cbee93c5d5ef04d5490060dd2b1dd94a9e.png",
                "owned": 0,
                "markethash": "440-SCOUT (Trading Card)"
            },
            {
                "name": "SNIPER",
                "title": "SNIPER",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_L811dQNcqMcbHxwCm97TbGHGvbGfHK3PYRQo8S-dfYzuP9jqnse_AS22fRO4lQlpVf6AEoXoJY56fbU1_gNJJlGy1lkN4Q0Z_Jp0WKAnvySJKZ-V1nXVAfZtSni2kdMKLg1tmakdvCbHhV-7EOde70HFzS1xqHVkJMit-",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/044f6fd67bfb0c7b0183fcbcee58b767f0ed523e.png",
                "owned": 0,
                "markethash": "440-SNIPER (Trading Card)"
            },
            {
                "name": "SOLDIER",
                "title": "SOLDIER",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_L8lhJTMBefsLLwQL-_LvYGSSkOW6XKXaNHw47TbdbMz7e9jfw5OrGSzDBFbwpFVgFeKBV92NXfZfeKUBiltNeuVqxmkV6G0t4JZEeIFe9nndFaOt9mHRGd5NSmSP5csaP11lmbERrX-vuUL2Qadfzjm96CgwhEqI7fWaEKA",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/33fd1ed61e671455da452f8c5bdeb64831e586a1.png",
                "owned": 0,
                "markethash": "440-SOLDIER (Trading Card)"
            },
            {
                "name": "SPY",
                "title": "SPY",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_L7U0rbOhtP86bxFH6p-HbRS3xOjOWLHHaTlpsRLZePW3YqGej5e3HFjrISL14FgsMerxErDNfb5bLa0d_u95WqmK9yhQqSk54KsMSc1ninCxDZOl3kHFCcpIGy3KiIJDdh15nO09sW-rhAOrcL9_yhmkpX2k1sY_m",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/8800bb9c1bde779d39b12e090836921a7bc32838.png",
                "owned": 0,
                "markethash": "440-SPY (Trading Card)"
            },
            {
                "name": "HEAVY",
                "title": "HEAVY",
                "imgurl": "https://community.fastly.steamstatic.com/economy/image/IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2N0LxGVIwXpaL3_Q-FVbXKNlNcrBxVisoOTaS3CkOzTFe3iNGFhtRbJcZmDc-zD3t7nAEWzAF-ksEFsGfPRX7CQXat_bYFBpgcVkomi5kEEgTkF8KpUedlu4nC1Fae1wnHNKdZtVkHCicMbfgVtgaUM5U77mBLqUOZ_lzngyGxdlX5L977A",
                "arturl": "https://cdn.fastly.steamstatic.com/steamcommunity/public/images/items/440/1b88abf58bb3d1079da9e01c05de6f66dd58cfd4.png",
                "owned": 0,
                "markethash": "440-HEAVY (Trading Card)"
            }
        ]
    }
}
```