# POST /phone/remove_confirm_sms

Requests the SMS code needed to remove the account's phone number.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/phone/remove_confirm_sms`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `bWasEdit` | string | No | Always empty |

## Response
> ### 200 OK
> Returns the phone number page as HTML. An account without a phone number receives the "Add a phone" page.

## Example
```
POST https://store.steampowered.com/phone/remove_confirm_sms { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", bWasEdit: "" }
```
`TODO`
