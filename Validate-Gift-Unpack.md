# POST /gifts/:giftid/validateunpack

Checks whether a gift can be added to the account.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gifts/:giftid/validateunpack`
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

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `message` | string | The message shown in the confirmation dialog |
> | `owned` | boolean | Whether the account already owns the gift's contents |
> | `gift_name` | string | The name of the gift |
>
> ### 404 Not Found
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
POST https://steamcommunity.com/gifts/1234567890/validateunpack { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
