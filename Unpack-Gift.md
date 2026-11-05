# POST /gifts/:giftid/unpack

Adds the contents of a gift to the account.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gifts/:giftid/unpack`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:giftid` | string | The ID of the gift |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `bPrivately` | number | No | When `1`, the gift is unpacked privately |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1`) |
> | `error` | string | The EResult name when the gift could not be unpacked |
> | `gidgiftnew` | string | The ID of the gift |
> | `accepted` | boolean | Whether the gift was accepted |
>
> ### 404 Not Found
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
POST https://steamcommunity.com/gifts/1234567890/unpack { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", bPrivately: 0 }
```
`TODO`
