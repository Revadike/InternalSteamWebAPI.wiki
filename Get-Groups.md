# GET /profiles/:steamid/ajaxgroupinvite

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/profiles/:steamid/ajaxgroupinvite`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `select_primary` | string | `TODO` | `TODO` |
> | `json` | string | `TODO` | `TODO` |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]steamid` | string | `TODO` |
> | `[]name` | string | `TODO` |
> | `[]avatarHash` | string | `TODO` |


## Example
```
GET https://steamcommunity.com/id/revadike/ajaxgroupinvite?select_primary=1&json=1
```
```json
[
    {
        "steamid": "103582791463300514",
        "name": "Back to Basic Reviews",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791463300516",
        "name": "Back2Basic Reviews",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791463417283",
        "name": "CuratorDB",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791439149800",
        "name": "GreenDB",
        "avatarHash": "ed8326e81ae7bd6b8ea57383f194f0f36da2d272"
    },
    {
        "steamid": "103582791437417301",
        "name": "GreenlightGameCrew",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791439754739",
        "name": "IYGameStudio",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791466466466",
        "name": "MalikQayum",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791454212709",
        "name": "Samoliotik Official Group",
        "avatarHash": "fb029cb6d5ecff1072b4d595f3affff5be48baf9"
    },
    {
        "steamid": "103582791458661997",
        "name": "Steaм_Direct",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791434398136",
        "name": "Badges Collectors",
        "avatarHash": "cf0a3686e81649027de0ec26697b8d0e8f3eab96"
    },
    {
        "steamid": "103582791457927349",
        "name": "BiddingWars",
        "avatarHash": "fc1c08edafed1dcd7a7ff513a43bc3011b9ef369"
    },
    {
        "steamid": "103582791433577547",
        "name": "Big Picture",
        "avatarHash": "160d0ea47303bd7eb364c7bcf686286b5feafb16"
    },
    {
        "steamid": "103582791433584788",
        "name": "Bootstrapper Beta",
        "avatarHash": "0df7f7276118d399fec4ca763db03a051e6467f5"
    },
    {
        "steamid": "103582791433418659",
        "name": "Club 7000",
        "avatarHash": "7aae84f5ec0c364ed2cecda22a822b7e3a01a8b0"
    },
    {
        "steamid": "103582791431776478",
        "name": "Games Collectors",
        "avatarHash": "5f0f4b694c9f867826f36b943771135ee65e8ef5"
    },
    {
        "steamid": "103582791465417342",
        "name": "Github Curator",
        "avatarHash": "275cd759675d0e19dcf40e311928e09e2c46a500"
    },
    {
        "steamid": "103582791433447165",
        "name": "Greenlight Dev",
        "avatarHash": "b04b17f5f888f17d97375b3cb8d14ce402a1fd1e"
    },
    {
        "steamid": "103582791458331098",
        "name": "Happy Kennel Clearance House",
        "avatarHash": "f26cfb169e0b98ede49fcfad93290fa380710065"
    },
    {
        "steamid": "103582791432924331",
        "name": "Indiegala",
        "avatarHash": "fc3e617bcc9c61144ae548b5d2469d3288c2534d"
    },
    {
        "steamid": "103582791433470878",
        "name": "Open Source Filmmaker",
        "avatarHash": "66b2eea80cedc57a1c4b76493175347f725754c0"
    },
    {
        "steamid": "103582791429523258",
        "name": "PC Gamer",
        "avatarHash": "34d4bab3b6498bb01628743690073644276faa4a"
    },
    {
        "steamid": "103582791435030951",
        "name": "Removed Games Collectors",
        "avatarHash": "ead110655c8169284d74b17a4d2c2e45eee6734e"
    },
    {
        "steamid": "103582791461894671",
        "name": "Reviews of Stefan8000",
        "avatarHash": "183568f1476b90879ee753e7e2b7fe6ecfa4ee22"
    },
    {
        "steamid": "103582791439337890",
        "name": "S.T Community",
        "avatarHash": "73af84344b44debd0754eb390c6e5723fd636175"
    },
    {
        "steamid": "103582791441458975",
        "name": "SCORE THE GAME",
        "avatarHash": "773083b46a7726a0242e8a2e057343e9247b706a"
    },
    {
        "steamid": "103582791429848363",
        "name": "SPUFU",
        "avatarHash": "ac7ace9676d5d90413acdb32a7d2a10f31f07752"
    },
    {
        "steamid": "103582791436709612",
        "name": "Soccer Legend Online",
        "avatarHash": "773083b46a7726a0242e8a2e057343e9247b706a"
    },
    {
        "steamid": "103582791436817687",
        "name": "Steam Broadcasting",
        "avatarHash": "3311c2652b059eb06bd788ea7320025e14618360"
    },
    {
        "steamid": "103582791464594027",
        "name": "Steam Chat App",
        "avatarHash": "49c1795eeac0bb02e7e03f96c9a68eb9ba23eb30"
    },
    {
        "steamid": "103582791433918461",
        "name": "Steam Client Beta",
        "avatarHash": "9b62d03b03693bbffa90947d8435f5238ea86cac"
    },
    {
        "steamid": "103582791433833633",
        "name": "Steam Community Market",
        "avatarHash": "c2a1ea55de62d4ec03f0f9ca9dfa85f2b14112c2"
    },
    {
        "steamid": "103582791434636960",
        "name": "Steam Family Sharing",
        "avatarHash": "de0447b6d0b23d766f804e0923706a8642b5fc3d"
    },
    {
        "steamid": "103582791434899839",
        "name": "Steam Family View",
        "avatarHash": "0e560b51cb8e3ac4124ae4a6e022a8918aef76cd"
    },
    {
        "steamid": "103582791438006163",
        "name": "Steam Guard Mobile Authenticator Beta",
        "avatarHash": "15fcbaa07164de80d4952945de3e35252f44f638"
    },
    {
        "steamid": "103582791464665339",
        "name": "Steam Labs",
        "avatarHash": "b8a89f00e21a66e926a670ae671284d722136e53"
    },
    {
        "steamid": "103582791435112065",
        "name": "Steam Music",
        "avatarHash": "2d5991a0262ba7e1cd7d7266b2557911693e9d11"
    },
    {
        "steamid": "103582791434796278",
        "name": "Steam Remote Play",
        "avatarHash": "4302a6bc64a305889d41eafa5fb9aca52108cd98"
    },
    {
        "steamid": "103582791434277245",
        "name": "Steam Trading Cards Group",
        "avatarHash": "2ce81e0b8f1c748f86d1ca4230a7f45dd0b906b1"
    },
    {
        "steamid": "103582791430938503",
        "name": "Steam Translation - Danish",
        "avatarHash": "777c968752a9d6a69e590ca193f2a91fda23bb51"
    },
    {
        "steamid": "103582791434672565",
        "name": "Steam Universe",
        "avatarHash": "e34e65ef2ef16093d4428c930fbcc42490522ed3"
    },
    {
        "steamid": "103582791461873902",
        "name": "SteamCreatorHomepageBeta",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791434298690",
        "name": "SteamDB",
        "avatarHash": "17f0a168bf8ad6acc98f69dcd0a1c28aea95b726"
    },
    {
        "steamid": "103582791461163536",
        "name": "Store Broadcast Beta",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791457598412",
        "name": "StεamApis",
        "avatarHash": "3e264835c79bc4f6ff628bb1130945374848ebb2"
    },
    {
        "steamid": "103582791438079445",
        "name": "St​eamRE",
        "avatarHash": "f3608feb95482e0da6a88d663f3387d7f50deaef"
    },
    {
        "steamid": "103582791435699638",
        "name": "Summer Adventure 2014",
        "avatarHash": "7a932d2cee77cdc3a2a69d4396ba6a46e0399d1e"
    },
    {
        "steamid": "103582791441227082",
        "name": "Team Fortress 2 Competitive Beta",
        "avatarHash": "f1a850c5efc85ca5b66f86f821c29429b1346770"
    },
    {
        "steamid": "103582791432210729",
        "name": "TechieAnalyst.net",
        "avatarHash": "e5b623d0fc852e8123d2848791254e0915e3f5a4"
    },
    {
        "steamid": "103582791433470748",
        "name": "The New Steam Community Beta",
        "avatarHash": "86ec8e7e1d0539c592d9ff18e8bea744626e7153"
    },
    {
        "steamid": "103582791435670393",
        "name": "Trade Matcher",
        "avatarHash": "c301a5769693c0181bee2f29ef24dba9aee59bfe"
    },
    {
        "steamid": "103582791432720446",
        "name": "Traders Guild",
        "avatarHash": "ec654e038b9247c9dfeb86f62c888ffa4aab0e20"
    },
    {
        "steamid": "103582791434506049",
        "name": "Valve Pipeline",
        "avatarHash": "b392cba91e988b6531ca195ef9ad4ba927fce363"
    },
    {
        "steamid": "103582791433738269",
        "name": "Valve Store",
        "avatarHash": "3ac3e481496fd07b5c8227b88943fd03d7dc17d3"
    },
    {
        "steamid": "103582791432943084",
        "name": "VλlveTime",
        "avatarHash": "917ba3cbb08aab6240520ca84dae58dcb06b067f"
    },
    {
        "steamid": "103582791435500774",
        "name": "WGN Chat",
        "avatarHash": "fe496c03823f812b8b133ba2659b677baf4c11fa"
    },
    {
        "steamid": "103582791433929779",
        "name": "Web API Devs",
        "avatarHash": "82b5db061e46c26a6f6a79383d6f46531635c242"
    },
    {
        "steamid": "103582791463308230",
        "name": "curatortestgrouptest2test",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791429525223",
        "name": "denmark",
        "avatarHash": "c2d509bee625b634df0fe844bbf30d32520fa9fd"
    },
    {
        "steamid": "103582791463300522",
        "name": "pcgameit",
        "avatarHash": "8d3eb5dab46e4b69f9fb0efeae3db6b2fd54fc5e"
    },
    {
        "steamid": "103582791469443331",
        "name": "pcgameit playtest",
        "avatarHash": "658d999252573b3e8211556b88ecd00e73dbaad1"
    },
    {
        "steamid": "103582791432785733",
        "name": "sAPI",
        "avatarHash": "50a3e3f8f24642087445bd2bba72837eb18cb601"
    },
    {
        "steamid": "103582791458703782",
        "name": "",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791432902485",
        "name": "Counter-Strike: Global Offensive",
        "avatarHash": "69f7ebe2735c366c65c0b33dae00e12dc40edbe4"
    },
    {
        "steamid": "103582791433224455",
        "name": "Dota 2",
        "avatarHash": "0bbb630d63262dd66d2fdd0f7d37e8661a410075"
    },
    {
        "steamid": "103582791436876355",
        "name": "Holiday Sale 2014",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791440550385",
        "name": "Holiday Sale 2015",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791434412888",
        "name": "Source SDK",
        "avatarHash": "50dd8fa4ea86581b1986e8b1d0560d58f41912ac"
    },
    {
        "steamid": "103582791457441778",
        "name": "Steam Audio",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    },
    {
        "steamid": "103582791457287600",
        "name": "Steam Blog",
        "avatarHash": "403da5dab6ce5ea2882dc5b7636d7c4dbb73c81a"
    },
    {
        "steamid": "103582791437589283",
        "name": "Steam Controller",
        "avatarHash": "0200eb439c2b84344b8073ce9ef1608d68c06e3a"
    },
    {
        "steamid": "103582791456140762",
        "name": "Steam Dev Days",
        "avatarHash": "4f70a7fe572d1f2cde42966f0613c3d9c57090cd"
    },
    {
        "steamid": "103582791433699581",
        "name": "Steam for Linux",
        "avatarHash": "750e6650be3ffe428fb25dc3fc30118f798358a8"
    },
    {
        "steamid": "103582791435040972",
        "name": "SteamVR",
        "avatarHash": "7f286d5ee22905b51663e0cea505e1c2f7500f36"
    },
    {
        "steamid": "103582791469340108",
        "name": "ValveTestApp1551060",
        "avatarHash": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
    }
]
```