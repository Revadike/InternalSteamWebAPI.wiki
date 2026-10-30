# POST /account/saveuserreviewscorepreference

Saves the user's review score preference.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/account/saveuserreviewscorepreference`
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `preference` | number | Yes | The review score preference (`0` = unset, `1` = include all reviews, `2` = exclude review bombs) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/account/saveuserreviewscorepreference { preference: 1, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 1
}
```
