# GET /actions/GameAvatars/

Returns the game avatars that can be used as a profile avatar.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/GameAvatars/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `json` | string | No | Whether to return JSON (`1`) instead of HTML |
> | `l` | string | No | Language |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `baseAvaLink` | string | The base URL of the avatar images |
> | `rgRecentGames[]` | array | The game avatars of the user's recently played games |
> | `rgRecentGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgRecentGames[].name` | string | The name |
> | `rgRecentGames[].avatar_count` | number | The number of avatars |
> | `rgRecentGames[].avatars[]` | array | The avatars |
> | `rgRecentGames[].avatars[].ordinal` | number | The position of the avatar in the game's avatar list |
> | `rgRecentGames[].avatars[].avatar_hash` | string | The hash of the avatar image |
> | `rgOwnedGames[]` | array | The game avatars of the user's owned games |
> | `rgOwnedGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgOwnedGames[].name` | string | The name |
> | `rgOwnedGames[].avatar_count` | number | The number of avatars |
> | `rgOwnedGames[].avatars[]` | array | The avatars |
> | `rgOwnedGames[].avatars[].ordinal` | number | The position of the avatar in the game's avatar list |
> | `rgOwnedGames[].avatars[].avatar_hash` | string | The hash of the avatar image |
> | `rgOtherGames[]` | array | The game avatars of other games |
> | `rgOtherGames[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgOtherGames[].name` | string | The name |
> | `rgOtherGames[].avatar_count` | number | The number of avatars |
> | `rgOtherGames[].avatars[]` | array | The avatars |
> | `rgOtherGames[].avatars[].ordinal` | number | The position of the avatar in the game's avatar list |
> | `rgOtherGames[].avatars[].avatar_hash` | string | The hash of the avatar image |

