# POST /login/logout/

Ends the current Steam Community session and redirects to the community home page.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/login/logout/`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 302 Found
> Redirects to `https://steamcommunity.com` with an empty body.
> 
> Anonymous requests are redirected to the home page as well, without an error.

## Example
```
POST https://steamcommunity.com/login/logout/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
