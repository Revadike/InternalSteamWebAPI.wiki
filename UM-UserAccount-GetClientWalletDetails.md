# POST /um/UserAccount/GetClientWalletDetails/

Calls the `UserAccount.GetClientWalletDetails` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/GetClientWalletDetails/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CUserAccount_GetClientWalletDetails_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message.
>
> **Message**: `CUserAccount_GetClientWalletDetails_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `include_balance_in_usd` | bool | 1 | `TODO` |
> | `wallet_region` | int32 | 2 | The wallet region |
> | `include_formatted_balance` | bool | 3 | Whether to include the formatted balance |

## Response
> ### 200 OK
>
> **Message**: `CUserAccount_GetWalletDetails_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `has_wallet` | bool | 1 | `TODO` |
> | `user_country_code` | string | 2 | `TODO` |
> | `wallet_country_code` | string | 3 | `TODO` |
> | `wallet_state` | string | 4 | `TODO` |
> | `balance` | int64 | 5 | `TODO` |
> | `delayed_balance` | int64 | 6 | `TODO` |
> | `currency_code` | int32 | 7 | The currency code (e.g. `USD`) |
> | `time_most_recent_txn` | uint32 | 8 | `TODO` |
> | `most_recent_txnid` | uint64 | 9 | `TODO` |
> | `balance_in_usd` | int64 | 10 | `TODO` |
> | `delayed_balance_in_usd` | int64 | 11 | `TODO` |
> | `has_wallet_in_other_regions` | bool | 12 | `TODO` |
> | `other_regions` | array (int32) | 13 | `TODO` |
> | `formatted_balance` | string | 14 | `TODO` |
> | `formatted_delayed_balance` | string | 15 | `TODO` |
> | `delayed_balance_available_min_time` | int32 | 16 | `TODO` |
> | `delayed_balance_available_max_time` | int32 | 17 | `TODO` |
> | `delayed_balance_newest_source` | int32 | 18 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
```http
POST https://store.steampowered.com/um/UserAccount/GetClientWalletDetails/
Content-Type: application/octet-stream

10 01 18 01
```
```json
{
    "wallet_region": 1,
    "include_formatted_balance": true
}
```
`X-eresult: 1`
```json
{
    "has_wallet": true,
    "user_country_code": "NL",
    "wallet_country_code": "NL",
    "wallet_state": "",
    "balance": "5125",
    "delayed_balance": "0",
    "currency_code": 3,
    "time_most_recent_txn": 1796197547,
    "most_recent_txnid": "102030046047",
    "has_wallet_in_other_regions": false,
    "formatted_balance": "51,25€",
    "formatted_delayed_balance": "0,00€"
}
```
