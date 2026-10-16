# GET /events/ajaxgetpartnereventspageable/

Returns a page of partner events for the given group and game, paginated with `offset` and `count`.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/events/ajaxgetpartnereventspageable/`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clan_accountid` | number | No | The 32-bit account ID of the group |
> | `appid` | number | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `offset` | number | No | The starting offset |
> | `count` | number | No | The number of items |
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |
> | `exclude_tags` | string | No | Comma-separated list of event tags to exclude |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `events[]` | array | The events |
> | `events[].gid` | string | The 64-bit ID of the event |
> | `events[].clan_steamid` | string | The 64-bit SteamID of the group |
> | `events[].event_name` | string | The name of the event |
> | `events[].event_type` | number | The numeric event type |
> | `events[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `events[].server_address` | string | The server address |
> | `events[].server_password` | string | The server password |
> | `events[].rtime32_start_time` | number | Unix timestamp when the event starts |
> | `events[].rtime32_end_time` | number | Unix timestamp when the event ends |
> | `events[].comment_count` | number | The number of comments |
> | `events[].creator_steamid` | string | The 64-bit SteamID of the creator |
> | `events[].last_update_steamid` | string | The 64-bit SteamID of the user who last updated the event |
> | `events[].event_notes` | string | Notes about the event |
> | `events[].jsondata` | string | JSON data associated with the event |
> | `events[].announcement_body` | object | The announcement body |
> | `events[].announcement_body.gid` | string | The 64-bit ID of the announcement |
> | `events[].announcement_body.clanid` | string | The 32-bit account ID of the group |
> | `events[].announcement_body.posterid` | string | The 64-bit SteamID of the poster |
> | `events[].announcement_body.headline` | string | The headline |
> | `events[].announcement_body.posttime` | number | Unix timestamp of the post |
> | `events[].announcement_body.updatetime` | number | Unix timestamp of the last update |
> | `events[].announcement_body.body` | string | The body text |
> | `events[].announcement_body.commentcount` | number | The number of comments |
> | `events[].announcement_body.tags[]` | array | The tags |
> | `events[].announcement_body.language` | number | Language |
> | `events[].announcement_body.hidden` | number | Whether it is hidden |
> | `events[].announcement_body.forum_topic_id` | string | The forum topic ID |
> | `events[].announcement_body.event_gid` | string | The 64-bit ID of the event |
> | `events[].announcement_body.voteupcount` | number | The number of upvotes |
> | `events[].announcement_body.votedowncount` | number | The number of downvotes |
> | `events[].announcement_body.ban_check_result` | number | The ban check result |
> | `events[].announcement_body.banned` | number | Whether the announcement is banned |
> | `events[].published` | number | Whether the event is published |
> | `events[].hidden` | number | Whether it is hidden |
> | `events[].rtime32_visibility_start` | number | Unix timestamp when the event becomes visible |
> | `events[].rtime32_visibility_end` | number | Unix timestamp when the event stops being visible |
> | `events[].broadcaster_accountid` | number | The account ID of the broadcaster |
> | `events[].follower_count` | number | The number of followers |
> | `events[].ignore_count` | number | The number of users ignoring the event |
> | `events[].forum_topic_id` | string | The forum topic ID |
> | `events[].rtime32_last_modified` | number | Unix timestamp of the last modification |
> | `events[].news_post_gid` | string | The 64-bit ID of the news post |
> | `events[].rtime_mod_reviewed` | number | Unix timestamp when moderation was reviewed |
> | `events[].featured_app_tagid` | number | The tag ID of the featured app |
> | `events[].referenced_appids[]` | array | Array of referenced Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `events[].build_id` | number | The build ID |
> | `events[].build_branch` | string | The build branch |
> | `events[].unlisted` | number | Whether the event is unlisted |
> | `events[].rtime_created` | number | Unix timestamp when the event was created |
> | `events[].votes_up` | number | The number of upvotes |
> | `events[].votes_down` | number | The number of downvotes |
> | `events[].comment_type` | string | The comment type |
> | `events[].gidfeature` | string | The feature ID |
> | `events[].gidfeature2` | string | The secondary feature ID |
> | `events[].clan_steamid_original` | string | The original 64-bit SteamID of the group |

## Example
```
GET https://store.steampowered.com/events/ajaxgetpartnereventspageable/?clan_accountid=554111&appid=440&offset=0&count=3&l=english
```
```json
{
    "events": [
        {
            "gid": "714540659097207473",
            "clan_steamid": "103582791430075519",
            "event_name": "Team Fortress 2 Update Released",
            "event_type": 12,
            "appid": 440,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1791830580,
            "rtime32_end_time": 1791835201,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_logo\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":530,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"automatically_push_updated_source\":true}",
            "announcement_body": {
                "gid": "714540659097207474",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Team Fortress 2 Update Released",
                "posttime": 1791830635,
                "updatetime": 1791830635,
                "body": "An update to Team Fortress 2 has been released. The update will be applied automatically when you restart Team Fortress 2. The major changes include:\n\n[list]\n[*]Added 'No Grenades' style for the General's Greatcoat\n[*]Fixed regression in the Sandwich Diner war paint\n[*]Fixed an exploit where the Dragon's Fury could crash the server\n[*]Updated the in-game item importer to support the Medic's backpack bodygroup\n[*]Updated the style names for The Damage Dealer\n[*]Updated the Flor de Muerto Unusual effect to fix to fix clutter issues\n[*]Updated the Electric Impulse Unusual effect to fix visibility issues\n[*]Updated the Hat of Undeniable Wealth and Respect to fix missing BLU skin and low-res materials\n[*]Updated koth_sawmill_event[list]\n[*]Added new portals that spawn for the team that loses the point in their own respawn room in an attempt to help them (suggestion by Dewill)\n[*]Fixed RED teleport spawn being unusable by clients\n[*]Fixed random particles not working on cap\n[*]Fixed eyes under point not moving around\n[*]Fixed clipping on roof near RED spawn\n[*]Fixed damage numbers for kill zone in underworld\n[*]Changed some overlays\n[*]Minor Luxel optimization[/list]\n[*]Updated koth_trainsawlaser[list]\n[*]Improved overall map performance\n[*]Slightly lowered respawn times\n[*]Added missing nobuilds to rooftops (thanks Mr. Happy Face!)\n[*]Added nobuilds under stairs on each side of the map\n[*]Updated some particle effects\n[*]Marked some less important particles as weather effects, which allows them to be turned off for improved performance\n[*]Fixed being able to shoot through balcony railings (thanks Casapillar!)\n[*]Fixed stuck-in-floor bug on train that falls just outside of spawn\n[*]Fixed floating light outside of map (thanks orizyre!)\n[*]Fixed vphysics spam in console[/list]\n[*]Updated Updated zi_atoll, zi_blazehattan, zi_devastation_final1, zi_murky, zi_sanitarium, and zi_woods[list]\n[*]Fixed Zombie ability icons sometimes turning into a white line between level changes \n[*]Fixed \"Heal\" ability icon creating a gray line on the screen[/list]\n[*]Updated zi_murky (additional changes)[list]\n[*]Removed nobuilds from rooftops \n[*]Fixed missing human spawn triggers[/list]\n[*]Updated zi_blazehattan, zi_devastation_final1, zi_sanitarium, and zi_woods (additional changes)[list]\n[*]More clipping and trigger fixes[/list]\n[/list]\n",
                "commentcount": 160,
                "tags": [
                    "patchnotes",
                    "mod_reviewed",
                    "ModAct_487176015_1791833106_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069880290959691",
                "event_gid": "714540659097207473",
                "voteupcount": 1695,
                "votedowncount": 79,
                "ban_check_result": 0,
                "banned": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "594069880290959691",
            "rtime32_last_modified": 1792156620,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791833106,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791410557,
            "votes_up": 1695,
            "votes_down": 79,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069880290959691",
            "clan_steamid_original": "103582791430075519"
        },
        {
            "gid": "714540659097207469",
            "clan_steamid": "103582791430075519",
            "event_name": "Operation Mooncrash War Paint Contest Results",
            "event_type": 28,
            "appid": 440,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1791408240,
            "rtime32_end_time": 1791411660,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_summary\":[\"The Operation Mooncrash War Paint Contest results are in! The grand winners and runner-ups have been decided!\",\"Ergebnisse des Kriegsbemalung-Wettbewerbs „Operation Mooncrash“ stehen fest. Die Hauptgewinner und Zweitplatzierten stehen fest!\",\"Les résultats du concours de peintures de guerre de l'Operation Mooncrash sont tombés ! Les œuvres gagnantes et les finalistes ont été sélectionnées !\",\"I risultati del concorso di Vernici di Guerra dell'Operazione Mooncrash sono arrivati! I vincitori assoluti e i secondi classificati sono stati decisi!\",\"문크래시 작전 무기 도색 공모전 결과가 발표되었습니다! 우승자와 준우승자가 확정되었습니다!\",\"¡Ya tenemos los resultados del Concurso de Pinturas de Guerra Operación Mooncrash! ¡Ya sabemos quiénes son los grandes vencedores y los finalistas!\",\"Operation Mooncrash（撞月行动）战绘大赛结果出炉！各个类别的冠亚军现已揭晓！\",\"月墜行動戰漆競賽結果出爐了！榜首和其它獲獎作品現已揭曉！\",\"Объявляем результаты конкурса боевых красок операции Mooncrash! Стали известны победители и призёры!\",\"ผลการประกวดสีพร้อมรบ Operation Mooncrash ออกมาแล้ว! เราได้ผู้ชนะเลิศและรองผู้ชนะเลิศแล้ว!\",\"オペレーション・ムーンクラッシュ ウォーペイントコンテストの結果を発表！大会優勝者と準優勝者が決定！\",\"Já foram anunciados os resultados do concurso de Tintas de Guerra da Operation Mooncrash! Os grandes vencedores e os restantes classificados foram escolhidos!\",\"Już znamy wyniki konkursu barw wojennych operacji Mooncrash! Zostali wyłonieni zwycięzcy oraz zdobywcy drugiego miejsca!\",\"Resultaterne fra Operation Mooncrash-krigsmalingskonkurrencen er klar! De endelige vindere og andenpladser er fundet!\",null,\"Operaatio Mooncrashin sotamaalikilpailun tulokset on julkaistu. Voittajat ja kakkossijalle tulleet on ratkaistu.\",\"Resultater fra krigsmalingskonkurransen for Operation Mooncrash er klare! Vinnerne og andreplassene er nå kåret!\",\"Resultaten från krigsfärgstävlingen för Operation Mooncrash är här! Vinnarna och tvåorna har utsetts!\",\"Megvannak az Operation Mooncrash harci festés verseny eredményei! Kiválasztásra kerültek a győztesek és a második helyezettek!\",\"Výsledky soutěže válečných maskování Operation Mooncrash jsou tu! Prohlédněte si to nejlepší, co nám bylo posláno!\",\"Rezultatele concursului de vopsele de război au sosit! Marii câștigători și lucrările demne de mențiune au fost stabilite!\",\"Mooncrash Operasyonu Savaş Boyası Yarışması'nın sonuçları belli oldu! Kazananlar ve finalistler belirlendi!\",\"O resultado do concurso de Tintas de Guerra da Operação Mooncrash foi divulgado! Os grandes vencedores, segundo e terceiro lugar foram decididos!\",\"Резултатите от конкурса за военни бои от „Операция „Лунен трясък“ са налице! Големите победители и подгласниците бяха определени!\",\"Τα αποτελέσματα διαγωνισμού βαφής πολέμου της Επιχείρησης Mooncrash είναι εδώ! Βγήκε η απόφαση για τους μεγάλους νικητές και τους φιναλίστ!\",null,\"Оголошуємо результати конкурсу воєнних барв «Операція Mooncrash»! Ми визначили переможців та призерів!\",\"¡Ya tenemos los resultados del concurso de Pinturas de Guerra de la Operación Mooncrash! ¡Ya se escogieron a los grandes ganadores y finalistas!\",null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_logo\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":530,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"automatically_push_updated_source\":true}",
            "announcement_body": {
                "gid": "714540659097207470",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Operation Mooncrash War Paint Contest Results",
                "posttime": 1791408271,
                "updatetime": 1791408271,
                "body": "[img]{STEAM_CLAN_LOC_IMAGE}/554111/94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png[/img]\n(Image credit: Mac)\n\n[b]The Operation Mooncrash War Paint Contest results are in![/b] After being rated based on the three criteria of Theme Adherence/Concept, Execution, and Personal Preference, the grand winners and runner-ups have been decided!\n\nThe winners and other awesome submissions have been put into the main [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3781205042]Operation Mooncrash Collection[/url]. Every entry for the war paint contest has been placed into the [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3798614326]Entries Collection[/url]. The project is still accepting submissions, even war paints, if you still want to contribute.\n\nAlso, the [b]Map Assets Contest deadline has been extended to the [u]end of November[/u][/b] and has received a prize pool boost to [u][b]330 keys[/b][/u]! You can still participate by making posters, world textures, gameplay assets, environment assets, and detail props.\n\nTo participate in the Map Assets Contest, join their [url=https://discord.com/invite/6C4858e4JB]Discord Server[/url]!",
                "commentcount": 162,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487176015_1791410077_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069369071422348",
                "event_gid": "714540659097207469",
                "voteupcount": 2111,
                "votedowncount": 142,
                "ban_check_result": 0,
                "banned": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "594069369071422348",
            "rtime32_last_modified": 1792156028,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791410078,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791407971,
            "votes_up": 2111,
            "votes_down": 142,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069369071422348",
            "clan_steamid_original": "103582791430075519"
        },
        {
            "gid": "714540024688805878",
            "clan_steamid": "103582791430075519",
            "event_name": "Team Fortress 2 Update Released",
            "event_type": 12,
            "appid": 440,
            "server_address": null,
            "server_password": null,
            "rtime32_start_time": 1791241320,
            "rtime32_end_time": 1791246601,
            "comment_count": 0,
            "creator_steamid": "0",
            "last_update_steamid": "0",
            "event_notes": "see announcement body",
            "jsondata": "{\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_logo\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":530,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"automatically_push_updated_source\":true}",
            "announcement_body": {
                "gid": "714540024688805879",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Team Fortress 2 Update Released",
                "posttime": 1791241362,
                "updatetime": 1791241362,
                "body": "An update to Team Fortress 2 has been released. The update will be applied automatically when you restart Team Fortress 2. The major changes include:\n\n[list]\n[*]Added sv_wallbug convar to allow previous movement behavior on community servers (related to the missed note at the bottom)\n[*]Fixed view jitter that occurs and persists when playing for extended periods of time\n[*]Fixed snd_mix_async from crashing the game\n[*]Fixed sv_parallel_sendsnapshot\n[*]Fixed Marshlands contract not activating\n[*]Fixed the Skeleton Crew not hiding the Sniper bullets\n[*]Fixed the Bone Chiller not hiding the correct bodygroup\n[*]Fixed additional bodygroup settings for styles not being applied to disguised Spies\n[*]Updated the Bounty Hunter's Brim to fix a problem with the materials\n[*]Updated the Clowning Cowl[list]\n[*]Fixed minor clipping issue on Pyro's right shoulder strap for the Untucked style in some standing poses\n[*]Fixed texture warping on the Tucked style[/list]\n[*]Fixed the \"Get a train, saw, or laser kill\" objective on TrainSawLaser not counting kills\n[*]Updated Marshlands to use mp_winlimit 2 like last year\n[*]Updated the numbers required to complete the Scaredy-Cat bonus objectives\n[*]Updated quest objectives for Outburst (VSH)\n[*]Updated zi_blazehattan, zi_devastation_final1, zi_murky, zi_sanitarium, and zi_woods to fix out-of-bounds exploits using Zombie Engineer's Beacon\n[*]Custom Maps[list]\n[*]Increased various limits for new custom maps\n[*]Added -notjuncsdetail option to VBSP[/list]\n[/list]\nMissed from the Halloween update:\n[list]\n[*]Fixed a bug where players could have a chance to get stuck in certain oblique angles of walls and props\n[/list]\n",
                "commentcount": 170,
                "tags": [
                    "patchnotes",
                    "mod_reviewed",
                    "ModAct_783923276_1791242717_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069100231292834",
                "event_gid": "714540024688805878",
                "voteupcount": 1812,
                "votedowncount": 100,
                "ban_check_result": 0,
                "banned": 0
            },
            "published": 1,
            "hidden": 0,
            "rtime32_visibility_start": 0,
            "rtime32_visibility_end": 0,
            "broadcaster_accountid": 0,
            "follower_count": 0,
            "ignore_count": 0,
            "forum_topic_id": "594069100231292834",
            "rtime32_last_modified": 1792136765,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791242717,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791239357,
            "votes_up": 1812,
            "votes_down": 100,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069100231292834",
            "clan_steamid_original": "103582791430075519"
        }
    ],
    "success": 1
}
```
