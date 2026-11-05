# POST /actions/AjaxGetReportProfileStep/

Returns one step of the profile report wizard that is served by `/actions/ReportProfile/:steamid`. The response holds the rendered heading and body of the step, plus the abuse type that the step will submit.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/AjaxGetReportProfileStep/`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `step` | number | Yes | The ID of the wizard step to render<br><ul><li>`1` = reason selection</li><li>`2` = posting inappropriate or offensive content</li><li>`4` = spamming, annoying or harassing</li><li>`8` = theft, scamming, fraud or other malicious activity</li><li>`12` = cheating in a game</li><li>`15` = inappropriate avatar picture</li><li>`16` = inappropriate profile name</li></ul>Unknown values render the reason selection step |
> | `steamid` | string | Yes | The 64-bit SteamID of the user being reported |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `strHeader` | string | The heading of the wizard step |
> | `strBody` | string | The HTML body of the wizard step |
> | `hide_back` | boolean | `true` when the step has no previous step to return to |
> | `abuse_type` | number | The numeric abuse type that the step submits to `/actions/ReportAbuse/`; `0` when the step does not select a reason |

> ### 403 Forbidden
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://steamcommunity.com/actions/AjaxGetReportProfileStep/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", step: 1, steamid: "76561197960287930" }
```
```json
{
    "success": 1,
    "strBody": "\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 15 )\">\n\t\t\tThey have an inappropriate avatar picture\t\t</div>\n\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 16 )\">\n\t\t\tThey have an inappropriate profile name\t\t</div>\n\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 2 )\">\n\t\t\tThey are posting inappropriate or offensive content\t\t</div>\n\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 4 )\">\n\t\t\tThey are spamming, annoying or harassing me\t\t</div>\n\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 8 )\">\n\t\t\tThey are involved in theft, scamming, fraud or other malicious activity\t\t</div>\n\t\t\t\t<div class=\"action_btn_ctn\" onclick=\"DoNextStep( 12 )\">\n\t\t\tThey are cheating in a game\t\t</div>\n\t\t",
    "strHeader": "Please tell us why you're reporting this person",
    "hide_back": true,
    "abuse_type": 0
}
```
