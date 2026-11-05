# POST /phone/remove_confirm_smscode_entry

Confirms the removal of the account's phone number with the SMS code.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/phone/remove_confirm_smscode_entry`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `smscode` | string | Yes | The SMS code sent to the phone number |
> | `bWasEdit` | string | No | Always empty |

## Response
> ### 200 OK
> Returns the phone number page as HTML, with the error in the `errortext` element when the code is rejected.

## Example
```
POST https://store.steampowered.com/phone/remove_confirm_smscode_entry { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", bWasEdit: "", smscode: "00000" }
```
`TODO`
