# POST /account/savelanguagepreferences

Saves the display languages of the store.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/account/savelanguagepreferences`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | No | The value of the `sessionid` cookie |
> | `primary_language` | string | No | The language the store is displayed in (e.g. `english`) |
> | `secondary_languages[]` | array | No | Additional languages to display store content in |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful; `1` in every observed response, including for an unknown language and without a session |

## Example
```
POST https://store.steampowered.com/account/savelanguagepreferences { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", primary_language: "english" }
```
```json
{
    "success": 1
}
```
