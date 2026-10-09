# GET /events/ajaxgetadjacentpartnerevents

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetadjacentpartnerevents/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clan_accountid` | string | No | The 32-bit account ID of the group |
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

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
> | `events[].votes_up` | number | The number of upvotes |
> | `events[].votes_down` | number | The number of downvotes |
> | `events[].comment_type` | string | The comment type |
> | `events[].gidfeature` | string | The feature ID |
> | `events[].gidfeature2` | string | The secondary feature ID |

## Example
```
GET https://store.steampowered.com/events/ajaxgetadjacentpartnerevents/?clan_accountid=554111&appid=440
```
```json
{
    "success": 1,
    "events": [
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
            "jsondata": "{\"localized_summary\":[\"The Operation Mooncrash War Paint Contest results are in! The grand winners and runner-ups have been decided!\",\"Ergebnisse des Kriegsbemalung-Wettbewerbs „Operation Mooncrash“ stehen fest. Die Hauptgewinner und Zweitplatzierten stehen fest!\",\"Les résultats du concours de peintures de guerre de l'Operation Mooncrash sont tombés ! Les œuvres gagnantes et les finalistes ont été sélectionnées !\",\"I risultati del concorso di Vernici di Guerra dell'Operazione Mooncrash sono arrivati! I vincitori assoluti e i secondi classificati sono stati decisi!\",\"문크래시 작전 무기 도색 공모전 결과가 발표되었습니다! 우승자와 준우승자가 확정되었습니다!\",\"¡Ya tenemos los resultados del Concurso de Pinturas de Guerra Operación Mooncrash! ¡Ya sabemos quiénes son los grandes vencedores y los finalistas!\",\"Operation Mooncrash（撞月行动）战绘大赛结果出炉！各个类别的冠亚军现已揭晓！\",\"月墜行動戰漆競賽結果出爐了！榜首和其它獲獎作品現已揭曉！\",\"Объявляем результаты конкурса боевых красок операции Mooncrash! Стали известны победители и призёры!\",\"ผลการประกวดสีพร้อมรบ Operation Mooncrash ออกมาแล้ว! เราได้ผู้ชนะเลิศและรองผู้ชนะเลิศแล้ว!\",\"オペレーション・ムーンクラッシュ ウォーペイントコンテストの結果を発表！大会優勝者と準優勝者が決定！\",\"Já foram anunciados os resultados do concurso de Tintas de Guerra da Operation Mooncrash! Os grandes vencedores e os restantes classificados foram escolhidos!\",\"Już znamy wyniki konkursu barw wojennych operacji Mooncrash! Zostali wyłonieni zwycięzcy oraz zdobywcy drugiego miejsca!\",\"Resultaterne fra Operation Mooncrash-krigsmalingskonkurrencen er klar! De endelige vindere og andenpladser er fundet!\",null,\"Operaatio Mooncrashin sotamaalikilpailun tulokset on julkaistu. Voittajat ja kakkossijalle tulleet on ratkaistu.\",\"Resultater fra krigsmalingskonkurransen for Operation Mooncrash er klare! Vinnerne og andreplassene er nå kåret!\",\"Resultaten från krigsfärgstävlingen för Operation Mooncrash är här! Vinnarna och tvåorna har utsetts!\",\"Megvannak az Operation Mooncrash harci festés verseny eredményei! Kiválasztásra kerültek a győztesek és a második helyezettek!\",\"Výsledky soutěže válečných maskování Operation Mooncrash jsou tu! Prohlédněte si to nejlepší, co nám bylo posláno!\",\"Rezultatele concursului de vopsele de război au sosit! Marii câștigători și lucrările demne de mențiune au fost stabilite!\",\"Mooncrash Operasyonu Savaş Boyası Yarışması'nın sonuçları belli oldu! Kazananlar ve finalistler belirlendi!\",null,\"Резултатите от конкурса за военни бои от „Операция „Лунен трясък“ са налице! Големите победители и подгласниците бяха определени!\",\"Τα αποτελέσματα διαγωνισμού βαφής πολέμου της Επιχείρησης Mooncrash είναι εδώ! Βγήκε η απόφαση για τους μεγάλους νικητές και τους φιναλίστ!\",null,\"Оголошуємо результати конкурсу воєнних барв «Операція Mooncrash»! Ми визначили переможців та призерів!\",\"¡Ya tenemos los resultados del concurso de Pinturas de Guerra de la Operación Mooncrash! ¡Ya se escogieron a los grandes ganadores y finalistas!\",null,null,null,null],\"localized_title_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_capsule_image\":[\"94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png\",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"bSaleEnabled\":false,\"sale_show_creator\":false,\"sale_sections\":[],\"sale_browsemore_text\":\"\",\"sale_browsemore_url\":\"\",\"sale_browsemore_color\":\"\",\"sale_browsemore_bgcolor\":\"\",\"localized_sale_header\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_overlay\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_product_mobile_banner\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_sale_logo\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"sale_font\":\"\",\"sale_background_color\":\"\",\"sale_header_offset\":530,\"referenced_appids\":[],\"bBroadcastEnabled\":false,\"broadcastChatSetting\":\"hide\",\"default_broadcast_title\":\"#Broadcast_default_title_dev\",\"localized_broadcast_left_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"localized_broadcast_right_image\":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null],\"broadcast_whitelist\":[],\"bScheduleEnabled\":false,\"scheduleEntries\":[],\"automatically_push_updated_source\":true}",
            "announcement_body": {
                "gid": "714540659097207470",
                "clanid": "554111",
                "posterid": "0",
                "headline": "Operation Mooncrash War Paint Contest Results",
                "posttime": 1791408271,
                "updatetime": 1791408271,
                "body": "[img]{STEAM_CLAN_LOC_IMAGE}/554111/94e7166d8fea185b807e44f2c3d7081b1f49ca9d.png[/img]\n(Image credit: Mac)\n\n[b]The Operation Mooncrash War Paint Contest results are in![/b] After being rated based on the three criteria of Theme Adherence/Concept, Execution, and Personal Preference, the grand winners and runner-ups have been decided!\n\nThe winners and other awesome submissions have been put into the main [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3781205042]Operation Mooncrash Collection[/url]. Every entry for the war paint contest has been placed into the [url=https://steamcommunity.com/sharedfiles/filedetails/?id=3798614326]Entries Collection[/url]. The project is still accepting submissions, even war paints, if you still want to contribute.\n\nAlso, the [b]Map Assets Contest deadline has been extended to the [u]end of November[/u][/b] and has received a prize pool boost to [u][b]330 keys[/b][/u]! You can still participate by making posters, world textures, gameplay assets, environment assets, and detail props.\n\nTo participate in the Map Assets Contest, join their [url=https://discord.com/invite/6C4858e4JB]Discord Server[/url]!",
                "commentcount": 122,
                "tags": [
                    "mod_reviewed",
                    "ModAct_487176015_1791410077_0"
                ],
                "language": 0,
                "hidden": 0,
                "forum_topic_id": "594069369071422348",
                "event_gid": "714540659097207469",
                "voteupcount": 1307,
                "votedowncount": 89,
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
            "rtime32_last_modified": 1791569734,
            "news_post_gid": "0",
            "rtime_mod_reviewed": 1791410078,
            "featured_app_tagid": 0,
            "referenced_appids": [],
            "build_id": 0,
            "build_branch": "",
            "unlisted": 0,
            "rtime_created": 1791407971,
            "votes_up": 1307,
            "votes_down": 89,
            "comment_type": "ForumTopic",
            "gidfeature": "1636418037466371469",
            "gidfeature2": "594069369071422348"
        }
    ]
}
```