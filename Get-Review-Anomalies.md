# GET /ajaxmanagereviewanomalies/:appid/

Returns the review anomaly periods of an app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/ajaxmanagereviewanomalies/:appid/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `rgPeriods[]` | array | The review anomaly periods |
> | `rgPeriods[].strID` | string | The ID of the review anomaly period |
> | `rgPeriods[].nStartDate` | number | Unix timestamp of the start of the period |
> | `rgPeriods[].nEndDate` | number | Unix timestamp of the end of the period |
> | `rgPeriods[].eType` | number | The type of the period: `TODO` = Off-topic, `TODO` = Pending Internal Valve Review, `TODO` = Testing Only |
> | `rgPeriods[].strInternalComment` | string | The internal comment |
> | `rgPeriods[].strPersonaName` | string | The persona name of the account that created the period (not set for automatically created periods) |
> | `rgPeriods[].strProfileURL` | string | URL of the profile of the account that created the period |
> | `rgPeriods[].nRecommendationsUp` | number | Number of positive reviews during the period |
> | `rgPeriods[].nRecommendationsUpFromNonSteamPurchase` | number | Number of positive reviews during the period from non-Steam purchases |
> | `rgPeriods[].nRecommendationsDown` | number | Number of negative reviews during the period |
> | `rgPeriods[].nRecommendationsDownFromNonSteamPurchase` | number | Number of negative reviews during the period from non-Steam purchases |

## Example
```
GET https://store.steampowered.com/ajaxmanagereviewanomalies/440/?sessionid=a0b1c2d3e4f5g6h7i8j9klmn
```
`TODO`
