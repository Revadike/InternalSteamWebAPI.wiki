# GET /contenthub/ajaxcheckcontenthubsalepage

Checks whether a content hub sale page exists; the endpoint returns `success: 15` (access denied) unless the request is authorized.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxcheckcontenthubsalepage`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxcheckcontenthubsalepage
```
`TODO`
