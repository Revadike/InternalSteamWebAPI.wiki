# POST /account/ajaxredeemwalletcode/

Redeems a Steam Wallet code.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/account/ajaxredeemwalletcode/`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `wallet_code` | string | Yes | The Steam Wallet gift code |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The [EResult](https://steamapi.xpaw.me/steam_api.proto?s=steamnetworkingsocketsclient&t=EResult) of the redemption; `21` without a session |
> | `detail` | number | The [EPurchaseResultDetail](https://steamapi.xpaw.me/steam_api.proto?s=steamnetworkingsocketsclient&t=EPurchaseResultDetail) of the redemption (`14` for an invalid code) |
> | `formattednewwalletbalance` | string | The formatted wallet balance after redeeming |
> | `amount` | number | The amount added to the wallet |

## Example
```
POST https://store.steampowered.com/account/ajaxredeemwalletcode/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", wallet_code: "XXXXX-XXXXX-XXXXX" }
```
`TODO`
