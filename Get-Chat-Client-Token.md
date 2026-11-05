# GET /chat/clientjstoken

Returns the chat logon token and the identity of the current session.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/chat/clientjstoken`

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `logged_in` | boolean | Whether the session is logged in |
> | `steamid` | string | The 64-bit SteamID (empty when not logged in) |
> | `accountid` | number | The Steam account number (["W"-part in SteamID3](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID)) (0 when not logged in) |
> | `account_name` | string | The login name of the account (empty when not logged in) |
> | `token` | string | The chat authentication token (empty when not logged in) |

## Example
```
GET https://steamcommunity.com/chat/clientjstoken
```
```json
{
    "logged_in": false,
    "steamid": "",
    "accountid": 0,
    "account_name": "",
    "token": ""
}
```
