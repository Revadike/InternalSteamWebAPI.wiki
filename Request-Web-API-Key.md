# POST /dev/requestkey

Requests a Steam Web API key for a domain.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/dev/requestkey`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `domain` | string | Yes | The domain the key is requested for |
> | `request_id` | number | No | Always `0` |
> | `agreeToTerms` | string | Yes | Always `true` |

## Response
> ### 200 OK
> Returns an HTML page: the `Access Denied` page for an account that may not request a key, or an error page stating `No session ID` when `sessionid` is missing.

## Example
```
POST https://steamcommunity.com/dev/requestkey { domain: "example.com", request_id: 0, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", agreeToTerms: "true" }
```
`TODO`
