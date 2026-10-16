# GET /mobileconf/details/:confid

Returns the details of a Steam Guard Mobile Authenticator confirmation. (The older `/mobileconf/detailspage/:confid` path also works.)

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/mobileconf/details/:confid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:confid` | string | The confirmation ID |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `p` | string | Yes | The device ID (`android:` followed by a hash of the SteamID) |
> | `a` | string | Yes | The 64-bit SteamID |
> | `k` | string | Yes | The confirmation key, an HMAC-SHA1 of the timestamp and tag using the account's `identity_secret` |
> | `t` | number | Yes | The Unix timestamp used to generate the key |
> | `m` | string | Yes | The platform (`android` or `react`) |
> | `tag` | string | Yes | The tag used to generate the key (`details`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `html` | string | HTML of the confirmation details. Only on success. |
> | `message` | string | The error message. Only on failure. |

## Example
```
GET https://steamcommunity.com/mobileconf/details/0?p=android:test&a=76561198786103331&k=test&t=1792148519&m=react&tag=details
```
```json
{
    "success": false,
    "message": "There was a problem loading details for that confirmation. Please try refreshing the page or restarting the mobile app and then try again. (92)"
}
```