## Example
```
GET https://steamcommunity.com/actions/GameAvatars/?json=1&l=english
```
```json
{
    "baseAvaLink": "https://cdn.akamai.steamstatic.com/steamcommunity/public/images/avatars/",
    "rgRecentGames": [],
    "rgOwnedGames": [],
    "rgOtherGames": [
        {
            "appid": 3884200,
            "name": "Acceptable Losses",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "2560c449f5334b8bc0dbaaf3d8c23cac515d5ea0"
                }
            ]
        },
        {
            "appid": 3304350,
            "name": "Ambush All Sides",
            "avatar_count": 3,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "1adb3b3e7e7f184eb97f93b7f0cad02891e7cad5"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "1adb3b3e7e7f184eb97f93b7f0cad02891e7cad5"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "1adb3b3e7e7f184eb97f93b7f0cad02891e7cad5"
                }
            ]
        },
        {
            "appid": 475250,
            "name": "Ashbourne",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "4a8ee8981c05132d575f4c7135c53b2afde4c2aa"
                }
            ]
        },
        {
            "appid": 2155350,
            "name": "B.o.W II VR",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "a44fe18a0e0cec63447261be0003b29a373bdbe9"
                }
            ]
        },
        {
            "appid": 1180650,
            "name": "Bakemono",
            "avatar_count": 2,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "cf821f4955fd3f9d085d8b76c48ac3dc935df8b6"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "2b4d00258849b6a3808fe8a47cde10c454733fe7"
                }
            ]
        },
        {
            "appid": 719890,
            "name": "Beasts of Bermuda",
            "avatar_count": 29,
            "avatars": [
                {
                    "ordinal": 1,
                    "avatar_hash": "2060254988df9f41af00f0e48e0a67acd0951ac1"
                },
                {
                    "ordinal": 7,
                    "avatar_hash": "7155a161d413752178727d1d50e439635cc38dac"
                },
                {
                    "ordinal": 8,
                    "avatar_hash": "441de87ae5d30637d8abc50452d60fb849f673da"
                },
                {
                    "ordinal": 19,
                    "avatar_hash": "67e33a9aaa5790f8740f0742c04d7dde3ec9b04b"
                },
                {
                    "ordinal": 24,
                    "avatar_hash": "e44a534ee26c51e51832607e4a922e06a1f81091"
                },
                {
                    "ordinal": 27,
                    "avatar_hash": "9c120929ee2f19706b8fa0401716eb1d055eaf8e"
                }
            ]
        },
        {
            "appid": 939410,
            "name": "Bloody Mary: Forgotten Curse",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "e82537eec3ff53cfccf7d608a770fe142e5c3d2e"
                }
            ]
        },
        {
            "appid": 1911770,
            "name": "Brawler BOTS!",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "c62ddeaa12a8617df705f465f3adce798dd53222"
                }
            ]
        },
        {
            "appid": 2242330,
            "name": "Bucko",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "f15cbaa6ae1d90ff041cdd48d6eb5752cd15492b"
                }
            ]
        },
        {
            "appid": 2699810,
            "name": "Bumper Cats",
            "avatar_count": 2,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "65ee61e211a6301002cd55cb8a2614e5d1c77880"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "4a38bd13eeeba19dca6b0f7538002bdb00ce2ac4"
                }
            ]
        },
        {
            "appid": 474980,
            "name": "Cat President ~A More Purrfect Union~",
            "avatar_count": 6,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "09a31e7b12ac1ea02d247fa262f441bb299b66fd"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "56149d4aed5da85672e0346c4919f577d7728e06"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "6cfd50534b68f0b14315213229ccdf19ba0f5c10"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "68714294da644d8339ef2468823a75ff99f74dd5"
                },
                {
                    "ordinal": 4,
                    "avatar_hash": "d9c2114052a07c5ca58187ecc04171abb49d5b3e"
                },
                {
                    "ordinal": 5,
                    "avatar_hash": "4ca8a0184584750d5967bf214e7c7cdc36298ecd"
                }
            ]
        },
        {
            "appid": 2331610,
            "name": "ChatWaifu",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "47805e565d50d0b7f4ae09b69b4a3fdee99eef70"
                }
            ]
        },
        {
            "appid": 4542030,
            "name": "Dayi Immortal Clan",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "47c05ba9b628ba81543d18383a9afe84fb309fa5"
                }
            ]
        },
        {
            "appid": 3231480,
            "name": "Dreamspring",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "21fe5f692f39d75efdc51a021ffa1fb43657b241"
                }
            ]
        },
        {
            "appid": 4008880,
            "name": "Dungeon Rumble Demo",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "fe46ccea3a9ac2c6b5c0d5fa26cc47b820666692"
                }
            ]
        },
        {
            "appid": 2257820,
            "name": "Eru Anou Playtest",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "3b5444d58323fe15564f78b0f167e20c30353665"
                }
            ]
        },
        {
            "appid": 3190530,
            "name": "Fight For Mi",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "1aa1c5accb73f2429eda4ecdb80c9aeb225e8e91"
                }
            ]
        },
        {
            "appid": 3069130,
            "name": "FLASHLOOP",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "164b6ba5b86aafa130cad7db30c6297bb0091692"
                }
            ]
        },
        {
            "appid": 3475600,
            "name": "FriendShapes",
            "avatar_count": 34,
            "avatars": [
                {
                    "ordinal": 4,
                    "avatar_hash": "805562820bcbc33a479f4460c72604cf5ff3abae"
                },
                {
                    "ordinal": 8,
                    "avatar_hash": "085047e68d30907eff8d2eb551d93eedd7781df3"
                },
                {
                    "ordinal": 10,
                    "avatar_hash": "33ea85123f6347203ca588afd69c1f85f6884f30"
                },
                {
                    "ordinal": 12,
                    "avatar_hash": "f6a9486b276d5b4e0c9ebecc42f4363322d47421"
                },
                {
                    "ordinal": 22,
                    "avatar_hash": "3302aa385c499f609a56e2d19c720fce629abf65"
                },
                {
                    "ordinal": 32,
                    "avatar_hash": "f44af2558c6c74cfa3867c0702249ba34d5af1d3"
                }
            ]
        },
        {
            "appid": 3071030,
            "name": "HackSlash",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "5b6173fae17eb90a91ab687742f36a7a79284487"
                }
            ]
        },
        {
            "appid": 1569350,
            "name": "I Make Saints (Steam Edition)",
            "avatar_count": 4,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "23f8b58b6204c5913a2741eb5ba641c7be29cfd9"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "20813d237cbe3747b4df19ffe773db2a83ce1363"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "c0c3c594a43e2ddadbe82eb46a1cd32330688a71"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "719bba790c274ed812bf40af04770e34e658efb5"
                }
            ]
        },
        {
            "appid": 1235570,
            "name": "Indian Army - Mission POK ",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "36e548b825fb1f5125365099477a93940dfe92b4"
                }
            ]
        },
        {
            "appid": 2059070,
            "name": "Isotopia",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "0df7478e2f9731667f6044a886d56abd404b7f09"
                }
            ]
        },
        {
            "appid": 3665430,
            "name": "Kaporanga",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "81f5f8ff37bf661c4c847b5b9afb89e5c8df458a"
                }
            ]
        },
        {
            "appid": 1269520,
            "name": "Let Me Out",
            "avatar_count": 2,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "70af7de0ab3ef083c04d7b07304dee8bfe5d1ec5"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "7e184999e61bb399c83d66c1cbd888203010789c"
                }
            ]
        },
        {
            "appid": 875310,
            "name": "LIBERATED",
            "avatar_count": 14,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "043ee380c5e51c1b28cf813fd9fa232120270aa7"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "3db1c48271b21d0adc804fb4b822fbedc6193eca"
                },
                {
                    "ordinal": 8,
                    "avatar_hash": "a9995fce81369f49700bdcca48954e89c30d5bc6"
                },
                {
                    "ordinal": 10,
                    "avatar_hash": "063be10437e242ab2ecea0aaa1ea47c540fd096a"
                },
                {
                    "ordinal": 11,
                    "avatar_hash": "9e1aa3036d8202379b30f72b666ed82598bce1b6"
                },
                {
                    "ordinal": 13,
                    "avatar_hash": "659e227818ae8bc59aeff6e5571e0bb300cdb3ec"
                }
            ]
        },
        {
            "appid": 788820,
            "name": "Lightning War",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "4074d0512cc0de496fef1552ecd176daada9fe9e"
                }
            ]
        },
        {
            "appid": 2966100,
            "name": "Manludo 2",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "ca9d1dfceb171cbcd78f771cf9c8290607f174d8"
                }
            ]
        },
        {
            "appid": 438210,
            "name": "MULE Returns",
            "avatar_count": 8,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "fcb588c527baca5c9831626fab4272bf19ee0e70"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "15d98d3cedf6a0972c71bf34258680b251814360"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "dabff5e19bc8318c98d0cdc5a3916a48ce5dc536"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "be2c6344956ef5fe1110178b1c462e81936e0e87"
                },
                {
                    "ordinal": 4,
                    "avatar_hash": "847d742b14cc9db6924f42c5b19cbed93010419e"
                },
                {
                    "ordinal": 7,
                    "avatar_hash": "ecef785dc24c4f505bd5b071e3c59fc478a7d2a3"
                }
            ]
        },
        {
            "appid": 738640,
            "name": "Naval Legends",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "ab666b1b5a825a9469621132c7b348d62ca29a6d"
                }
            ]
        },
        {
            "appid": 3019150,
            "name": "Once Upon A Baby",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "be19726013c12852ed5892dbbc90cd47a214ccd5"
                }
            ]
        },
        {
            "appid": 669760,
            "name": "One Bit",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "b4debdd0776ab54629b737228eb59385cf7f58e7"
                }
            ]
        },
        {
            "appid": 3909120,
            "name": "Picaro",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "75f632fcfb19858181e1d5d854af610562f5d4d1"
                }
            ]
        },
        {
            "appid": 3592430,
            "name": "Primo's Dungeon",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "821864ad4cb8f8e11d4b0fe95a35a6b2638e4642"
                }
            ]
        },
        {
            "appid": 3826570,
            "name": "Red Fox: Exploration on the the Red Fox Island",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "89d55c73964adf91ee055c282e71ed2b8db1f8cc"
                }
            ]
        },
        {
            "appid": 2848470,
            "name": "Rosetta",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "13272e80b5d3f9c2d97342b722d8f93c6fc8ec8a"
                }
            ]
        },
        {
            "appid": 2709870,
            "name": "Run and Retry",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "f56b508d78478f2ba57173039cf6af25311c68db"
                }
            ]
        },
        {
            "appid": 1802080,
            "name": "SGS Operation Hawaii",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "3971f6d45ddd730e040e74bfab7a05d07f1266ad"
                }
            ]
        },
        {
            "appid": 3765030,
            "name": "Sophie in the Tangled World",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "843ea5456a8b3cf915bd59411e2b25eb501e4c27"
                }
            ]
        },
        {
            "appid": 1815330,
            "name": "Swelter",
            "avatar_count": 4,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "0c7ab4ce7d56b22dd9ffbd62d56ffec92d74e9f9"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "8e9494739349f8069744deda3b1048fd130d426f"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "e280008e5e8495653d7b4a7e4ba53237b9dbb8ff"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "9ef5e84916e41c7c3f8b839016c5353258950d6c"
                }
            ]
        },
        {
            "appid": 533470,
            "name": "The Cube Hotel（Ning's Wing 2）",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "0cb90b4b06c45b23c949322a0b283e4110837fd7"
                }
            ]
        },
        {
            "appid": 3060060,
            "name": "Titanium Nephilim",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "7a604314052e77ad80e632cd0acd92ab7e3baa85"
                }
            ]
        },
        {
            "appid": 2688010,
            "name": "TRETIS",
            "avatar_count": 3,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "425a6d0e7e3c6aee5e607d33b4a7f1f494a8dee7"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "b85763a09e2504785bce3c3f41110295f269b495"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "9a72926e2b21cf6c183d9c3f2ed73ce21c567592"
                }
            ]
        },
        {
            "appid": 1444490,
            "name": "Why pizza?",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "d85de5b8b58742f2cda94bdfc83ee6a3532ea341"
                }
            ]
        },
        {
            "appid": 3446130,
            "name": "Windwoven",
            "avatar_count": 2,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "bd63a8958f4b5a6a646ff055b9e9dd1d704c3607"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "5459404e8e099c65fbd2fa20864b321bfff67471"
                }
            ]
        },
        {
            "appid": 2186130,
            "name": "Zarlor Mercenary",
            "avatar_count": 2,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "9ccd812723128722098f46e5c01bd9ac5d929be9"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "fbd645f0ef9927d22f2cf24b527c974f09b7f271"
                }
            ]
        },
        {
            "appid": 308420,
            "name": "Ziggurat",
            "avatar_count": 6,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "973eb9936dd6e004400939ee9193a2881687106a"
                },
                {
                    "ordinal": 1,
                    "avatar_hash": "494607c398c37fa617551a84acc5b128f43d840f"
                },
                {
                    "ordinal": 2,
                    "avatar_hash": "f840683de7fcf203844b7fc36a487171e1289155"
                },
                {
                    "ordinal": 3,
                    "avatar_hash": "eaa33b80f7eb64ce4317bfcd657ea92d1aeb2265"
                },
                {
                    "ordinal": 4,
                    "avatar_hash": "44544996a661525aa14346425d21e557da012678"
                },
                {
                    "ordinal": 5,
                    "avatar_hash": "83a5625476fb41fb1c82854ddad5ca474d04c811"
                }
            ]
        },
        {
            "appid": 2163000,
            "name": "缄默咖啡厅",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "c998e8630c2179014c23d69a9d1c0bc3b860706b"
                }
            ]
        },
        {
            "appid": 780970,
            "name": "美食梦工厂：研发美食开心制作糖果模拟经营养成",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "ceed01031b6dc2450807aba0a0c511773b25cd40"
                }
            ]
        },
        {
            "appid": 682490,
            "name": "鬼山",
            "avatar_count": 1,
            "avatars": [
                {
                    "ordinal": 0,
                    "avatar_hash": "c3ceb7cc5a723f61579221b0edaee8b6f0fbbf67"
                }
            ]
        }
    ]
}
```
