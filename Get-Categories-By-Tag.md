# GET /sale/ajaxgetcategoriesbytag

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/sale/ajaxgetcategoriesbytag`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgCategoriesByTag` | object | The categories by tag |
> | `rgCategoriesByTag.:tagid[]` | array | Array of AppIDs for the tag |
> | `rgTagNames` | object | Tag names, keyed by tag ID |
> | `rgLanguages[]` | array | The supported languages |
> | `rgLocalizedCategoryNames` | object | Localized category names, keyed by category |
> | `rgLocalizedTagNames` | object | Localized tag names, keyed by tag ID |
> | `success` | number | Whether the request was successful |

## Example
```
GET https://steamcommunity.com/sale/ajaxgetcategoriesbytag
```
```json
{
    "rgCategoriesByTag": {
        "9": [
            "supergenre"
        ],
        "19": [
            "weak_genre",
            "supergenre",
            "video_genre",
            "weak"
        ],
        "21": [
            "weak_genre",
            "supergenre",
            "weak"
        ],
        "84": [
            "genre",
            "software_genre",
            "video_genre",
            "misc"
        ],
        "87": [
            "genre",
            "software_genre",
            "misc"
        ],
        "113": [
            "money"
        ],
        "122": [
            "supergenre"
        ],
        "128": [
            "players",
            "multiplayer"
        ],
        "492": [
            "weak_genre",
            "weak"
        ],
        "493": [
            "misc",
            "historical_metadata"
        ],
        "597": [
            "supergenre"
        ],
        "599": [
            "supergenre",
            "sim"
        ],
        "699": [
            "supergenre",
            "simgredient",
            "theme",
            "sport"
        ],
        "701": [
            "supergenre",
            "simgredient",
            "theme",
            "sport",
            "actions_and_activities"
        ],
        "784": [
            "genre",
            "software_genre",
            "misc"
        ],
        "809": [
            "genre",
            "software_genre",
            "misc"
        ],
        "872": [
            "genre",
            "software_genre",
            "video_genre",
            "misc"
        ],
        "1027": [
            "genre",
            "software_genre",
            "misc"
        ],
        "1036": [
            "genre",
            "software_genre",
            "theme"
        ],
        "1445": [
            "misc"
        ],
        "1616": [
            "simgredient",
            "theme"
        ],
        "1621": [
            "audio"
        ],
        "1625": [
            "genre"
        ],
        "1628": [
            "subgenre"
        ],
        "1637": [
            "theme"
        ],
        "1643": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "1644": [
            "simgredient",
            "theme",
            "sport"
        ],
        "1645": [
            "genre"
        ],
        "1646": [
            "subgenre",
            "feature"
        ],
        "1647": [
            "theme"
        ],
        "1651": [
            "theme"
        ],
        "1654": [
            "mood"
        ],
        "1659": [
            "theme",
            "scary"
        ],
        "1662": [
            "simgredient",
            "theme",
            "mood",
            "actions_and_activities"
        ],
        "1663": [
            "subgenre"
        ],
        "1664": [
            "genre"
        ],
        "1665": [
            "subgenre"
        ],
        "1666": [
            "genre",
            "card_and_board_games"
        ],
        "1667": [
            "video_genre",
            "theme",
            "mood",
            "scary"
        ],
        "1669": [
            "mods",
            "customization",
            "feature"
        ],
        "1670": [
            "genre"
        ],
        "1671": [
            "theme",
            "scifi"
        ],
        "1673": [
            "theme",
            "scifi"
        ],
        "1674": [
            "subgenre"
        ],
        "1676": [
            "genre"
        ],
        "1677": [
            "time",
            "basic_timeflow",
            "timeflow"
        ],
        "1678": [
            "simgredient",
            "theme",
            "military"
        ],
        "1680": [
            "simgredient",
            "theme"
        ],
        "1681": [
            "simgredient",
            "theme"
        ],
        "1684": [
            "video_genre",
            "theme"
        ],
        "1685": [
            "co_op",
            "players",
            "multiplayer"
        ],
        "1687": [
            "simgredient",
            "theme",
            "feature",
            "actions_and_activities"
        ],
        "1688": [
            "simgredient",
            "theme"
        ],
        "1693": [
            "assessment"
        ],
        "1695": [
            "feature",
            "level_design"
        ],
        "1697": [
            "viewpoint",
            "visuals"
        ],
        "1698": [
            "genre"
        ],
        "1702": [
            "simgredient",
            "theme",
            "feature"
        ],
        "1708": [
            "theme"
        ],
        "1710": [
            "theme",
            "mood"
        ],
        "1714": [
            "visuals",
            "mood"
        ],
        "1716": [
            "genre"
        ],
        "1717": [
            "feature"
        ],
        "1718": [
            "genre"
        ],
        "1719": [
            "video_genre",
            "mood",
            "humor"
        ],
        "1720": [
            "subgenre"
        ],
        "1721": [
            "mood",
            "scary"
        ],
        "1723": [
            "subgenre"
        ],
        "1730": [
            "subgenre"
        ],
        "1732": [
            "visuals"
        ],
        "1734": [
            "time"
        ],
        "1738": [
            "subgenre"
        ],
        "1741": [
            "genre"
        ],
        "1742": [
            "story",
            "feature"
        ],
        "1746": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "1751": [
            "theme",
            "visuals"
        ],
        "1752": [
            "genre"
        ],
        "1753": [
            "simgredient",
            "theme",
            "sport"
        ],
        "1754": [
            "genre",
            "rpg"
        ],
        "1755": [
            "simgredient",
            "theme",
            "scifi"
        ],
        "1756": [
            "assessment",
            "audio"
        ],
        "1759": [
            "challenge",
            "feature"
        ],
        "1770": [
            "genre",
            "card_and_board_games"
        ],
        "1773": [
            "genre"
        ],
        "1774": [
            "genre",
            "actions_and_activities"
        ],
        "1775": [
            "challenge",
            "feature",
            "multiplayer"
        ],
        "1776": [
            "subgenre"
        ],
        "1777": [
            "theme",
            "scifi"
        ],
        "3796": [
            "story"
        ],
        "3798": [
            "subgenre",
            "level_design"
        ],
        "3799": [
            "genre",
            "story"
        ],
        "3810": [
            "genre",
            "level_design"
        ],
        "3813": [
            "subgenre",
            "time",
            "timeflow"
        ],
        "3814": [
            "subgenre"
        ],
        "3834": [
            "subgenre",
            "level_design",
            "actions_and_activities"
        ],
        "3835": [
            "theme",
            "mood",
            "scifi"
        ],
        "3839": [
            "viewpoint",
            "visuals"
        ],
        "3841": [
            "co_op",
            "players",
            "multiplayer"
        ],
        "3843": [
            "co_op",
            "players",
            "multiplayer"
        ],
        "3854": [
            "theme",
            "story"
        ],
        "3859": [
            "players"
        ],
        "3871": [
            "viewpoint",
            "xd",
            "visuals"
        ],
        "3877": [
            "subgenre"
        ],
        "3878": [
            "challenge"
        ],
        "3916": [
            "theme"
        ],
        "3920": [
            "theme"
        ],
        "3934": [
            "mood"
        ],
        "3942": [
            "video_genre",
            "theme",
            "scifi"
        ],
        "3952": [
            "theme",
            "scary"
        ],
        "3954": [
            "subgenre"
        ],
        "3955": [
            "character"
        ],
        "3959": [
            "subgenre"
        ],
        "3964": [
            "visuals"
        ],
        "3965": [
            "assessment"
        ],
        "3968": [
            "simgredient",
            "feature"
        ],
        "3978": [
            "theme",
            "scary"
        ],
        "3987": [
            "theme",
            "story"
        ],
        "3993": [
            "feature"
        ],
        "4004": [
            "theme"
        ],
        "4026": [
            "challenge"
        ],
        "4036": [
            "simgredient",
            "theme",
            "sport"
        ],
        "4046": [
            "theme"
        ],
        "4057": [
            "theme"
        ],
        "4064": [
            "theme",
            "scary"
        ],
        "4085": [
            "video_genre",
            "visuals"
        ],
        "4094": [
            "visuals"
        ],
        "4102": [
            "subgenre"
        ],
        "4106": [
            "weak_genre",
            "genre",
            "video_genre"
        ],
        "4115": [
            "theme"
        ],
        "4136": [
            "mood",
            "humor"
        ],
        "4137": [
            "theme",
            "scifi"
        ],
        "4145": [
            "visuals"
        ],
        "4150": [
            "simgredient",
            "theme",
            "military"
        ],
        "4155": [
            "feature"
        ],
        "4158": [
            "genre"
        ],
        "4161": [
            "time",
            "basic_timeflow",
            "timeflow"
        ],
        "4162": [
            "theme"
        ],
        "4166": [
            "mood"
        ],
        "4168": [
            "simgredient",
            "theme",
            "military"
        ],
        "4172": [
            "simgredient",
            "theme"
        ],
        "4175": [
            "visuals"
        ],
        "4182": [
            "players"
        ],
        "4184": [
            "card_and_board_games"
        ],
        "4190": [
            "assessment",
            "weak"
        ],
        "4191": [
            "viewpoint",
            "xd",
            "visuals"
        ],
        "4195": [
            "visuals"
        ],
        "4202": [
            "simgredient",
            "feature",
            "actions_and_activities"
        ],
        "4231": [
            "genre",
            "rpg"
        ],
        "4234": [
            "video_super_genre",
            "time"
        ],
        "4236": [
            "theme"
        ],
        "4242": [
            "video_super_genre",
            "misc"
        ],
        "4252": [
            "visuals"
        ],
        "4255": [
            "subgenre"
        ],
        "4291": [
            "simgredient",
            "theme",
            "scifi"
        ],
        "4295": [
            "theme",
            "scifi"
        ],
        "4305": [
            "visuals"
        ],
        "4325": [
            "time",
            "timeflow",
            "feature"
        ],
        "4328": [
            "genre",
            "sim"
        ],
        "4342": [
            "theme",
            "scary"
        ],
        "4345": [
            "violence"
        ],
        "4364": [
            "genre"
        ],
        "4400": [
            "visuals"
        ],
        "4434": [
            "genre",
            "rpg"
        ],
        "4474": [
            "subgenre",
            "rpg"
        ],
        "4486": [
            "subgenre",
            "story"
        ],
        "4508": [
            "co_op",
            "players",
            "multiplayer"
        ],
        "4520": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "4535": [
            "theme"
        ],
        "4559": [
            "feature"
        ],
        "4562": [
            "visuals"
        ],
        "4598": [
            "theme",
            "story",
            "scifi"
        ],
        "4604": [
            "theme",
            "scary"
        ],
        "4608": [
            "simgredient",
            "theme"
        ],
        "4637": [
            "subgenre"
        ],
        "4667": [
            "violence"
        ],
        "4684": [
            "subgenre"
        ],
        "4695": [
            "simgredient",
            "theme"
        ],
        "4711": [
            "time"
        ],
        "4726": [
            "visuals"
        ],
        "4736": [
            "genre",
            "fighting"
        ],
        "4747": [
            "character",
            "customization",
            "feature"
        ],
        "4758": [
            "subgenre",
            "controls"
        ],
        "4777": [
            "subgenre",
            "fighting"
        ],
        "4791": [
            "viewpoint",
            "visuals"
        ],
        "4821": [
            "simgredient",
            "theme",
            "scifi"
        ],
        "4835": [
            "feature"
        ],
        "4840": [
            "players",
            "multiplayer"
        ],
        "4845": [
            "simgredient",
            "theme"
        ],
        "4852": [
            "simgredient",
            "theme",
            "sport"
        ],
        "4878": [
            "theme",
            "mood",
            "humor"
        ],
        "4885": [
            "subgenre"
        ],
        "4947": [
            "simgredient",
            "theme",
            "story"
        ],
        "4975": [
            "viewpoint",
            "xd",
            "visuals"
        ],
        "4994": [
            "military",
            "feature"
        ],
        "5030": [
            "theme",
            "scifi"
        ],
        "5055": [
            "genre"
        ],
        "5125": [
            "feature"
        ],
        "5154": [
            "feature"
        ],
        "5160": [
            "simgredient",
            "theme"
        ],
        "5179": [
            "simgredient",
            "theme",
            "military"
        ],
        "5186": [
            "mood"
        ],
        "5230": [
            "misc",
            "historical_metadata"
        ],
        "5300": [
            "genre"
        ],
        "5348": [
            "mods"
        ],
        "5350": [
            "theme"
        ],
        "5363": [
            "theme"
        ],
        "5372": [
            "theme"
        ],
        "5379": [
            "subgenre"
        ],
        "5382": [
            "simgredient",
            "theme",
            "military"
        ],
        "5390": [
            "time",
            "timeflow"
        ],
        "5395": [
            "subgenre"
        ],
        "5407": [
            "misc"
        ],
        "5411": [
            "assessment",
            "visuals"
        ],
        "5432": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "5502": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "5537": [
            "subgenre"
        ],
        "5547": [
            "subgenre"
        ],
        "5608": [
            "mood"
        ],
        "5613": [
            "simgredient",
            "theme",
            "story"
        ],
        "5652": [
            "subgenre"
        ],
        "5673": [
            "theme"
        ],
        "5708": [
            "misc",
            "historical_metadata"
        ],
        "5711": [
            "feature",
            "multiplayer"
        ],
        "5716": [
            "theme",
            "mood"
        ],
        "5727": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "5752": [
            "simgredient",
            "theme"
        ],
        "5765": [
            "customization",
            "feature"
        ],
        "5794": [
            "simgredient",
            "theme"
        ],
        "5796": [
            "time",
            "timeflow",
            "feature"
        ],
        "5851": [
            "viewpoint",
            "visuals"
        ],
        "5900": [
            "genre",
            "sim"
        ],
        "5914": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "5923": [
            "mood",
            "humor",
            "scary"
        ],
        "5941": [
            "misc",
            "historical_metadata"
        ],
        "5981": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "6041": [
            "theme"
        ],
        "6052": [
            "visuals",
            "mood"
        ],
        "6054": [
            "theme"
        ],
        "6129": [
            "theme"
        ],
        "6214": [
            "simgredient",
            "theme"
        ],
        "6276": [
            "feature"
        ],
        "6310": [
            "simgredient",
            "theme"
        ],
        "6378": [
            "simgredient",
            "theme",
            "scary"
        ],
        "6426": [
            "story",
            "feature"
        ],
        "6506": [
            "genre",
            "fighting"
        ],
        "6625": [
            "time",
            "timeflow",
            "feature"
        ],
        "6650": [
            "sex"
        ],
        "6691": [
            "theme"
        ],
        "6702": [
            "simgredient",
            "theme",
            "scifi"
        ],
        "6730": [
            "challenge",
            "feature"
        ],
        "6815": [
            "visuals"
        ],
        "6835": [
            "subgenre"
        ],
        "6869": [
            "feature",
            "level_design"
        ],
        "6910": [
            "simgredient",
            "theme",
            "military"
        ],
        "6915": [
            "simgredient",
            "theme",
            "sport",
            "combat_sports"
        ],
        "6948": [
            "theme"
        ],
        "6971": [
            "story",
            "feature"
        ],
        "7038": [
            "simgredient",
            "theme",
            "sport",
            "ball_sports"
        ],
        "7107": [
            "time",
            "timeflow"
        ],
        "7108": [
            "theme"
        ],
        "7178": [
            "genre"
        ],
        "7208": [
            "character",
            "feature"
        ],
        "7250": [
            "feature",
            "level_design"
        ],
        "7309": [
            "simgredient",
            "theme",
            "sport",
            "winter_sports"
        ],
        "7328": [
            "simgredient",
            "theme",
            "sport",
            "ball_sports"
        ],
        "7332": [
            "simgredient",
            "feature"
        ],
        "7368": [
            "players",
            "multiplayer"
        ],
        "7423": [
            "simgredient",
            "theme"
        ],
        "7432": [
            "theme",
            "scary"
        ],
        "7481": [
            "feature",
            "controls"
        ],
        "7556": [
            "feature",
            "card_and_board_games"
        ],
        "7569": [
            "feature",
            "controls"
        ],
        "7622": [
            "theme"
        ],
        "7702": [
            "story",
            "feature"
        ],
        "7743": [
            "theme"
        ],
        "7926": [
            "simgredient",
            "theme",
            "feature"
        ],
        "7948": [
            "audio"
        ],
        "8013": [
            "supergenre",
            "software_genre"
        ],
        "8075": [
            "hardware"
        ],
        "8093": [
            "misc"
        ],
        "8122": [
            "mods",
            "customization",
            "feature"
        ],
        "8253": [
            "feature",
            "audio"
        ],
        "8369": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "8666": [
            "subgenre"
        ],
        "8945": [
            "feature"
        ],
        "9157": [
            "simgredient",
            "theme"
        ],
        "9204": [
            "subgenre",
            "sim"
        ],
        "9271": [
            "subgenre",
            "card_and_board_games"
        ],
        "9541": [
            "theme",
            "scary"
        ],
        "9551": [
            "genre",
            "sim"
        ],
        "9564": [
            "simgredient",
            "theme",
            "sport",
            "combat_sports"
        ],
        "9592": [
            "story",
            "feature"
        ],
        "9626": [
            "simgredient",
            "theme"
        ],
        "9803": [
            "theme"
        ],
        "10235": [
            "genre",
            "sim"
        ],
        "10383": [
            "simgredient",
            "theme"
        ],
        "10397": [
            "theme"
        ],
        "10437": [
            "genre",
            "card_and_board_games"
        ],
        "10617": [
            "simgredient",
            "theme"
        ],
        "10679": [
            "theme",
            "scifi"
        ],
        "10695": [
            "genre",
            "rpg"
        ],
        "10808": [
            "theme"
        ],
        "10816": [
            "viewpoint",
            "visuals"
        ],
        "11014": [
            "genre",
            "story"
        ],
        "11095": [
            "feature"
        ],
        "11104": [
            "feature"
        ],
        "11123": [
            "controls"
        ],
        "11333": [
            "character"
        ],
        "11634": [
            "simgredient",
            "theme"
        ],
        "12057": [
            "video_super_genre",
            "challenge",
            "feature"
        ],
        "12095": [
            "sex"
        ],
        "12190": [
            "simgredient",
            "theme",
            "fighting",
            "sport",
            "combat_sports"
        ],
        "12472": [
            "simgredient",
            "theme"
        ],
        "12686": [
            "theme",
            "scary"
        ],
        "13070": [
            "subgenre"
        ],
        "13276": [
            "simgredient",
            "theme",
            "military"
        ],
        "13382": [
            "simgredient",
            "theme",
            "sport",
            "combat_sports"
        ],
        "13577": [
            "simgredient",
            "theme",
            "sport"
        ],
        "13782": [
            "misc"
        ],
        "13906": [
            "video_genre",
            "simgredient",
            "theme"
        ],
        "14139": [
            "subgenre",
            "timeflow",
            "feature"
        ],
        "14720": [
            "mood"
        ],
        "14906": [
            "controls"
        ],
        "15045": [
            "subgenre",
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "15277": [
            "theme"
        ],
        "15564": [
            "simgredient",
            "theme",
            "sport"
        ],
        "15868": [
            "simgredient",
            "theme",
            "sport"
        ],
        "15954": [
            "character"
        ],
        "16094": [
            "theme"
        ],
        "16250": [
            "theme"
        ],
        "16598": [
            "genre",
            "sim"
        ],
        "16689": [
            "subgenre",
            "time"
        ],
        "17015": [
            "theme",
            "scary"
        ],
        "17305": [
            "genre",
            "rpg"
        ],
        "17337": [
            "theme"
        ],
        "17389": [
            "genre",
            "feature",
            "card_and_board_games"
        ],
        "17770": [
            "players",
            "multiplayer"
        ],
        "17894": [
            "theme"
        ],
        "18594": [
            "visuals",
            "feature"
        ],
        "19568": [
            "simgredient",
            "theme",
            "sport"
        ],
        "19780": [
            "simgredient",
            "theme"
        ],
        "19995": [
            "mood",
            "humor",
            "scary"
        ],
        "20486": [
            "simgredient",
            "theme"
        ],
        "21006": [
            "simgredient",
            "theme"
        ],
        "21635": [
            "subgenre"
        ],
        "21725": [
            "subgenre",
            "rpg"
        ],
        "21978": [
            "video_super_genre",
            "viewpoint",
            "visuals"
        ],
        "22602": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "22955": [
            "simgredient",
            "theme",
            "sport",
            "ball_sports"
        ],
        "23491": [
            "theme"
        ],
        "24003": [
            "genre",
            "card_and_board_games"
        ],
        "25085": [
            "controls"
        ],
        "25959": [
            "theme"
        ],
        "26921": [
            "subgenre",
            "sim"
        ],
        "27758": [
            "controls"
        ],
        "28444": [
            "simgredient",
            "theme",
            "sport",
            "winter_sports"
        ],
        "29482": [
            "subgenre"
        ],
        "30358": [
            "simgredient",
            "theme"
        ],
        "31275": [
            "visuals",
            "feature"
        ],
        "31579": [
            "theme",
            "story"
        ],
        "32322": [
            "feature",
            "card_and_board_games"
        ],
        "33572": [
            "subgenre"
        ],
        "35079": [
            "genre",
            "subgenre",
            "sim"
        ],
        "37376": [
            "subgenre"
        ],
        "37799": [
            "genre",
            "subgenre",
            "sim"
        ],
        "40500": [
            "sex"
        ],
        "42089": [
            "feature",
            "scary"
        ],
        "42152": [
            "story",
            "feature"
        ],
        "42329": [
            "simgredient",
            "theme",
            "actions_and_activities"
        ],
        "42804": [
            "genre",
            "subgenre"
        ],
        "44868": [
            "theme"
        ],
        "46348": [
            "theme"
        ],
        "47827": [
            "simgredient",
            "theme",
            "sport",
            "combat_sports"
        ],
        "49213": [
            "subgenre",
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "52406": [
            "theme"
        ],
        "56690": [
            "subgenre"
        ],
        "61357": [
            "audio"
        ],
        "71389": [
            "subgenre"
        ],
        "87918": [
            "genre",
            "sim"
        ],
        "91114": [
            "subgenre"
        ],
        "96359": [
            "simgredient",
            "theme",
            "sport"
        ],
        "97070": [
            "theme",
            "scary"
        ],
        "97376": [
            "theme"
        ],
        "117648": [
            "audio"
        ],
        "123332": [
            "simgredient",
            "theme",
            "sport"
        ],
        "129761": [
            "simgredient",
            "theme"
        ],
        "150626": [
            "video_super_genre",
            "misc"
        ],
        "158638": [
            "subgenre",
            "sport"
        ],
        "176981": [
            "genre"
        ],
        "180368": [
            "theme"
        ],
        "189941": [
            "audio"
        ],
        "198631": [
            "subgenre",
            "rpg"
        ],
        "198913": [
            "simgredient",
            "theme",
            "sport"
        ],
        "220585": [
            "genre",
            "sim"
        ],
        "252854": [
            "simgredient",
            "theme",
            "sport"
        ],
        "255534": [
            "simgredient",
            "theme",
            "feature"
        ],
        "323922": [
            "subgenre"
        ],
        "324176": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "winter_sports"
        ],
        "337964": [
            "audio"
        ],
        "353880": [
            "subgenre"
        ],
        "454187": [
            "subgenre",
            "rpg"
        ],
        "507423": [
            "theme"
        ],
        "552282": [
            "theme"
        ],
        "560542": [
            "subgenre"
        ],
        "603297": [
            "hardware"
        ],
        "615955": [
            "subgenre"
        ],
        "620519": [
            "subgenre"
        ],
        "723991": [
            "subgenre"
        ],
        "760247": [
            "theme"
        ],
        "769306": [
            "subgenre"
        ],
        "776177": [
            "video_super_genre",
            "viewpoint",
            "visuals"
        ],
        "791774": [
            "subgenre",
            "card_and_board_games"
        ],
        "847164": [
            "subgenre",
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "856791": [
            "feature"
        ],
        "889937": [
            "theme"
        ],
        "916648": [
            "subgenre"
        ],
        "1023537": [
            "subgenre"
        ],
        "1084988": [
            "genre"
        ],
        "1091588": [
            "subgenre",
            "card_and_board_games"
        ],
        "1100686": [
            "subgenre",
            "sim"
        ],
        "1100687": [
            "genre",
            "sim"
        ],
        "1100688": [
            "subgenre",
            "sim"
        ],
        "1199779": [
            "subgenre"
        ],
        "1220528": [
            "genre",
            "subgenre",
            "sim"
        ],
        "1239876": [
            "theme"
        ],
        "1254546": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "1254552": [
            "simgredient",
            "theme",
            "sport",
            "team_sports",
            "ball_sports"
        ],
        "1352486": [
            "simgredient",
            "theme"
        ]
    },
    "rgTagNames": {
        "9": "Strategy",
        "19": "Action",
        "21": "Adventure",
        "84": "Design & Illustration",
        "87": "Utilities",
        "113": "Free to Play",
        "122": "RPG",
        "128": "Massively Multiplayer",
        "492": "Indie",
        "493": "Early Access",
        "597": "Casual",
        "599": "Simulation",
        "699": "Racing",
        "701": "Sports",
        "784": "Video Production",
        "809": "Photo Editing",
        "872": "Animation & Modeling",
        "1027": "Audio Production",
        "1036": "Education",
        "1445": "Software Training",
        "1616": "Trains",
        "1621": "Music",
        "1625": "Platformer",
        "1628": "Metroidvania",
        "1637": "Dogs",
        "1643": "Building",
        "1644": "Driving",
        "1645": "Tower Defense",
        "1646": "Hack and Slash",
        "1647": "Western",
        "1651": "Satire",
        "1654": "Relaxing",
        "1659": "Zombies",
        "1662": "Survival",
        "1663": "FPS",
        "1664": "Puzzle",
        "1665": "Match 3",
        "1666": "Card Game",
        "1667": "Horror",
        "1669": "Moddable",
        "1670": "4X",
        "1671": "Superhero",
        "1673": "Aliens",
        "1674": "Typing",
        "1676": "RTS",
        "1677": "Turn-Based",
        "1678": "War",
        "1680": "Heist",
        "1681": "Pirates",
        "1684": "Fantasy",
        "1685": "Co-op",
        "1687": "Stealth",
        "1688": "Ninja",
        "1693": "Classic",
        "1695": "Open World",
        "1697": "Third Person",
        "1698": "Point & Click",
        "1702": "Crafting",
        "1708": "Tactical",
        "1710": "Surreal",
        "1714": "Psychedelic",
        "1716": "Roguelike",
        "1717": "Hex Grid",
        "1718": "MOBA",
        "1719": "Comedy",
        "1720": "Dungeon Crawler",
        "1721": "Psychological Horror",
        "1723": "Action RTS",
        "1730": "Sokoban",
        "1732": "Voxel",
        "1734": "Fast-Paced",
        "1738": "Hidden Object",
        "1741": "Turn-Based Strategy",
        "1742": "Story Rich",
        "1743": "Fighting",
        "1746": "Basketball",
        "1751": "Comic Book",
        "1752": "Rhythm",
        "1753": "Skateboarding",
        "1754": "MMORPG",
        "1755": "Space",
        "1756": "Great Soundtrack",
        "1759": "Perma Death",
        "1770": "Board Game",
        "1773": "Arcade",
        "1774": "Shooter",
        "1775": "PvP",
        "1776": "Espionage",
        "1777": "Steampunk",
        "3796": "Based On A Novel",
        "3798": "Side Scroller",
        "3799": "Visual Novel",
        "3810": "Sandbox",
        "3813": "Real Time Tactics",
        "3814": "Third-Person Shooter",
        "3834": "Exploration",
        "3835": "Post-apocalyptic",
        "3839": "First-Person",
        "3841": "Local Co-Op",
        "3843": "Online Co-Op",
        "3854": "Lore-Rich",
        "3859": "Multiplayer",
        "3871": "2D",
        "3877": "Precision Platformer",
        "3878": "Competitive",
        "3916": "Old School",
        "3920": "Cooking",
        "3934": "Immersive",
        "3942": "Sci-fi",
        "3952": "Gothic",
        "3955": "Character Action Game",
        "3959": "Roguelite",
        "3964": "Pixel Graphics",
        "3965": "Epic",
        "3968": "Physics",
        "3978": "Survival Horror",
        "3987": "Historical",
        "3993": "Combat",
        "4004": "Retro",
        "4026": "Difficult",
        "4036": "Parkour",
        "4046": "Dragons",
        "4057": "Magic",
        "4064": "Thriller",
        "4085": "Anime",
        "4094": "Minimalist",
        "4102": "Combat Racing",
        "4106": "Action-Adventure",
        "4115": "Cyberpunk",
        "4136": "Funny",
        "4137": "Transhumanism",
        "4145": "Cinematic",
        "4150": "World War II",
        "4155": "Class-Based",
        "4158": "Beat 'em up",
        "4161": "Real-Time",
        "4166": "Atmospheric",
        "4168": "Military",
        "4172": "Medieval",
        "4175": "Realistic",
        "4182": "Singleplayer",
        "4184": "Chess",
        "4190": "Addictive",
        "4191": "3D",
        "4195": "Cartoony",
        "4202": "Trading",
        "4231": "Action RPG",
        "4234": "Short",
        "4236": "Loot",
        "4242": "Episodic",
        "4252": "Stylized",
        "4255": "Shoot 'Em Up",
        "4291": "Spaceships",
        "4295": "Futuristic",
        "4305": "Colorful",
        "4325": "Turn-Based Combat",
        "4328": "City Builder",
        "4342": "Dark",
        "4345": "Gore",
        "4364": "Grand Strategy",
        "4400": "Abstract",
        "4434": "JRPG",
        "4474": "CRPG",
        "4486": "Choose Your Own Adventure",
        "4508": "Co-op Campaign",
        "4520": "Farming",
        "4535": "Dwarves",
        "4559": "Quick-Time Events",
        "4562": "Cartoon",
        "4598": "Alternate History",
        "4604": "Dark Fantasy",
        "4608": "Swordplay",
        "4637": "Top-Down Shooter",
        "4667": "Violent",
        "4684": "Wargame",
        "4695": "Economy",
        "4711": "Replay Value",
        "4726": "Cute",
        "4736": "2D Fighter",
        "4747": "Character Customization",
        "4758": "Twin Stick Shooter",
        "4777": "Spectacle fighter",
        "4791": "Top-Down",
        "4821": "Mechs",
        "4835": "6DOF",
        "4840": "4 Player Local",
        "4845": "Capitalism",
        "4852": "Billiards",
        "4878": "Parody ",
        "4885": "Bullet Hell",
        "4947": "Romance",
        "4975": "2.5D",
        "4994": "Naval Combat",
        "5030": "Dystopian ",
        "5055": "eSports",
        "5125": "Procedural Generation",
        "5154": "Score Attack",
        "5160": "Dinosaurs",
        "5179": "Cold War",
        "5186": "Psychological",
        "5230": "Sequel",
        "5300": "God Game",
        "5348": "Mod",
        "5350": "Family Friendly",
        "5363": "Destruction",
        "5372": "Conspiracy",
        "5379": "2D Platformer",
        "5382": "World War I",
        "5390": "Time Attack",
        "5395": "3D Platformer",
        "5407": "Benchmark",
        "5411": "Beautiful",
        "5432": "Programming",
        "5502": "Hacking",
        "5537": "Puzzle Platformer",
        "5547": "Arena Shooter",
        "5608": "Emotional",
        "5613": "Detective",
        "5652": "Collectathon",
        "5673": "Modern",
        "5708": "Remake",
        "5711": "Team-Based",
        "5716": "Mystery",
        "5727": "Baseball",
        "5752": "Robots",
        "5765": "Gun Customization",
        "5794": "Science",
        "5796": "Bullet Time",
        "5851": "Isometric",
        "5900": "Walking Simulator",
        "5914": "Tennis",
        "5923": "Dark Humor",
        "5941": "Reboot",
        "5981": "Mining",
        "6041": "Horses",
        "6052": "Noir",
        "6054": "Elves",
        "6129": "Logic",
        "6214": "Birds",
        "6276": "Inventory Management",
        "6310": "Diplomacy",
        "6378": "Crime",
        "6426": "Choices Matter",
        "6506": "3D Fighter",
        "6621": "Pinball",
        "6625": "Time Manipulation",
        "6650": "Nudity",
        "6691": "1990's",
        "6702": "Mars",
        "6730": "PvE",
        "6815": "Hand-drawn",
        "6835": "Poker",
        "6869": "Nonlinear",
        "6910": "Naval",
        "6915": "Martial Arts",
        "6948": "Rome",
        "6971": "Multiple Endings",
        "7038": "Golf",
        "7107": "Real-Time with Pause",
        "7108": "Party",
        "7178": "Party Game",
        "7208": "Female Protagonist",
        "7250": "Linear",
        "7309": "Skiing",
        "7328": "Bowling",
        "7332": "Base Building",
        "7368": "Local Multiplayer",
        "7423": "Sniper",
        "7432": "Lovecraftian",
        "7481": "Controller",
        "7556": "Dice",
        "7569": "Grid-Based Movement",
        "7622": "Offroad",
        "7702": "Narrative",
        "7743": "1980s",
        "7926": "Artificial Intelligence",
        "7948": "Soundtrack",
        "8013": "Software",
        "8075": "TrackIR",
        "8093": "Minigames",
        "8122": "Level Editor",
        "8253": "Music-Based Procedural Generation",
        "8369": "Investigation",
        "8666": "Runner",
        "8945": "Resource Management",
        "9130": "Hentai",
        "9157": "Underwater",
        "9204": "Immersive Sim",
        "9271": "Trading Card Game",
        "9541": "Demons",
        "9551": "Dating Sim",
        "9564": "Hunting",
        "9592": "Dynamic Narration",
        "9626": "Animals",
        "9803": "Snow",
        "10235": "Life Sim",
        "10383": "Transportation",
        "10397": "Memes",
        "10437": "Trivia",
        "10617": "Samurai",
        "10679": "Time Travel",
        "10695": "Party-Based RPG",
        "10808": "Supernatural",
        "10816": "Split Screen",
        "11014": "Interactive Fiction",
        "11095": "Boss Rush",
        "11104": "Vehicular Combat",
        "11123": "Mouse Only",
        "11333": "Villain Protagonist",
        "11634": "Vikings",
        "12057": "Tutorial",
        "12095": "Sexual Content",
        "12190": "Boxing",
        "12472": "Management",
        "12686": "Vampires",
        "13070": "Solitaire",
        "13276": "Tanks",
        "13382": "Archery",
        "13577": "Sailing",
        "13782": "Experimental",
        "13906": "Game Development",
        "14139": "Turn-Based Tactics",
        "14720": "Nostalgia",
        "14906": "Intentionally Awkward Controls",
        "15045": "Flight",
        "15277": "Philosophical",
        "15564": "Fishing",
        "15868": "Motocross",
        "15954": "Silent Protagonist",
        "16094": "Mythology",
        "16250": "Gambling",
        "16598": "Space Sim",
        "16689": "Time Management",
        "17015": "Werewolves",
        "17305": "Strategy RPG",
        "17337": "Lemmings",
        "17389": "Tabletop",
        "17770": "Asynchronous Multiplayer",
        "17894": "Cats",
        "18594": "FMV",
        "19568": "Cycling",
        "19780": "Submarine",
        "19995": "Dark Comedy",
        "20486": "Wolves",
        "21006": "Underground",
        "21635": "Language Learning",
        "21725": "Tactical RPG",
        "21978": "VR",
        "22602": "Agriculture",
        "22955": "Mini Golf",
        "23491": "Cleaning",
        "24003": "Word Game",
        "25085": "Touch-Friendly",
        "25959": "Wuxia",
        "26921": "Political Sim",
        "27758": "Voice Control",
        "28444": "Snowboarding",
        "29482": "Souls-like",
        "30358": "Nature",
        "31275": "Text-Based",
        "31579": "Otome",
        "32322": "Deckbuilding",
        "33572": "Mahjong",
        "35079": "Job Simulator",
        "37376": "Falling Blocks",
        "42089": "Jump Scare",
        "42152": "Dialogue Heavy",
        "42804": "Action Roguelike",
        "44868": "LGBTQ+",
        "46348": "Zoo",
        "47827": "Wrestling",
        "49213": "Rugby",
        "52406": "Cult",
        "56690": "On-Rails Shooter",
        "61357": "Electronic Music",
        "71389": "Spelling",
        "87918": "Farming Sim",
        "91114": "Shop Keeper",
        "96359": "Skating",
        "97070": "Assassins",
        "97376": "Cozy",
        "117648": "8-bit Music",
        "123332": "Bikes",
        "129761": "ATV",
        "150626": "Gaming",
        "158638": "Cricket",
        "176981": "Battle Royale",
        "180368": "Faith",
        "189941": "Instrumental Music",
        "198631": "Mystery Dungeon",
        "198913": "Motorbike",
        "220585": "Colony Sim",
        "252854": "BMX",
        "255534": "Automation",
        "323922": "Musou",
        "324176": "Hockey",
        "337964": "Rock Music",
        "353880": "Looter Shooter",
        "454187": "Traditional Roguelike",
        "507423": "Foxes",
        "552282": "Wholesome",
        "560542": "Incremental",
        "603297": "Hardware",
        "615955": "Idler",
        "620519": "Hero Shooter",
        "723991": "Bullet Heaven",
        "745697": "Social Deduction",
        "760247": "Xianxia",
        "769306": "Escape Room",
        "776177": "360 Video",
        "791774": "Card Battler",
        "847164": "Volleyball",
        "856791": "Asymmetric VR",
        "889937": "Decorating",
        "916648": "Creature Collector",
        "1023537": "Boomer Shooter",
        "1084988": "Auto Battler",
        "1091588": "Roguelike Deckbuilder",
        "1100686": "Outbreak Sim",
        "1100687": "Automobile Sim",
        "1100688": "Medical Sim",
        "1100689": "Open World Survival Craft",
        "1199779": "Extraction Shooter",
        "1220528": "Hobby Sim",
        "1239876": "Organizing",
        "1254546": "Football (Soccer)",
        "1254552": "Football (American)",
        "1320952": "Desktop Companion",
        "1352486": "Capybaras"
    },
    "rgLanguages": [
        "english",
        "german",
        "french",
        "italian",
        "koreana",
        "spanish",
        "schinese",
        "tchinese",
        "russian",
        "thai",
        "japanese",
        "portuguese",
        "polish",
        "danish",
        "dutch",
        "finnish",
        "norwegian",
        "swedish",
        "hungarian",
        "czech",
        "romanian",
        "turkish",
        "arabic",
        "brazilian",
        "bulgarian",
        "greek",
        "ukrainian",
        "vietnamese",
        "latam",
        "sc_schinese",
        "indonesian",
        "malay"
    ],
    "rgLocalizedCategoryNames": {
        "supergenre": [
            "#App_Taxonomy_Survey_QSuperGenreTitle"
        ],
        "genre": [
            "#App_Taxonomy_Survey_QGenreTitle"
        ],
        "subgenre": [
            "#App_Taxonomy_Survey_QSubGenreTitle"
        ],
        "visuals": [
            "#App_Taxonomy_Survey_QVisualsTitle"
        ],
        "theme_mood": [
            "#App_Taxonomy_Survey_QThemeMoodTitle"
        ],
        "feature": [
            "#App_Taxonomy_Survey_QFeaturesTitle"
        ],
        "players": [
            "#App_Taxonomy_Survey_QPlayersTitle"
        ]
    },
    "rgLocalizedTagNames": {
        "9": [
            "#tagid_9"
        ],
        "19": [
            "#tagid_19"
        ],
        "21": [
            "#tagid_21"
        ],
        "84": [
            "#tagid_84"
        ],
        "87": [
            "#tagid_87"
        ],
        "113": [
            "#tagid_113"
        ],
        "122": [
            "#tagid_122"
        ],
        "128": [
            "#tagid_128"
        ],
        "492": [
            "#tagid_492"
        ],
        "493": [
            "#tagid_493"
        ],
        "597": [
            "#tagid_597"
        ],
        "599": [
            "#tagid_599"
        ],
        "699": [
            "#tagid_699"
        ],
        "701": [
            "#tagid_701"
        ],
        "784": [
            "#tagid_784"
        ],
        "809": [
            "#tagid_809"
        ],
        "872": [
            "#tagid_872"
        ],
        "1027": [
            "#tagid_1027"
        ],
        "1036": [
            "#tagid_1036"
        ],
        "1445": [
            "#tagid_1445"
        ],
        "1616": [
            "#tagid_1616"
        ],
        "1621": [
            "#tagid_1621"
        ],
        "1625": [
            "#tagid_1625"
        ],
        "1628": [
            "#tagid_1628"
        ],
        "1637": [
            "#tagid_1637"
        ],
        "1643": [
            "#tagid_1643"
        ],
        "1644": [
            "#tagid_1644"
        ],
        "1645": [
            "#tagid_1645"
        ],
        "1646": [
            "#tagid_1646"
        ],
        "1647": [
            "#tagid_1647"
        ],
        "1651": [
            "#tagid_1651"
        ],
        "1654": [
            "#tagid_1654"
        ],
        "1659": [
            "#tagid_1659"
        ],
        "1662": [
            "#tagid_1662"
        ],
        "1663": [
            "#tagid_1663"
        ],
        "1664": [
            "#tagid_1664"
        ],
        "1665": [
            "#tagid_1665"
        ],
        "1666": [
            "#tagid_1666"
        ],
        "1667": [
            "#tagid_1667"
        ],
        "1669": [
            "#tagid_1669"
        ],
        "1670": [
            "#tagid_1670"
        ],
        "1671": [
            "#tagid_1671"
        ],
        "1673": [
            "#tagid_1673"
        ],
        "1674": [
            "#tagid_1674"
        ],
        "1676": [
            "#tagid_1676"
        ],
        "1677": [
            "#tagid_1677"
        ],
        "1678": [
            "#tagid_1678"
        ],
        "1680": [
            "#tagid_1680"
        ],
        "1681": [
            "#tagid_1681"
        ],
        "1684": [
            "#tagid_1684"
        ],
        "1685": [
            "#tagid_1685"
        ],
        "1687": [
            "#tagid_1687"
        ],
        "1688": [
            "#tagid_1688"
        ],
        "1693": [
            "#tagid_1693"
        ],
        "1695": [
            "#tagid_1695"
        ],
        "1697": [
            "#tagid_1697"
        ],
        "1698": [
            "#tagid_1698"
        ],
        "1702": [
            "#tagid_1702"
        ],
        "1708": [
            "#tagid_1708"
        ],
        "1710": [
            "#tagid_1710"
        ],
        "1714": [
            "#tagid_1714"
        ],
        "1716": [
            "#tagid_1716"
        ],
        "1717": [
            "#tagid_1717"
        ],
        "1718": [
            "#tagid_1718"
        ],
        "1719": [
            "#tagid_1719"
        ],
        "1720": [
            "#tagid_1720"
        ],
        "1721": [
            "#tagid_1721"
        ],
        "1723": [
            "#tagid_1723"
        ],
        "1730": [
            "#tagid_1730"
        ],
        "1732": [
            "#tagid_1732"
        ],
        "1734": [
            "#tagid_1734"
        ],
        "1738": [
            "#tagid_1738"
        ],
        "1741": [
            "#tagid_1741"
        ],
        "1742": [
            "#tagid_1742"
        ],
        "1743": [
            "#tagid_1743"
        ],
        "1746": [
            "#tagid_1746"
        ],
        "1751": [
            "#tagid_1751"
        ],
        "1752": [
            "#tagid_1752"
        ],
        "1753": [
            "#tagid_1753"
        ],
        "1754": [
            "#tagid_1754"
        ],
        "1755": [
            "#tagid_1755"
        ],
        "1756": [
            "#tagid_1756"
        ],
        "1759": [
            "#tagid_1759"
        ],
        "1770": [
            "#tagid_1770"
        ],
        "1773": [
            "#tagid_1773"
        ],
        "1774": [
            "#tagid_1774"
        ],
        "1775": [
            "#tagid_1775"
        ],
        "1776": [
            "#tagid_1776"
        ],
        "1777": [
            "#tagid_1777"
        ],
        "3796": [
            "#tagid_3796"
        ],
        "3798": [
            "#tagid_3798"
        ],
        "3799": [
            "#tagid_3799"
        ],
        "3810": [
            "#tagid_3810"
        ],
        "3813": [
            "#tagid_3813"
        ],
        "3814": [
            "#tagid_3814"
        ],
        "3834": [
            "#tagid_3834"
        ],
        "3835": [
            "#tagid_3835"
        ],
        "3839": [
            "#tagid_3839"
        ],
        "3841": [
            "#tagid_3841"
        ],
        "3843": [
            "#tagid_3843"
        ],
        "3854": [
            "#tagid_3854"
        ],
        "3859": [
            "#tagid_3859"
        ],
        "3871": [
            "#tagid_3871"
        ],
        "3877": [
            "#tagid_3877"
        ],
        "3878": [
            "#tagid_3878"
        ],
        "3916": [
            "#tagid_3916"
        ],
        "3920": [
            "#tagid_3920"
        ],
        "3934": [
            "#tagid_3934"
        ],
        "3942": [
            "#tagid_3942"
        ],
        "3952": [
            "#tagid_3952"
        ],
        "3955": [
            "#tagid_3955"
        ],
        "3959": [
            "#tagid_3959"
        ],
        "3964": [
            "#tagid_3964"
        ],
        "3965": [
            "#tagid_3965"
        ],
        "3968": [
            "#tagid_3968"
        ],
        "3978": [
            "#tagid_3978"
        ],
        "3987": [
            "#tagid_3987"
        ],
        "3993": [
            "#tagid_3993"
        ],
        "4004": [
            "#tagid_4004"
        ],
        "4026": [
            "#tagid_4026"
        ],
        "4036": [
            "#tagid_4036"
        ],
        "4046": [
            "#tagid_4046"
        ],
        "4057": [
            "#tagid_4057"
        ],
        "4064": [
            "#tagid_4064"
        ],
        "4085": [
            "#tagid_4085"
        ],
        "4094": [
            "#tagid_4094"
        ],
        "4102": [
            "#tagid_4102"
        ],
        "4106": [
            "#tagid_4106"
        ],
        "4115": [
            "#tagid_4115"
        ],
        "4136": [
            "#tagid_4136"
        ],
        "4137": [
            "#tagid_4137"
        ],
        "4145": [
            "#tagid_4145"
        ],
        "4150": [
            "#tagid_4150"
        ],
        "4155": [
            "#tagid_4155"
        ],
        "4158": [
            "#tagid_4158"
        ],
        "4161": [
            "#tagid_4161"
        ],
        "4166": [
            "#tagid_4166"
        ],
        "4168": [
            "#tagid_4168"
        ],
        "4172": [
            "#tagid_4172"
        ],
        "4175": [
            "#tagid_4175"
        ],
        "4182": [
            "#tagid_4182"
        ],
        "4184": [
            "#tagid_4184"
        ],
        "4190": [
            "#tagid_4190"
        ],
        "4191": [
            "#tagid_4191"
        ],
        "4195": [
            "#tagid_4195"
        ],
        "4202": [
            "#tagid_4202"
        ],
        "4231": [
            "#tagid_4231"
        ],
        "4234": [
            "#tagid_4234"
        ],
        "4236": [
            "#tagid_4236"
        ],
        "4242": [
            "#tagid_4242"
        ],
        "4252": [
            "#tagid_4252"
        ],
        "4255": [
            "#tagid_4255"
        ],
        "4291": [
            "#tagid_4291"
        ],
        "4295": [
            "#tagid_4295"
        ],
        "4305": [
            "#tagid_4305"
        ],
        "4325": [
            "#tagid_4325"
        ],
        "4328": [
            "#tagid_4328"
        ],
        "4342": [
            "#tagid_4342"
        ],
        "4345": [
            "#tagid_4345"
        ],
        "4364": [
            "#tagid_4364"
        ],
        "4400": [
            "#tagid_4400"
        ],
        "4434": [
            "#tagid_4434"
        ],
        "4474": [
            "#tagid_4474"
        ],
        "4486": [
            "#tagid_4486"
        ],
        "4508": [
            "#tagid_4508"
        ],
        "4520": [
            "#tagid_4520"
        ],
        "4535": [
            "#tagid_4535"
        ],
        "4559": [
            "#tagid_4559"
        ],
        "4562": [
            "#tagid_4562"
        ],
        "4598": [
            "#tagid_4598"
        ],
        "4604": [
            "#tagid_4604"
        ],
        "4608": [
            "#tagid_4608"
        ],
        "4637": [
            "#tagid_4637"
        ],
        "4667": [
            "#tagid_4667"
        ],
        "4684": [
            "#tagid_4684"
        ],
        "4695": [
            "#tagid_4695"
        ],
        "4711": [
            "#tagid_4711"
        ],
        "4726": [
            "#tagid_4726"
        ],
        "4736": [
            "#tagid_4736"
        ],
        "4747": [
            "#tagid_4747"
        ],
        "4758": [
            "#tagid_4758"
        ],
        "4777": [
            "#tagid_4777"
        ],
        "4791": [
            "#tagid_4791"
        ],
        "4821": [
            "#tagid_4821"
        ],
        "4835": [
            "#tagid_4835"
        ],
        "4840": [
            "#tagid_4840"
        ],
        "4845": [
            "#tagid_4845"
        ],
        "4852": [
            "#tagid_4852"
        ],
        "4878": [
            "#tagid_4878"
        ],
        "4885": [
            "#tagid_4885"
        ],
        "4947": [
            "#tagid_4947"
        ],
        "4975": [
            "#tagid_4975"
        ],
        "4994": [
            "#tagid_4994"
        ],
        "5030": [
            "#tagid_5030"
        ],
        "5055": [
            "#tagid_5055"
        ],
        "5125": [
            "#tagid_5125"
        ],
        "5154": [
            "#tagid_5154"
        ],
        "5160": [
            "#tagid_5160"
        ],
        "5179": [
            "#tagid_5179"
        ],
        "5186": [
            "#tagid_5186"
        ],
        "5230": [
            "#tagid_5230"
        ],
        "5300": [
            "#tagid_5300"
        ],
        "5348": [
            "#tagid_5348"
        ],
        "5350": [
            "#tagid_5350"
        ],
        "5363": [
            "#tagid_5363"
        ],
        "5372": [
            "#tagid_5372"
        ],
        "5379": [
            "#tagid_5379"
        ],
        "5382": [
            "#tagid_5382"
        ],
        "5390": [
            "#tagid_5390"
        ],
        "5395": [
            "#tagid_5395"
        ],
        "5407": [
            "#tagid_5407"
        ],
        "5411": [
            "#tagid_5411"
        ],
        "5432": [
            "#tagid_5432"
        ],
        "5502": [
            "#tagid_5502"
        ],
        "5537": [
            "#tagid_5537"
        ],
        "5547": [
            "#tagid_5547"
        ],
        "5608": [
            "#tagid_5608"
        ],
        "5613": [
            "#tagid_5613"
        ],
        "5652": [
            "#tagid_5652"
        ],
        "5673": [
            "#tagid_5673"
        ],
        "5708": [
            "#tagid_5708"
        ],
        "5711": [
            "#tagid_5711"
        ],
        "5716": [
            "#tagid_5716"
        ],
        "5727": [
            "#tagid_5727"
        ],
        "5752": [
            "#tagid_5752"
        ],
        "5765": [
            "#tagid_5765"
        ],
        "5794": [
            "#tagid_5794"
        ],
        "5796": [
            "#tagid_5796"
        ],
        "5851": [
            "#tagid_5851"
        ],
        "5900": [
            "#tagid_5900"
        ],
        "5914": [
            "#tagid_5914"
        ],
        "5923": [
            "#tagid_5923"
        ],
        "5941": [
            "#tagid_5941"
        ],
        "5981": [
            "#tagid_5981"
        ],
        "6041": [
            "#tagid_6041"
        ],
        "6052": [
            "#tagid_6052"
        ],
        "6054": [
            "#tagid_6054"
        ],
        "6129": [
            "#tagid_6129"
        ],
        "6214": [
            "#tagid_6214"
        ],
        "6276": [
            "#tagid_6276"
        ],
        "6310": [
            "#tagid_6310"
        ],
        "6378": [
            "#tagid_6378"
        ],
        "6426": [
            "#tagid_6426"
        ],
        "6506": [
            "#tagid_6506"
        ],
        "6621": [
            "#tagid_6621"
        ],
        "6625": [
            "#tagid_6625"
        ],
        "6650": [
            "#tagid_6650"
        ],
        "6691": [
            "#tagid_6691"
        ],
        "6702": [
            "#tagid_6702"
        ],
        "6730": [
            "#tagid_6730"
        ],
        "6815": [
            "#tagid_6815"
        ],
        "6835": [
            "#tagid_6835"
        ],
        "6869": [
            "#tagid_6869"
        ],
        "6910": [
            "#tagid_6910"
        ],
        "6915": [
            "#tagid_6915"
        ],
        "6948": [
            "#tagid_6948"
        ],
        "6971": [
            "#tagid_6971"
        ],
        "7038": [
            "#tagid_7038"
        ],
        "7107": [
            "#tagid_7107"
        ],
        "7108": [
            "#tagid_7108"
        ],
        "7178": [
            "#tagid_7178"
        ],
        "7208": [
            "#tagid_7208"
        ],
        "7250": [
            "#tagid_7250"
        ],
        "7309": [
            "#tagid_7309"
        ],
        "7328": [
            "#tagid_7328"
        ],
        "7332": [
            "#tagid_7332"
        ],
        "7368": [
            "#tagid_7368"
        ],
        "7423": [
            "#tagid_7423"
        ],
        "7432": [
            "#tagid_7432"
        ],
        "7481": [
            "#tagid_7481"
        ],
        "7556": [
            "#tagid_7556"
        ],
        "7569": [
            "#tagid_7569"
        ],
        "7622": [
            "#tagid_7622"
        ],
        "7702": [
            "#tagid_7702"
        ],
        "7743": [
            "#tagid_7743"
        ],
        "7926": [
            "#tagid_7926"
        ],
        "7948": [
            "#tagid_7948"
        ],
        "8013": [
            "#tagid_8013"
        ],
        "8075": [
            "#tagid_8075"
        ],
        "8093": [
            "#tagid_8093"
        ],
        "8122": [
            "#tagid_8122"
        ],
        "8253": [
            "#tagid_8253"
        ],
        "8369": [
            "#tagid_8369"
        ],
        "8666": [
            "#tagid_8666"
        ],
        "8945": [
            "#tagid_8945"
        ],
        "9130": [
            "#tagid_9130"
        ],
        "9157": [
            "#tagid_9157"
        ],
        "9204": [
            "#tagid_9204"
        ],
        "9271": [
            "#tagid_9271"
        ],
        "9541": [
            "#tagid_9541"
        ],
        "9551": [
            "#tagid_9551"
        ],
        "9564": [
            "#tagid_9564"
        ],
        "9592": [
            "#tagid_9592"
        ],
        "9626": [
            "#tagid_9626"
        ],
        "9803": [
            "#tagid_9803"
        ],
        "10235": [
            "#tagid_10235"
        ],
        "10383": [
            "#tagid_10383"
        ],
        "10397": [
            "#tagid_10397"
        ],
        "10437": [
            "#tagid_10437"
        ],
        "10617": [
            "#tagid_10617"
        ],
        "10679": [
            "#tagid_10679"
        ],
        "10695": [
            "#tagid_10695"
        ],
        "10808": [
            "#tagid_10808"
        ],
        "10816": [
            "#tagid_10816"
        ],
        "11014": [
            "#tagid_11014"
        ],
        "11095": [
            "#tagid_11095"
        ],
        "11104": [
            "#tagid_11104"
        ],
        "11123": [
            "#tagid_11123"
        ],
        "11333": [
            "#tagid_11333"
        ],
        "11634": [
            "#tagid_11634"
        ],
        "12057": [
            "#tagid_12057"
        ],
        "12095": [
            "#tagid_12095"
        ],
        "12190": [
            "#tagid_12190"
        ],
        "12472": [
            "#tagid_12472"
        ],
        "12686": [
            "#tagid_12686"
        ],
        "13070": [
            "#tagid_13070"
        ],
        "13276": [
            "#tagid_13276"
        ],
        "13382": [
            "#tagid_13382"
        ],
        "13577": [
            "#tagid_13577"
        ],
        "13782": [
            "#tagid_13782"
        ],
        "13906": [
            "#tagid_13906"
        ],
        "14139": [
            "#tagid_14139"
        ],
        "14720": [
            "#tagid_14720"
        ],
        "14906": [
            "#tagid_14906"
        ],
        "15045": [
            "#tagid_15045"
        ],
        "15277": [
            "#tagid_15277"
        ],
        "15564": [
            "#tagid_15564"
        ],
        "15868": [
            "#tagid_15868"
        ],
        "15954": [
            "#tagid_15954"
        ],
        "16094": [
            "#tagid_16094"
        ],
        "16250": [
            "#tagid_16250"
        ],
        "16598": [
            "#tagid_16598"
        ],
        "16689": [
            "#tagid_16689"
        ],
        "17015": [
            "#tagid_17015"
        ],
        "17305": [
            "#tagid_17305"
        ],
        "17337": [
            "#tagid_17337"
        ],
        "17389": [
            "#tagid_17389"
        ],
        "17770": [
            "#tagid_17770"
        ],
        "17894": [
            "#tagid_17894"
        ],
        "18594": [
            "#tagid_18594"
        ],
        "19568": [
            "#tagid_19568"
        ],
        "19780": [
            "#tagid_19780"
        ],
        "19995": [
            "#tagid_19995"
        ],
        "20486": [
            "#tagid_20486"
        ],
        "21006": [
            "#tagid_21006"
        ],
        "21635": [
            "#tagid_21635"
        ],
        "21725": [
            "#tagid_21725"
        ],
        "21978": [
            "#tagid_21978"
        ],
        "22602": [
            "#tagid_22602"
        ],
        "22955": [
            "#tagid_22955"
        ],
        "23491": [
            "#tagid_23491"
        ],
        "24003": [
            "#tagid_24003"
        ],
        "25085": [
            "#tagid_25085"
        ],
        "25959": [
            "#tagid_25959"
        ],
        "26921": [
            "#tagid_26921"
        ],
        "27758": [
            "#tagid_27758"
        ],
        "28444": [
            "#tagid_28444"
        ],
        "29482": [
            "#tagid_29482"
        ],
        "30358": [
            "#tagid_30358"
        ],
        "31275": [
            "#tagid_31275"
        ],
        "31579": [
            "#tagid_31579"
        ],
        "32322": [
            "#tagid_32322"
        ],
        "33572": [
            "#tagid_33572"
        ],
        "35079": [
            "#tagid_35079"
        ],
        "37376": [
            "#tagid_37376"
        ],
        "42089": [
            "#tagid_42089"
        ],
        "42152": [
            "#tagid_42152"
        ],
        "42804": [
            "#tagid_42804"
        ],
        "44868": [
            "#tagid_44868"
        ],
        "46348": [
            "#tagid_46348"
        ],
        "47827": [
            "#tagid_47827"
        ],
        "49213": [
            "#tagid_49213"
        ],
        "52406": [
            "#tagid_52406"
        ],
        "56690": [
            "#tagid_56690"
        ],
        "61357": [
            "#tagid_61357"
        ],
        "71389": [
            "#tagid_71389"
        ],
        "87918": [
            "#tagid_87918"
        ],
        "91114": [
            "#tagid_91114"
        ],
        "96359": [
            "#tagid_96359"
        ],
        "97070": [
            "#tagid_97070"
        ],
        "97376": [
            "#tagid_97376"
        ],
        "117648": [
            "#tagid_117648"
        ],
        "123332": [
            "#tagid_123332"
        ],
        "129761": [
            "#tagid_129761"
        ],
        "150626": [
            "#tagid_150626"
        ],
        "158638": [
            "#tagid_158638"
        ],
        "176981": [
            "#tagid_176981"
        ],
        "180368": [
            "#tagid_180368"
        ],
        "189941": [
            "#tagid_189941"
        ],
        "198631": [
            "#tagid_198631"
        ],
        "198913": [
            "#tagid_198913"
        ],
        "220585": [
            "#tagid_220585"
        ],
        "252854": [
            "#tagid_252854"
        ],
        "255534": [
            "#tagid_255534"
        ],
        "323922": [
            "#tagid_323922"
        ],
        "324176": [
            "#tagid_324176"
        ],
        "337964": [
            "#tagid_337964"
        ],
        "353880": [
            "#tagid_353880"
        ],
        "454187": [
            "#tagid_454187"
        ],
        "507423": [
            "#tagid_507423"
        ],
        "552282": [
            "#tagid_552282"
        ],
        "560542": [
            "#tagid_560542"
        ],
        "603297": [
            "#tagid_603297"
        ],
        "615955": [
            "#tagid_615955"
        ],
        "620519": [
            "#tagid_620519"
        ],
        "723991": [
            "#tagid_723991"
        ],
        "745697": [
            "#tagid_745697"
        ],
        "760247": [
            "#tagid_760247"
        ],
        "769306": [
            "#tagid_769306"
        ],
        "776177": [
            "#tagid_776177"
        ],
        "791774": [
            "#tagid_791774"
        ],
        "847164": [
            "#tagid_847164"
        ],
        "856791": [
            "#tagid_856791"
        ],
        "889937": [
            "#tagid_889937"
        ],
        "916648": [
            "#tagid_916648"
        ],
        "1023537": [
            "#tagid_1023537"
        ],
        "1084988": [
            "#tagid_1084988"
        ],
        "1091588": [
            "#tagid_1091588"
        ],
        "1100686": [
            "#tagid_1100686"
        ],
        "1100687": [
            "#tagid_1100687"
        ],
        "1100688": [
            "#tagid_1100688"
        ],
        "1100689": [
            "#tagid_1100689"
        ],
        "1199779": [
            "#tagid_1199779"
        ],
        "1220528": [
            "#tagid_1220528"
        ],
        "1239876": [
            "#tagid_1239876"
        ],
        "1254546": [
            "#tagid_1254546"
        ],
        "1254552": [
            "#tagid_1254552"
        ],
        "1320952": [
            "#tagid_1320952"
        ],
        "1352486": [
            "#tagid_1352486"
        ]
    },
    "success": 1
}
```