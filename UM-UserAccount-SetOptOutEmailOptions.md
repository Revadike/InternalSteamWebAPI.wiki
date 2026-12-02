# POST /um/UserAccount/SetOptOutEmailOptions/

Calls the `UserAccount.SetOptOutEmailOptions` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserAccount/SetOptOutEmailOptions/`
>
> **Headers**:
>
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Use `application/octet-stream` as value |
>
> **Body**: The serialized [`CUserAccount_SetOptOutEmailOptions_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_useraccount.proto) protobuf message.
>
> **Message**: `CUserAccount_SetOptOutEmailOptions_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `opt_out_token` | string | 1 | `TODO` |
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

## Response
> ### 200 OK
>
> **Message**: `CUserAccount_SetOptOutEmailOptions_Response`
>
> The `CUserAccount_SetOptOutEmailOptions_Response` message has no fields.
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `GET`.

## Example
`TODO`
