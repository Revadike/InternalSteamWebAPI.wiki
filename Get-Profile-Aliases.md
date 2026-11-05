# GET /profiles/:steamid/ajaxaliases/

Returns the previous persona names of a user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxaliases/`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The previous persona names of the user, most recent first |
> | `[].newname` | string | The persona name |
> | `[].timechanged` | string | The date and time the persona name was in use (formatted) |

## Example
```
GET https://steamcommunity.com/profiles/76561198042965266/ajaxaliases/
```
```json
[
    {
        "newname": "Revadike",
        "timechanged": "17 Dec, 2022 @ 7:19am"
    },
    {
        "newname": "76561198042965266",
        "timechanged": "17 Dec, 2022 @ 6:46am"
    },
    {
        "newname": "Lover of Kiss",
        "timechanged": "12 Sep, 2022 @ 3:22pm"
    },
    {
        "newname": "Revadíke",
        "timechanged": "9 Nov, 2020 @ 7:17pm"
    },
    {
        "newname": "Need smallblocker kills",
        "timechanged": "9 Nov, 2020 @ 12:12pm"
    },
    {
        "newname": "HELP, Need Small Blocker Kills",
        "timechanged": "9 Nov, 2020 @ 11:20am"
    },
    {
        "newname": "RevadᎥke",
        "timechanged": "18 Oct, 2019 @ 10:21am"
    },
    {
        "newname": "Revadỉke",
        "timechanged": "18 Oct, 2019 @ 8:12am"
    },
    {
        "newname": "Revad¡ke",
        "timechanged": "18 Oct, 2019 @ 8:10am"
    },
    {
        "newname": "Revad𝔦ke",
        "timechanged": "14 Oct, 2019 @ 11:26am"
    }
]
```
