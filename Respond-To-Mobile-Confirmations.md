# POST /mobileconf/multiajaxop

Allows or cancels multiple Steam Guard Mobile Authenticator confirmations at once.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/mobileconf/multiajaxop`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `op` | string | Yes | The operation (`allow` to allow, `cancel` to cancel) |
> | `cid[]` | string | Yes | The confirmation IDs (one per confirmation) |
> | `ck[]` | string | Yes | The confirmation keys (nonces), one per confirmation |
> | `p` | string | Yes | The device ID (`android:` followed by a hash of the SteamID) |
> | `a` | string | Yes | The 64-bit SteamID |
> | `k` | string | Yes | The confirmation key, an HMAC-SHA1 of the timestamp and tag using the account's `identity_secret` |
> | `t` | number | Yes | The Unix timestamp used to generate the key |
> | `m` | string | Yes | The platform (`android` or `react`) |
> | `tag` | string | Yes | The tag used to generate the key (`allow`/`accept` or `cancel`/`reject`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `message` | string | The error message. Only on failure. |

## Example
```
POST https://steamcommunity.com/mobileconf/multiajaxop { op: "allow", cid: ["0"], ck: ["test"], p: "android:test", a: "76561198786103331", k: "test", t: 1792148519, m: "react", tag: "allow" }
```
```json
{
    "success": false
}
```
