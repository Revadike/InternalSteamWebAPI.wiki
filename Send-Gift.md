# POST /checkout/sendgiftsubmit/

Sends a Steam inventory gift to a recipient.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `checkout.steampowered.com`
>
> **Path**: `/checkout/sendgiftsubmit/`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `SessionID` | string | Yes | The value of the `sessionid` cookie |
> | `GiftGID` | string | Yes | The ID of the gift being sent |
> | `GifteeAccountID` | number | Yes | The Steam account number of the recipient |
> | `GifteeName` | string | Yes | The name of the recipient |
> | `GifteeEmail` | string | No | The email address of the recipient; empty when sending to a Steam account |
> | `GiftMessage` | string | No | The message attached to the gift |
> | `GiftSentiment` | string | No | The closing line of the gift message |
> | `GiftSignature` | string | No | The signature of the gift message |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The [EResult](https://steamapi.xpaw.me/steam_api.proto?s=steamnetworkingsocketsclient&t=EResult) of the request |

## Example
```
POST https://checkout.steampowered.com/checkout/sendgiftsubmit/ { GifteeAccountID: 82699538, GifteeEmail: "", GifteeName: "Revadike", GiftMessage: "Enjoy!", GiftSentiment: "Best regards", GiftSignature: "ՏteamKey.Trade", GiftGID: "1234567890", SessionID: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
