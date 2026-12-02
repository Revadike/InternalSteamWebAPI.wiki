# GET /um/UserAccount/GetOptOutEmailOptions/

Calls the `UserAccount.GetOptOutEmailOptions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/GetOptOutEmailOptions/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CUserAccount_GetOptOutEmailOptions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message |
>
> **Message**: `CUserAccount_GetOptOutEmailOptions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `opt_out_token` | string | 1 | `TODO` |

## Response
> ### 200 OK
>
> **Message**: `CUserAccount_GetOptOutEmailOptions_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `email` | string | 1 | `TODO` |
> | `opt_out_all` | bool | 2 | `TODO` |
> | `opt_out_wishlist_sales` | bool | 3 | `TODO` |
> | `opt_out_seasonal_promo` | bool | 4 | `TODO` |
> | `opt_out_wishlist_releases` | bool | 5 | `TODO` |
> | `opt_out_greenlight_releases` | bool | 6 | `TODO` |
> | `opt_out_curator_connect` | bool | 7 | `TODO` |
> | `opt_out_creator_home_releases` | bool | 8 | `TODO` |
> | `opt_out_in_library_events` | bool | 9 | `TODO` |
> | `per_app_opt_outs` | array (object (`CPerAppEmailOptions`)) | 10 | A list of `CPerAppEmailOptions` objects |
> | `per_clan_opt_outs` | array (object (`CPerClanEmailOptions`)) | 11 | A list of `CPerClanEmailOptions` objects |
> | `opt_out_loyalty_awards_received` | bool | 12 | `TODO` |
> | `opt_out_partner_messages` | bool | 13 | `TODO` |
> | `opt_out_year_in_review` | bool | 14 | `TODO` |
> | `opt_out_wishlist_demo_releases` | bool | 15 | `TODO` |
> | `opt_out_creator_home_demo_releases` | bool | 16 | `TODO` |
> | `opt_out_next_fest_starts` | bool | 17 | `TODO` |
> | `opt_out_theme_sale_starts` | bool | 18 | `TODO` |
> | `opt_out_season_pass_ship` | bool | 19 | `TODO` |
> | `opt_out_roadmap_ship` | bool | 20 | `TODO` |
> | `is_self` | bool | 21 | `TODO` |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/UserAccount/GetOptOutEmailOptions/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "email": "r***e@outlook.com",
    "opt_out_all": false,
    "opt_out_wishlist_sales": true,
    "opt_out_seasonal_promo": true,
    "opt_out_wishlist_releases": true,
    "opt_out_greenlight_releases": true,
    "opt_out_curator_connect": true,
    "opt_out_creator_home_releases": true,
    "opt_out_in_library_events": true,
    "opt_out_loyalty_awards_received": false,
    "opt_out_partner_messages": true,
    "opt_out_year_in_review": false,
    "opt_out_wishlist_demo_releases": true,
    "opt_out_creator_home_demo_releases": true,
    "opt_out_next_fest_starts": true,
    "opt_out_theme_sale_starts": true,
    "opt_out_season_pass_ship": false,
    "opt_out_roadmap_ship": false,
    "is_self": true
}
```
