# GET /textfilter/ajaxgetfriendslist

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/textfilter/ajaxgetfriendslist`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `friendslist` | object | `TODO` |
> | `friendslist.bincremental` | boolean | `TODO` |
> | `friendslist.friends[]` | array | `TODO` |
> | `friendslist.friends[].ulfriendid` | string | `TODO` |
> | `friendslist.friends[].efriendrelationship` | number | `TODO` |


## Example
```
GET https://steamcommunity.com/textfilter/ajaxgetfriendslist
```
```json
{
    "success": 1,
    "friendslist": {
        "bincremental": false,
        "friends": [
            {
                "ulfriendid": "76561197960266962",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960268165",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960330502",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960330700",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960469784",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960699741",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197960906909",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961038549",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961066193",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961072127",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961121834",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961155566",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197961345984",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197962630138",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197962872631",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197963259080",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197963533944",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197963550511",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197963568728",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197963933537",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964153663",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964343044",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964741948",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964799523",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964857849",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197964952727",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197965058266",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197966244188",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197966384101",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197966576809",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197966873544",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197968145858",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197968410781",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197968781961",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197968889836",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197969050296",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197969548941",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197969810632",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197971026489",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197971354797",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197971532731",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197972259379",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197973172839",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197974535175",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197974872085",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197975069600",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197975995056",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197976116287",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197976520562",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197976923334",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197977118118",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197978249317",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197979043237",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197979293170",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197979911851",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197980053060",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197980057479",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197980437027",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197980638659",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197980647317",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197981111953",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197981236339",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197981641721",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197981923464",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197982273259",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197983147063",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197983311223",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197983942971",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197984235967",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197984713986",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197984850545",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197984876011",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197985787896",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197985868963",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197986704984",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197986767957",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197986855888",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197987038288",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197988042389",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197988248619",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197988498230",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197988536673",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197988712393",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197989515869",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197990087627",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197990705923",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197991230424",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197991860558",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197991899002",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197992187539",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197992397236",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197992461004",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197992515472",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197992976107",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197993054684",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197993310442",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197993864173",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197993889991",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197994153029",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197994403655",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197994616562",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197994697350",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197995311116",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197995504559",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197995721678",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197996281542",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197996850117",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197997177969",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197998011762",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197998015287",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197998366435",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197998726360",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197999184025",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197999817174",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197999836504",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197999894094",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561197999950822",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198000240943",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198000537256",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198000958786",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198001003883",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198001518866",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198001534603",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198001633057",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198001752554",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198002479381",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198002555892",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198003041763",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198003743604",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198003910945",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198003980071",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198004685072",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198005126009",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198005443625",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198005489459",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198005667734",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198006218423",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198006325591",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198006709426",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198007242929",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198007905515",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008389129",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008512284",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008570213",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008597182",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008683228",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198008972133",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198009111004",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198009203789",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198009510649",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198009614394",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198010216447",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198010287383",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198011697579",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198012193401",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198012873738",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198014241094",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198014479894",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198014528183",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198015299010",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198015379700",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198016006136",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198016925971",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198017172075",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198017329042",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198017755897",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198018135614",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198018655473",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198019946240",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198019959131",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198020130463",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198020275445",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198020735592",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198020746864",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198021227015",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198021618481",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198021653480",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022088814",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022424601",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022543335",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022667318",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022687450",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198022763397",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198023455525",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198023942394",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198024186744",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198025228500",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198025251713",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198025338190",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198025711885",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198025788200",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198026324627",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198026489031",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198027034035",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198027284699",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198027340514",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198027972206",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198028192996",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198028462766",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198028908717",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198029157221",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198029865221",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198030273896",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198030793148",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198030853359",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198031911492",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198032978508",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198033767215",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198034125788",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198034698530",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198035287010",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198035680861",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198036215543",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198036307608",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198037867621",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198038397767",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198038877672",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198039238163",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198039408534",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198040013516",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198040720158",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198041503217",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198041669718",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198042433628",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198042965266",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198043327000",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044222831",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044316366",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044567856",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044625018",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044762030",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044920564",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198044969816",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198045916408",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198046276141",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198046750269",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198046901339",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198047096762",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198047647618",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198047832790",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198049340111",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198049761292",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198050301839",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198050759880",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198051220455",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198051887652",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198053398526",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198053478305",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198053547666",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198054489822",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198054722464",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198054902790",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198054962002",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198056397739",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198056868899",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198057143781",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198057252542",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198057683223",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198060653870",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198061745993",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198061962632",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198062157703",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198062237876",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198062778754",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198063214200",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198064290276",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198064551160",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198064568395",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198064815331",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198065045875",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198065455826",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198066207909",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198066726742",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198067570153",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198069439929",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198069621961",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198069770594",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198070633504",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198072943845",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198073355162",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198073819114",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198074041389",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198074224785",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198077508927",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198077667123",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198077716300",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198078014418",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198078418180",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198078976244",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198079094388",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198079603837",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198079872086",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198081630321",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198083828424",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198084165211",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198084374770",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198085415059",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198086538167",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198086704293",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198087066156",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198089020397",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198089561967",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198090950904",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198093137250",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198093198553",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198093309820",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198094251434",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198094835918",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198094861444",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198095049646",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198095784193",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198095881443",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198096414640",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198096546870",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198096688299",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198097116395",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198097582565",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198097791264",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198097838717",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198099424113",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198101276222",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198101523563",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198102767019",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198103981268",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198106114299",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198106123852",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198107827378",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198107908697",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198110063361",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198113153396",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198113681434",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198116455915",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198117231697",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198118613540",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198118732199",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198119550486",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198120275980",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198120428382",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198120621045",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198121344762",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198123775672",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198124156121",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198126808102",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198127829609",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198128812932",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198129539503",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198136119195",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198136881436",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198136948483",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198137227362",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198138461295",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198138923135",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198139364786",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198139720619",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198140511365",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198140609871",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198140686187",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198140799868",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198141203199",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198144739700",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198145871719",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198145894149",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198147284837",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198150831914",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198152760885",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198152927983",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198155189609",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198155300649",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198155558727",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198155771509",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198156231352",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198156289223",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198156433226",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198157518832",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198158969968",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198160736661",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198161773201",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198162501790",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198163248200",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198163592432",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198164576932",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198164936172",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198166262482",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198166407185",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198168375360",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198171359923",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198173473939",
                "efriendrelationship": 4
            },
            {
                "ulfriendid": "76561198176280047",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198179180519",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198179350550",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198182280559",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198183436147",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198186166653",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198187474390",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198188806562",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198191712274",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198192296891",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198192399786",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198194939297",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198198046918",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198198580183",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198198921923",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198201853207",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198202554850",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198205070500",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198205653940",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198207477813",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198210957521",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198212201781",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198214591661",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198214801411",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198216013473",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198218141715",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198218236092",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198219343843",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198219946065",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198225699212",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198231716700",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198241432646",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198244964232",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198250502334",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198251201618",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198253210780",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198254107383",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198256917957",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198257378251",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198257454369",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198258519332",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198258524831",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198262137331",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198265734935",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198266283096",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198269021073",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198276115160",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198276556607",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198277408756",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198279583339",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198279616701",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198281895190",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198282675834",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198283357527",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198285918523",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198289193091",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198292570124",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198295980226",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198298248374",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198298941708",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198299137085",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198299753440",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198301549219",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198302570814",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198304786561",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198306052993",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198308953234",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198313286664",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198314055646",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198316556257",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198317745801",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198320856523",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198330791862",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198335873726",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198336459823",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198340338741",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198345370168",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198345578053",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198347960524",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198348711414",
                "efriendrelationship": 4
            },
            {
                "ulfriendid": "76561198352957086",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198357077837",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198362250735",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198364473305",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198371483352",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198381777888",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198397192510",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198405247881",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198419513429",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198426886877",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198815139803",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198844540084",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198851405948",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198863185402",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198873903801",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561198994009954",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561199056981539",
                "efriendrelationship": 3
            },
            {
                "ulfriendid": "76561199174674497",
                "efriendrelationship": 4
            }
        ]
    }
}
```