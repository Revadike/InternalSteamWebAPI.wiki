# Unified Messages (`/um/`)

Steam's first-party web frontends call Steam's Unified Messages service methods through `https://<host>/um/<Service>/<Method>/`. The `/um/` prefix refers to Steam's Unified Messages RPC layer (the `k_EMsgServiceMethod` protocol, also used by the Steam client and implemented by SteamKit2 as [`SteamUnifiedMessages`](https://github.com/SteamRE/SteamKit/blob/master/SteamKit2/SteamKit2/Steam/Handlers/SteamUnifiedMessages/SteamUnifiedMessages.cs)). This page documents the transport, the response framing, the access rules and the complete method index.

## Overview

| | |
|:---|:---|
| **Hosts** | `store.steampowered.com`, `steamcommunity.com`, `help.steampowered.com`, `checkout.steampowered.com` |
| **Path** | `/um/<Service>/<Method>/` |
| **Request** | `GET` with a Base64 message in `input_protobuf_encoded`, or `POST` with the raw message as body |
| **Response** | Raw protobuf message; result in the `X-eresult` and `X-error_message` headers |
| **Authentication** | The host's session cookie `steamLoginSecure` (no `sessionid`, no `webapi_token`, no WebAPI key) |
| **Encoding** | Protobuf request and response messages |
| **Schemas** | [SteamDatabase/Protobufs](https://github.com/SteamDatabase/Protobufs/tree/master/webui) `webui/service_*.proto` |
| **Rate limits** | No known gateway-specific limit; the store global limit of 300 requests per 5 minutes applies |

## Rate limits
> *No known rate limit*
>
> `store.steampowered.com` still has the global limit of 300 store requests per 5 minutes.

## Transport

### URL

The store client defines each call as `Service.Method#<version>` (for example `Player.GetOwnedGames#1`). The `<version>` suffix is **not** part of the URL; the gateway always addresses the current version:

```
https://store.steampowered.com/um/Player/GetOwnedGames/
```

The path works with and without the trailing slash. Unknown path forms (`/um/`, or a version in the path such as `/um/Player/GetOwnedGames/v1/`) answer `302` to the store home page. The same transport is served by the other first-party hosts (see [Hosts](#hosts)).

### `GET` (read-only methods)

Methods flagged `bConstMethod` are called with `GET` and the serialized request message as standard Base64 (URL-encoded) in the `input_protobuf_encoded` query parameter:

```
GET https://store.steampowered.com/um/StoreBrowse/GetItems/?input_protobuf_encoded=CgUI6NiKAQoFCN75wAEKBQjmp%2FkBEg0KB2VuZ2xpc2gaAk5MGgA%3D
```

A `GET` without `input_protobuf_encoded` answers `400`. An empty value is sent as an empty message, and an invalid Base64 value answers `200` with `X-eresult: 8`.

### `POST` (all other methods)

The serialized request message is the request body, with `Content-Type: application/octet-stream`:

```http
POST https://store.steampowered.com/um/Playtest/GetInviteOptions/
Content-Type: application/octet-stream

08 dc 85 b3 02
```

A `POST` to a `GET` method (and vice versa) answers `405`.

## Encoding a request

1. Compile the service protos (for example with `protoc` or `grpc_tools.protoc`) and instantiate the request message named on the endpoint page.
2. Serialize it.
3. `GET`: Base64-encode the bytes with the standard alphabet (`+`, `/`, `=`), then URL-encode the result.
   `POST`: send the bytes as-is.
4. Read `X-eresult` from the response headers before parsing the body.

Python example (`requests`, message classes generated from `service_player.proto`):

```python
import base64, urllib.parse, requests
from service_player_pb2 import CPlayer_GetOwnedGames_Request, CPlayer_GetOwnedGames_Response

msg = CPlayer_GetOwnedGames_Request(steamid=76561198042965266, include_appinfo=True)
url = ("https://store.steampowered.com/um/Player/GetOwnedGames/?input_protobuf_encoded="
       + urllib.parse.quote(base64.b64encode(msg.SerializeToString()).decode()))
res = requests.get(url, cookies={"steamLoginSecure": cookie})
assert res.headers["X-eresult"] == "1", res.headers.get("X-error_message")
print(CPlayer_GetOwnedGames_Response.FromString(res.content))
```

Decoding a response body without writing code:

```
python -m grpc_tools.protoc -Iwebui --decode=CPlayer_GetOwnedGames_Response webui/service_player.proto < body.bin
```

`protoc --decode` prints the text format; converting that message to JSON with a library (for example `google.protobuf.json_format`) gives the same shape as the examples on the endpoint pages.

## Response

The response body is the serialized response message (`Content-Type: application/octet-stream`). The call result is carried in response headers:

| **Header** | **Description** |
|:---|:---|
| `X-eresult` | The [EResult](https://github.com/DoctorMcKay/node-steamcommunity/blob/master/resources/EResult.js) of the call; `1` means OK |
| `X-error_message` | `eresult <n>` for generic failures, or a message such as `Token is required but was not set.` |

The HTTP status only reports whether the gateway accepted the call; a `200` response can still be a failure. Observed `X-eresult` values:

| **EResult** | **Name** | **Seen on** |
|:---|:---|:---|
| `1` | `OK` | Successful calls |
| `2` | `Fail` | Empty or invalid request parameters; `Player.GetOwnedGames` with `steamid` sent as `fixed64` |
| `5` | `InvalidPassword` | `Authentication.BeginAuthSessionViaCredentials` with an empty body |
| `8` | `InvalidParam` | Missing/invalid parameters, and `Token is required but was not set.` for account-bound methods without a session |
| `15` | `AccessDenied` | `SteamAwards.Nominate` |
| `24` | `Expired` | `FamilyGroups.SetFamilyCooldownOverrides`, `ForceAcceptInvite`, `GetInviteCheckResults` |
| `29` | `DuplicateRequest` | `AccountPrivateApps.ToggleAppPrivacy` |
| `42` | `NoMatch` | `Wishlist.RemoveFromWishlist` |

## Status codes

| **Status** | **When** |
|:---|:---|
| `200` | The method was executed; check `X-eresult` |
| `302` | Unknown path form (`/um/`, or a version in the path); redirects to the store home page |
| `400` | `GET` without the `input_protobuf_encoded` parameter |
| `401` | `Origin` header is unknown, unencrypted (`http://...`), `null`, or a first-party host the target does not allow (`checkout.steampowered.com` on store) |
| `403` | `Origin` header is a first-party host the target explicitly rejects (`steamcommunity.com` or `help.steampowered.com` on store) |
| `404` | The method is not exposed on this host |
| `405` | The method is called with the HTTP verb it is not registered for |

## Origin check

The gateway validates the `Origin` request header (a same-origin browser request sends it automatically):

| **`Origin`** | **Result** |
|:---|:---|
| `https://store.steampowered.com` (also with `:443`) | `200` |
| none | `200` |
| `https://steamcommunity.com`, `https://help.steampowered.com`, `https://partner.steamgames.com` | `403` |
| `checkout.steampowered.com`, `http://store.steampowered.com`, `null`, unknown origins | `401` |

The check is per host: `steamcommunity.com` accepts `Origin: https://steamcommunity.com` and answers `403` for `Origin: https://store.steampowered.com`.

No `Access-Control-Allow-Origin` header is returned, so cross-origin browser calls cannot use the gateway.

## Hosts

The gateway is served by every first-party web host, each exposing only the methods flagged for it:

| **Host** | **Session audience** | **Verified with** |
|:---|:---|:---|
| `store.steampowered.com` | `web:store` | Every method in the index was probed on this host |
| `steamcommunity.com` | `web:community` | `Community.GetCommentThread` (`405` on `GET`), `Community.GetApps`, `StoreQuery.Query` |
| `help.steampowered.com` | `web:help` | `Community.GetApps`, `Player.GetOwnedGames` (`Token is required but was not set.`) |
| `checkout.steampowered.com` | `web:store` | `Player.GetPlayerLinkDetails` (`Token is required but was not set.`) |

A method that answers `404` on the store can still be live on another host, and the reverse. Some methods flagged for browsers are not exposed on any host (client-only services).

## Authentication

- The gateway uses the host's session cookie `steamLoginSecure` (`web:store`, `web:community`, `web:help`). It has no `sessionid` parameter, no `webapi_token` and no WebAPI key.
- Anonymous calls to account-bound methods answer `200` with `X-eresult: 8` and `X-error_message: Token is required but was not set.`
- Some methods work anonymously and return public data (for example `StoreBrowse.GetItems` and `Wishlist.GetWishlistItemCount`).
- The store pages no longer embed a `webapi_token`; the store frontend uses this gateway instead, so tooling that relied on `webapi_token` has to call `/um/` (same-origin) or the public Web API with a key.

### Session refresh

When a call answers `401`, the store transport refreshes the login cookie and retries once:

1. `POST https://store.steampowered.com/login/jwt/ajaxrefresh` with the form field `redir` (the current page URL).
2. If the response is `{"success": true, "login_url": ...}`, post all string fields of that JSON object to `login_url`.
3. Retry the original call.

## JSON

The gateway itself is protobuf-only (`input_protobuf_encoded` or a raw body). JSON remains available on the separate `https://api.steampowered.com/<IInterface>/<Method>/v1/?input_json=...` route, which requires a WebAPI key.

## Method exposure

A method is exposed on a host only when its `rgBrowserAPISites` service option contains `all` or that host. Every other method answers `404`, even though the same code ships in the frontend bundles (a partner-only method ships in the store bundle but is not callable there).

The service definitions carry four relevant options, visible as comments in the `.proto` dumps and as object properties in the store's JavaScript:

| **Option** | **Meaning** |
|:---|:---|
| `bConstMethod` | The method is read-only and is called with `GET`; otherwise `POST` |
| `ePrivilege` | Numeric privilege level the backend requires for the method |
| `eWebAPIKeyRequirement` | Whether the legacy Web API needs a key for the method (`1` = key required, `2` = key accepted) |
| `rgBrowserAPISites` | The sites allowed to call the method from a browser: `all`, `store`, `community`, `partner`, `support`, `help`, `checkout` |

The `webui` protobuf dumps define 1394 RPCs across 159 services; this wiki lists the **319** distinct methods the store bundles call, across 36 services. On `store.steampowered.com`, **151** are exposed and **168** answer `404`; the index below marks store exposure, which is not the same as exposure on community/help/checkout.

## Wire types

A field must be sent with the wire type declared in the schema:

| **Proto type** | **Wire type** |
|:---|:---|
| `uint32`, `uint64`, `int32`, `int64`, `bool`, enum | varint |
| `fixed64`, `double` | 8 bytes, little-endian |
| `fixed32`, `float` | 4 bytes, little-endian |
| `string`, `bytes`, nested message | length-delimited |

Sending a `uint64` value as `fixed64` makes the call fail with `X-eresult: 2`; a mismatched field can also be silently left unset. Steam IDs in the web UI protos are usually `uint64` (varint), but `Wishlist` requests use `fixed64`.

## Schema sources

| **Source** | **Contents** |
|:---|:---|
| [SteamDatabase/Protobufs `webui/`](https://github.com/SteamDatabase/Protobufs/tree/master/webui) | `service_*.proto` with every service, RPC, request/response message, field number and the per-RPC option comments |
| `https://cdn.fastly.steamstatic.com/store/ssr/CXVNai9w.js` | The browser transport (`SendMsgAndAwaitResponse`, `Send`, `CreateBrowserAPIURL`) |
| `https://cdn.fastly.steamstatic.com/store/ssr/<chunk>.js` | The generated service clients with concrete `rgBrowserAPISites` lists and every call site |
| SteamTracking | Does not track `/um/` URLs yet (`API/JavascriptUrls.txt` has no entry) |

## Relationship to SteamKit2

`/um/` speaks the same Unified Messages protocol as the Steam client: the transport hardcodes `k_EMsgServiceMethod` (146), `k_EMsgServiceMethodResponse` (147) and `k_EMsgServiceMethodCallFromClientNonAuthed` (9804), and addresses RPCs as `Service.Method#<version>`. [SteamKit2](https://github.com/SteamRE/SteamKit) implements that layer as [`SteamUnifiedMessages`](https://github.com/SteamRE/SteamKit/blob/master/SteamKit2/SteamKit2/Steam/Handlers/SteamUnifiedMessages/SteamUnifiedMessages.cs) over the client connection (SteamID + access token), while this gateway carries it over HTTP with a web session cookie.

Method coverage compared with the client protos SteamKit2 generates from (`steam/steammessages_*.steamclient.proto`):

| | Count |
|:---|:---|
| Methods documented here | 319 |
| Also in the client/SteamKit2 service set | 227 |
| Web-only (no SteamKit2 counterpart) | 92 |
| Client/SteamKit2 methods not called by the store bundles | 662 |

The 92 web-only methods belong to services the client protos do not define (`Wishlist`, `AccountCart`, `ShoppingCart`, `StoreQuery`, `Playtest`, `StoreCatalog`, `SteamAwards`, ...), so this wiki is their only description. For the 227 shared methods, the endpoint pages document the web transport delta — HTTP verb, request encoding, response headers, per-host exposure and session auth — which SteamKit2 does not cover.

The `webui` protos are dumped from minified JavaScript, so they can miss fields; the client protos are the more complete schema reference for shared messages.

## Example

```
GET https://store.steampowered.com/um/StoreBrowse/GetItems/?input_protobuf_encoded=CgUI6NiKAQoFCN75wAEKBQjmp%2FkBEg0KB2VuZ2xpc2gaAk5MGgA%3D
```
```json
{
    "ids": [
        {
            "appid": 2272360
        },
        {
            "appid": 3161310
        },
        {
            "appid": 4084710
        }
    ],
    "context": {
        "language": "english",
        "country_code": "NL"
    },
    "data_request": {}
}
```
`X-eresult: 1`
```json
{
    "store_items": [
        {
            "item_type": 0,
            "id": 2272360,
            "success": 1,
            "visible": true,
            "name": "Warhammer 40,000: Dawn of War IV",
            "store_url_path": "app/2272360/Warhammer_40000_Dawn_of_War_IV",
            "store_url_slug": "Warhammer_40000_Dawn_of_War_IV",
            "appid": 2272360,
            "type": 0,
            "is_coming_soon": true,
            "best_purchase_option": {
                "packageid": 815160,
                "purchase_option_name": "Warhammer 40,000: Dawn of War IV",
                "final_price_in_cents": "5399",
                "original_price_in_cents": "5999",
                "formatted_final_price": "53,99€",
                "formatted_original_price": "59,99€",
                "discount_pct": 10
            }
        }
    ]
}
```

## Endpoint index

`([*](#authentication))` marks methods that require an account; `(404 on store)` marks methods that `store.steampowered.com` answers with `404` (they may still be exposed on another host).

### AccountCart (6/7 exposed)

 * GET [/um/AccountCart/GetCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-GetCart) ([*](#authentication))
 * POST [/um/AccountCart/AddItemsToCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-AddItemsToCart) ([*](#authentication))
 * POST [/um/AccountCart/DeleteCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-DeleteCart) ([*](#authentication))
 * POST [/um/AccountCart/GetRelevantCoupons/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-GetRelevantCoupons) ([*](#authentication))
 * POST [/um/AccountCart/MergeShoppingCartContents/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-MergeShoppingCartContents) (404 on store)
 * POST [/um/AccountCart/ModifyLineItem/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-ModifyLineItem) ([*](#authentication))
 * POST [/um/AccountCart/RemoveItemFromCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountCart-RemoveItemFromCart) ([*](#authentication))

### AccountPrivacy (1/1 exposed)

 * GET [/um/AccountPrivacy/GetCookiePreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountPrivacy-GetCookiePreferences) ([*](#authentication))

### AccountPrivateApps (2/2 exposed)

 * GET [/um/AccountPrivateApps/GetPrivateAppList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountPrivateApps-GetPrivateAppList) ([*](#authentication))
 * POST [/um/AccountPrivateApps/ToggleAppPrivacy/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AccountPrivateApps-ToggleAppPrivacy) ([*](#authentication))

### Authentication (5/14 exposed)

 * GET [/um/Authentication/GetAuthSessionsForAccount/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-GetAuthSessionsForAccount) (404 on store)
 * GET [/um/Authentication/GetPasswordRSAPublicKey/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-GetPasswordRSAPublicKey)
 * POST [/um/Authentication/BeginAuthSessionViaCredentials/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-BeginAuthSessionViaCredentials)
 * POST [/um/Authentication/BeginAuthSessionViaQR/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-BeginAuthSessionViaQR)
 * POST [/um/Authentication/EnumerateTokens/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-EnumerateTokens) (404 on store)
 * POST [/um/Authentication/GenerateAccessTokenForApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-GenerateAccessTokenForApp) (404 on store)
 * POST [/um/Authentication/GetAuthSessionInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-GetAuthSessionInfo) (404 on store)
 * POST [/um/Authentication/GetAuthSessionRiskInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-GetAuthSessionRiskInfo) (404 on store)
 * POST [/um/Authentication/NotifyRiskQuizResults/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-NotifyRiskQuizResults) (404 on store)
 * POST [/um/Authentication/PollAuthSessionStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-PollAuthSessionStatus)
 * POST [/um/Authentication/RevokeRefreshToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-RevokeRefreshToken) (404 on store)
 * POST [/um/Authentication/RevokeToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-RevokeToken) (404 on store)
 * POST [/um/Authentication/UpdateAuthSessionWithMobileConfirmation/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-UpdateAuthSessionWithMobileConfirmation) (404 on store)
 * POST [/um/Authentication/UpdateAuthSessionWithSteamGuardCode/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Authentication-UpdateAuthSessionWithSteamGuardCode)

### AuthenticationSupport (0/5 exposed)

 * GET [/um/AuthenticationSupport/GetTokenHistory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AuthenticationSupport-GetTokenHistory) (404 on store)
 * GET [/um/AuthenticationSupport/QueryRefreshTokenByID/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AuthenticationSupport-QueryRefreshTokenByID) (404 on store)
 * GET [/um/AuthenticationSupport/QueryRefreshTokensByAccount/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AuthenticationSupport-QueryRefreshTokensByAccount) (404 on store)
 * POST [/um/AuthenticationSupport/MarkTokenCompromised/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AuthenticationSupport-MarkTokenCompromised) (404 on store)
 * POST [/um/AuthenticationSupport/RevokeToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-AuthenticationSupport-RevokeToken) (404 on store)

### Billing (1/1 exposed)

 * GET [/um/Billing/GetRecurringSubscriptionsCount/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Billing-GetRecurringSubscriptionsCount) ([*](#authentication))

### Checkout (3/3 exposed)

 * GET [/um/Checkout/GetFriendOwnershipForGifting/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Checkout-GetFriendOwnershipForGifting) ([*](#authentication))
 * GET [/um/Checkout/ValidateCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Checkout-ValidateCart)
 * POST [/um/Checkout/AddFreeLicense/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Checkout-AddFreeLicense) ([*](#authentication))

### Clan (3/5 exposed)

 * GET [/um/Clan/GetAdjacentPartnerEvents/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Clan-GetAdjacentPartnerEvents)
 * GET [/um/Clan/GetDraftAndRecentPartnerEventSnippet/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Clan-GetDraftAndRecentPartnerEventSnippet) (404 on store)
 * GET [/um/Clan/GetPartnerEventsByBuildIDRange/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Clan-GetPartnerEventsByBuildIDRange)
 * POST [/um/Clan/GetPartnerEventSummaries/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Clan-GetPartnerEventSummaries)
 * POST [/um/Clan/RespondToClanInvite/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Clan-RespondToClanInvite) (404 on store)

### ClientComm (7/9 exposed)

 * GET [/um/ClientComm/GetAllClientLogonInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-GetAllClientLogonInfo) ([*](#authentication))
 * GET [/um/ClientComm/GetClientAppList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-GetClientAppList) ([*](#authentication))
 * GET [/um/ClientComm/GetClientInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-GetClientInfo) (404 on store)
 * GET [/um/ClientComm/GetClientLogonInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-GetClientLogonInfo) (404 on store)
 * POST [/um/ClientComm/EnableOrDisableDownloads/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-EnableOrDisableDownloads) ([*](#authentication))
 * POST [/um/ClientComm/InstallClientApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-InstallClientApp) ([*](#authentication))
 * POST [/um/ClientComm/LaunchClientApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-LaunchClientApp) ([*](#authentication))
 * POST [/um/ClientComm/SetClientAppUpdateState/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-SetClientAppUpdateState) ([*](#authentication))
 * POST [/um/ClientComm/UninstallClientApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientComm-UninstallClientApp) ([*](#authentication))

### ClientMetrics (2/17 exposed)

 * POST [/um/ClientMetrics/ClientAppInterfaceStatsReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientAppInterfaceStatsReport) (404 on store)
 * POST [/um/ClientMetrics/ClientBootstrapReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientBootstrapReport) (404 on store)
 * POST [/um/ClientMetrics/ClientCloudAppSyncStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientCloudAppSyncStats) (404 on store)
 * POST [/um/ClientMetrics/ClientContentValidationReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientContentValidationReport) (404 on store)
 * POST [/um/ClientMetrics/ClientDownloadRatesReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientDownloadRatesReport) (404 on store)
 * POST [/um/ClientMetrics/ClientDownloadResponseCodeCounts/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientDownloadResponseCodeCounts) (404 on store)
 * POST [/um/ClientMetrics/ClientIPv6ConnectivityReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ClientIPv6ConnectivityReport) (404 on store)
 * POST [/um/ClientMetrics/ReportAccessibilitySettings/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportAccessibilitySettings) (404 on store)
 * POST [/um/ClientMetrics/ReportClientArgs/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportClientArgs) (404 on store)
 * POST [/um/ClientMetrics/ReportClientError/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportClientError)
 * POST [/um/ClientMetrics/ReportClipRange/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportClipRange) (404 on store)
 * POST [/um/ClientMetrics/ReportClipShare/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportClipShare) (404 on store)
 * POST [/um/ClientMetrics/ReportEndGameRecording/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportEndGameRecording) (404 on store)
 * POST [/um/ClientMetrics/ReportGamePerformance/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportGamePerformance) (404 on store)
 * POST [/um/ClientMetrics/ReportLinuxStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportLinuxStats) (404 on store)
 * POST [/um/ClientMetrics/ReportReactUsage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-ReportReactUsage)
 * POST [/um/ClientMetrics/SteamPipeWorkStatsReport/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ClientMetrics-SteamPipeWorkStatsReport) (404 on store)

### CloudGaming (0/1 exposed)

 * GET [/um/CloudGaming/GetTimeRemaining/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-CloudGaming-GetTimeRemaining) (404 on store)

### CommentModeration (0/1 exposed)

 * POST [/um/CommentModeration/UpdateCommentReportState/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-CommentModeration-UpdateCommentReportState) (404 on store)

### Community (5/29 exposed)

 * GET [/um/Community/GetAppRichPresenceLocalization/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetAppRichPresenceLocalization)
 * GET [/um/Community/GetApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetApps)
 * GET [/um/Community/GetBestEventsForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetBestEventsForUser) (404 on store)
 * GET [/um/Community/GetClanCrowdInMetadata/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetClanCrowdInMetadata) (404 on store)
 * GET [/um/Community/GetClanEventCrowdInMetadata/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetClanEventCrowdInMetadata) (404 on store)
 * GET [/um/Community/GetClanLocGroupImages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetClanLocGroupImages) (404 on store)
 * GET [/um/Community/GetClanMetadata/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetClanMetadata) (404 on store)
 * GET [/um/Community/GetComment/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetComment) (404 on store)
 * GET [/um/Community/GetUserPartnerEventNews/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetUserPartnerEventNews) (404 on store)
 * GET [/um/Community/GetUserPartnerEventViewStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetUserPartnerEventViewStatus) (404 on store)
 * GET [/um/Community/VerifyClanMembership/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-VerifyClanMembership) (404 on store)
 * POST [/um/Community/ClearSinglePartnerEventsAppPriority/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-ClearSinglePartnerEventsAppPriority) (404 on store)
 * POST [/um/Community/ClearUserPartnerEventsAppPriorities/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-ClearUserPartnerEventsAppPriorities) (404 on store)
 * POST [/um/Community/DeleteCommentFromThread/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-DeleteCommentFromThread) (404 on store)
 * POST [/um/Community/FetchTranslationFromCrowdIn/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-FetchTranslationFromCrowdIn) (404 on store)
 * POST [/um/Community/GetAvatarHistory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetAvatarHistory) (404 on store)
 * POST [/um/Community/GetClanAnnouncementVoteForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetClanAnnouncementVoteForUser) ([*](#authentication))
 * POST [/um/Community/GetCommentThread/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetCommentThread) (404 on store)
 * POST [/um/Community/GetCommentThreadRatings/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetCommentThreadRatings) (404 on store)
 * POST [/um/Community/GetUserPartnerEventsAppPriorities/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-GetUserPartnerEventsAppPriorities) (404 on store)
 * POST [/um/Community/HideAndReportComment/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-HideAndReportComment) (404 on store)
 * POST [/um/Community/MarkPartnerEventsForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-MarkPartnerEventsForUser) ([*](#authentication))
 * POST [/um/Community/PartnerEventsShowLessForApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-PartnerEventsShowLessForApp) (404 on store)
 * POST [/um/Community/PartnerEventsShowMoreForApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-PartnerEventsShowMoreForApp) (404 on store)
 * POST [/um/Community/PostCommentToThread/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-PostCommentToThread) (404 on store)
 * POST [/um/Community/RateClanAnnouncement/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-RateClanAnnouncement) ([*](#authentication))
 * POST [/um/Community/RateCommentThread/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-RateCommentThread) (404 on store)
 * POST [/um/Community/SanctionComment/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-SanctionComment) (404 on store)
 * POST [/um/Community/SetRecommendationBotReviewStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Community-SetRecommendationBotReviewStatus) (404 on store)

### EmbeddedClient (0/1 exposed)

 * POST [/um/EmbeddedClient/AuthorizeCurrentDevice/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-EmbeddedClient-AuthorizeCurrentDevice) (404 on store)

### FamilyGroups (23/27 exposed)

 * GET [/um/FamilyGroups/GetChangeLog/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetChangeLog) ([*](#authentication))
 * GET [/um/FamilyGroups/GetFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetFamilyGroup) ([*](#authentication))
 * GET [/um/FamilyGroups/GetFamilyGroupForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetFamilyGroupForUser) ([*](#authentication))
 * GET [/um/FamilyGroups/GetInviteCheckResults/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetInviteCheckResults) ([*](#authentication))
 * GET [/um/FamilyGroups/GetPreferredLenders/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetPreferredLenders) (404 on store)
 * GET [/um/FamilyGroups/GetPurchaseRequests/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetPurchaseRequests) ([*](#authentication))
 * GET [/um/FamilyGroups/GetSharedLibraryApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetSharedLibraryApps) ([*](#authentication))
 * GET [/um/FamilyGroups/GetUsersSharingDevice/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetUsersSharingDevice) ([*](#authentication))
 * POST [/um/FamilyGroups/CancelFamilyGroupInvite/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-CancelFamilyGroupInvite) ([*](#authentication))
 * POST [/um/FamilyGroups/ClearCooldownSkip/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ClearCooldownSkip) (404 on store)
 * POST [/um/FamilyGroups/ConfirmInviteToFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ConfirmInviteToFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/ConfirmJoinFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ConfirmJoinFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/CreateFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-CreateFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/DeleteFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-DeleteFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/ForceAcceptInvite/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ForceAcceptInvite) ([*](#authentication))
 * POST [/um/FamilyGroups/GetPlaytimeSummary/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-GetPlaytimeSummary) ([*](#authentication))
 * POST [/um/FamilyGroups/InviteToFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-InviteToFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/JoinFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-JoinFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/ModifyFamilyGroupDetails/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ModifyFamilyGroupDetails) ([*](#authentication))
 * POST [/um/FamilyGroups/RemoveFromFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-RemoveFromFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/RequestPurchase/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-RequestPurchase) ([*](#authentication))
 * POST [/um/FamilyGroups/ResendInvitationToFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-ResendInvitationToFamilyGroup) ([*](#authentication))
 * POST [/um/FamilyGroups/RespondToRequestedPurchase/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-RespondToRequestedPurchase) ([*](#authentication))
 * POST [/um/FamilyGroups/RollbackFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-RollbackFamilyGroup) (404 on store)
 * POST [/um/FamilyGroups/SetFamilyCooldownOverrides/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-SetFamilyCooldownOverrides) ([*](#authentication))
 * POST [/um/FamilyGroups/SetPreferredLender/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-SetPreferredLender) (404 on store)
 * POST [/um/FamilyGroups/UndeleteFamilyGroup/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FamilyGroups-UndeleteFamilyGroup) ([*](#authentication))

### FriendsList (2/4 exposed)

 * GET [/um/FriendsList/GetCategories/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FriendsList-GetCategories) (404 on store)
 * GET [/um/FriendsList/GetFavorites/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FriendsList-GetFavorites) ([*](#authentication))
 * GET [/um/FriendsList/GetFriendsList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FriendsList-GetFriendsList) ([*](#authentication))
 * POST [/um/FriendsList/SetFavorites/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-FriendsList-SetFavorites) (404 on store)

### GamePerformanceStats (1/1 exposed)

 * GET [/um/GamePerformanceStats/GetGameFrameRateStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-GamePerformanceStats-GetGameFrameRateStats)

### MarketingMessages (5/22 exposed)

 * GET [/um/MarketingMessages/DoesUserHavePendingMarketingMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-DoesUserHavePendingMarketingMessages) (404 on store)
 * GET [/um/MarketingMessages/GetActiveMarketingMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetActiveMarketingMessages) (404 on store)
 * GET [/um/MarketingMessages/GetDisplayMarketingMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetDisplayMarketingMessage)
 * GET [/um/MarketingMessages/GetDisplayMarketingMessageAdmin/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetDisplayMarketingMessageAdmin) (404 on store)
 * GET [/um/MarketingMessages/GetDisplayMarketingMessageForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetDisplayMarketingMessageForUser) ([*](#authentication))
 * GET [/um/MarketingMessages/GetMarketingMessagesForPartner/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessagesForPartner) (404 on store)
 * GET [/um/MarketingMessages/GetMarketingMessagesForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessagesForUser) ([*](#authentication))
 * GET [/um/MarketingMessages/GetPartnerMessagePreview/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetPartnerMessagePreview) (404 on store)
 * GET [/um/MarketingMessages/GetPartnerReadyToPublishMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetPartnerReadyToPublishMessages) (404 on store)
 * GET [/um/MarketingMessages/GetPastMarketingMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetPastMarketingMessages) (404 on store)
 * GET [/um/MarketingMessages/PublishPartnerMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-PublishPartnerMessage) (404 on store)
 * POST [/um/MarketingMessages/CreateMarketingMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-CreateMarketingMessage) (404 on store)
 * POST [/um/MarketingMessages/DeleteMarketingMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-DeleteMarketingMessage) (404 on store)
 * POST [/um/MarketingMessages/FindMarketingMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-FindMarketingMessages) (404 on store)
 * POST [/um/MarketingMessages/GetMarketingMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessage) (404 on store)
 * POST [/um/MarketingMessages/GetMarketingMessageClickedStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessageClickedStats) (404 on store)
 * POST [/um/MarketingMessages/GetMarketingMessageViewerStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessageViewerStats) (404 on store)
 * POST [/um/MarketingMessages/GetMarketingMessagesForApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessagesForApps) (404 on store)
 * POST [/um/MarketingMessages/GetMarketingMessagesViewerRangeStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-GetMarketingMessagesViewerRangeStats) (404 on store)
 * POST [/um/MarketingMessages/MarkMessageClicked/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-MarkMessageClicked)
 * POST [/um/MarketingMessages/MarkMessageSeen/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-MarkMessageSeen)
 * POST [/um/MarketingMessages/UpdateMarketingMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-MarketingMessages-UpdateMarketingMessage) (404 on store)

### PartnerStoreBrowse (1/2 exposed)

 * GET [/um/PartnerStoreBrowse/GetCountryRestrictions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-PartnerStoreBrowse-GetCountryRestrictions) (404 on store)
 * GET [/um/PartnerStoreBrowse/GetItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-PartnerStoreBrowse-GetItems) ([*](#authentication))

### Player (21/58 exposed)

 * GET [/um/Player/ClientGetLastPlayedTimes/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-ClientGetLastPlayedTimes)
 * GET [/um/Player/GetAnimatedAvatar/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetAnimatedAvatar) (404 on store)
 * GET [/um/Player/GetAvatarFrame/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetAvatarFrame) (404 on store)
 * GET [/um/Player/GetCommunityBadgeProgress/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetCommunityBadgeProgress) ([*](#authentication))
 * GET [/um/Player/GetEmoticonList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetEmoticonList) (404 on store)
 * GET [/um/Player/GetFavoriteBadge/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetFavoriteBadge) (404 on store)
 * GET [/um/Player/GetFriendsGameplayInfo/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetFriendsGameplayInfo) ([*](#authentication))
 * GET [/um/Player/GetGameAchievements/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetGameAchievements)
 * GET [/um/Player/GetGameBadgeLevels/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetGameBadgeLevels) (404 on store)
 * GET [/um/Player/GetGamesWithAchievementProgress/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetGamesWithAchievementProgress) (404 on store)
 * GET [/um/Player/GetGlobalAchievementPercentages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetGlobalAchievementPercentages)
 * GET [/um/Player/GetMiniProfileBackground/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetMiniProfileBackground) (404 on store)
 * GET [/um/Player/GetMiniprofileData/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetMiniprofileData) (404 on store)
 * GET [/um/Player/GetMutualFriendsForIncomingInvites/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetMutualFriendsForIncomingInvites) (404 on store)
 * GET [/um/Player/GetNewSteamAnnouncementState/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetNewSteamAnnouncementState) (404 on store)
 * GET [/um/Player/GetNicknameList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetNicknameList) ([*](#authentication))
 * GET [/um/Player/GetOwnedGames/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetOwnedGames) ([*](#authentication))
 * GET [/um/Player/GetPerFriendPreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPerFriendPreferences) (404 on store)
 * GET [/um/Player/GetPlayNext/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPlayNext) (404 on store)
 * GET [/um/Player/GetPlayerLinkDetails/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPlayerLinkDetails) ([*](#authentication))
 * GET [/um/Player/GetPostedStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPostedStatus) (404 on store)
 * GET [/um/Player/GetProfileBackground/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetProfileBackground) (404 on store)
 * GET [/um/Player/GetProfileCustomization/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetProfileCustomization) (404 on store)
 * GET [/um/Player/GetProfileItemsEquipped/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetProfileItemsEquipped)
 * GET [/um/Player/GetProfileItemsOwned/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetProfileItemsOwned) (404 on store)
 * GET [/um/Player/GetProfileThemesAvailable/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetProfileThemesAvailable) (404 on store)
 * GET [/um/Player/GetPurchasedAndUpgradedProfileCustomizations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPurchasedAndUpgradedProfileCustomizations)
 * GET [/um/Player/GetPurchasedProfileCustomizations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPurchasedProfileCustomizations) (404 on store)
 * GET [/um/Player/GetRecentPlaytimeSessionsForChild/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetRecentPlaytimeSessionsForChild) ([*](#authentication))
 * GET [/um/Player/GetSteamDeckKeyboardSkin/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetSteamDeckKeyboardSkin) (404 on store)
 * GET [/um/Player/GetTimeSSAAccepted/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetTimeSSAAccepted) (404 on store)
 * GET [/um/Player/GetTopAchievementsForGames/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetTopAchievementsForGames) (404 on store)
 * GET [/um/Player/GetUserAchievements/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetUserAchievements)
 * GET [/um/Player/GetUserStats/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetUserStats) (404 on store)
 * POST [/um/Player/AcceptSSA/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-AcceptSSA) (404 on store)
 * POST [/um/Player/AddFriend/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-AddFriend) (404 on store)
 * POST [/um/Player/DeletePostedStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-DeletePostedStatus) (404 on store)
 * POST [/um/Player/GetAchievementsProgress/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetAchievementsProgress) ([*](#authentication))
 * POST [/um/Player/GetCommunityPreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetCommunityPreferences) ([*](#authentication))
 * POST [/um/Player/GetDurationControl/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetDurationControl) (404 on store)
 * POST [/um/Player/GetPrivacySettings/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetPrivacySettings) (404 on store)
 * POST [/um/Player/GetTextFilterWords/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-GetTextFilterWords) ([*](#authentication))
 * POST [/um/Player/IgnoreFriend/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-IgnoreFriend) (404 on store)
 * POST [/um/Player/PostStatusToFriends/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-PostStatusToFriends) ([*](#authentication))
 * POST [/um/Player/RecordDisconnectedPlaytime/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-RecordDisconnectedPlaytime) (404 on store)
 * POST [/um/Player/RemoveFriend/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-RemoveFriend) (404 on store)
 * POST [/um/Player/SetAnimatedAvatar/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetAnimatedAvatar) ([*](#authentication))
 * POST [/um/Player/SetAvatarFrame/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetAvatarFrame) ([*](#authentication))
 * POST [/um/Player/SetCommunityPreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetCommunityPreferences) (404 on store)
 * POST [/um/Player/SetEquippedProfileItemFlags/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetEquippedProfileItemFlags) (404 on store)
 * POST [/um/Player/SetFavoriteBadge/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetFavoriteBadge) (404 on store)
 * POST [/um/Player/SetMiniProfileBackground/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetMiniProfileBackground) ([*](#authentication))
 * POST [/um/Player/SetPerFriendPreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetPerFriendPreferences) (404 on store)
 * POST [/um/Player/SetProfileBackground/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetProfileBackground) ([*](#authentication))
 * POST [/um/Player/SetProfilePreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetProfilePreferences) (404 on store)
 * POST [/um/Player/SetProfileTheme/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetProfileTheme) (404 on store)
 * POST [/um/Player/SetSteamDeckKeyboardSkin/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-SetSteamDeckKeyboardSkin) ([*](#authentication))
 * POST [/um/Player/UpdateSteamAnnouncementLastRead/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Player-UpdateSteamAnnouncementLastRead) (404 on store)

### Playtest (6/6 exposed)

 * POST [/um/Playtest/GetInviteHistory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-GetInviteHistory) ([*](#authentication))
 * POST [/um/Playtest/GetInviteOptions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-GetInviteOptions) ([*](#authentication))
 * POST [/um/Playtest/GetInvites/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-GetInvites) ([*](#authentication))
 * POST [/um/Playtest/GetUserStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-GetUserStatus) ([*](#authentication))
 * POST [/um/Playtest/RequestInvite/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-RequestInvite) ([*](#authentication))
 * POST [/um/Playtest/UpdateInvites/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Playtest-UpdateInvites) ([*](#authentication))

### ShoppingCart (3/7 exposed)

 * GET [/um/ShoppingCart/GetShoppingCartContents/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-GetShoppingCartContents)
 * POST [/um/ShoppingCart/AddBundle/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-AddBundle) (404 on store)
 * POST [/um/ShoppingCart/AddPackages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-AddPackages) (404 on store)
 * POST [/um/ShoppingCart/CreateNewShoppingCart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-CreateNewShoppingCart) (404 on store)
 * POST [/um/ShoppingCart/ModifyLineItem/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-ModifyLineItem)
 * POST [/um/ShoppingCart/RemoveLineItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-RemoveLineItems)
 * POST [/um/ShoppingCart/UpdatePackageQuantity/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-ShoppingCart-UpdatePackageQuantity) (404 on store)

### SteamAwards (5/5 exposed)

 * GET [/um/SteamAwards/GetNominationRecommendations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-SteamAwards-GetNominationRecommendations) ([*](#authentication))
 * GET [/um/SteamAwards/GetOtherUserNominations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-SteamAwards-GetOtherUserNominations)
 * GET [/um/SteamAwards/GetUserNominations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-SteamAwards-GetUserNominations) ([*](#authentication))
 * GET [/um/SteamAwards/Nominate/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-SteamAwards-Nominate) ([*](#authentication))
 * POST [/um/SteamAwards/GetNominationShareLink/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-SteamAwards-GetNominationShareLink) ([*](#authentication))

### Store (9/25 exposed)

 * GET [/um/Store/GetAllReservationPositionMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetAllReservationPositionMessages) (404 on store)
 * GET [/um/Store/GetDiscoveryQueue/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetDiscoveryQueue) ([*](#authentication))
 * GET [/um/Store/GetDiscoveryQueueSettings/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetDiscoveryQueueSettings) (404 on store)
 * GET [/um/Store/GetDiscoveryQueueSkippedApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetDiscoveryQueueSkippedApps) ([*](#authentication))
 * GET [/um/Store/GetGamesFollowed/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetGamesFollowed)
 * GET [/um/Store/GetGamesFollowedCount/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetGamesFollowedCount)
 * GET [/um/Store/GetLocalizedNameForTags/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetLocalizedNameForTags) (404 on store)
 * GET [/um/Store/GetMostPopularTags/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetMostPopularTags) (404 on store)
 * GET [/um/Store/GetRecommendedTagsForUser/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetRecommendedTagsForUser) ([*](#authentication))
 * GET [/um/Store/GetStorePreferences/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetStorePreferences) ([*](#authentication))
 * GET [/um/Store/GetTagList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetTagList)
 * GET [/um/Store/GetTrendingAppsAmongFriends/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetTrendingAppsAmongFriends) (404 on store)
 * POST [/um/Store/DeleteReservationPositionMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-DeleteReservationPositionMessage) (404 on store)
 * POST [/um/Store/GetUserGameInterestState/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetUserGameInterestState) (404 on store)
 * POST [/um/Store/GetWishlistDemoEmailStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-GetWishlistDemoEmailStatus) (404 on store)
 * POST [/um/Store/MigratePartnerLinkTracking/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-MigratePartnerLinkTracking) (404 on store)
 * POST [/um/Store/QueueWishlistDemoEmailToFire/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-QueueWishlistDemoEmailToFire) (404 on store)
 * POST [/um/Store/RegisterCDKey/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-RegisterCDKey) (404 on store)
 * POST [/um/Store/ReloadAllReservationPositionMessages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-ReloadAllReservationPositionMessages) (404 on store)
 * POST [/um/Store/ReportApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-ReportApp) (404 on store)
 * POST [/um/Store/SetCompatibilityFeedback/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-SetCompatibilityFeedback) (404 on store)
 * POST [/um/Store/SetReservationPositionMessage/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-SetReservationPositionMessage) (404 on store)
 * POST [/um/Store/ShouldPromptForCompatibilityFeedback/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-ShouldPromptForCompatibilityFeedback) (404 on store)
 * POST [/um/Store/SkipDiscoveryQueueItem/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-SkipDiscoveryQueueItem) ([*](#authentication))
 * POST [/um/Store/UpdatePackageReservations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Store-UpdatePackageReservations) ([*](#authentication))

### StoreBrowse (5/7 exposed)

 * GET [/um/StoreBrowse/GetContentHubConfig/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetContentHubConfig)
 * GET [/um/StoreBrowse/GetDLCForApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetDLCForApps) (404 on store)
 * GET [/um/StoreBrowse/GetDLCForAppsSolr/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetDLCForAppsSolr)
 * GET [/um/StoreBrowse/GetHardwareItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetHardwareItems)
 * GET [/um/StoreBrowse/GetItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetItems)
 * GET [/um/StoreBrowse/GetPriceStops/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetPriceStops)
 * GET [/um/StoreBrowse/GetStoreCategories/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreBrowse-GetStoreCategories) (404 on store)

### StoreCatalog (2/5 exposed)

 * GET [/um/StoreCatalog/GetDevPageLinks/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCatalog-GetDevPageLinks) (404 on store)
 * GET [/um/StoreCatalog/GetDevPageListApps/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCatalog-GetDevPageListApps)
 * GET [/um/StoreCatalog/GetDevPagesForPartner/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCatalog-GetDevPagesForPartner) (404 on store)
 * POST [/um/StoreCatalog/GetDevPageAllAppsLinked/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCatalog-GetDevPageAllAppsLinked) ([*](#authentication))
 * POST [/um/StoreCatalog/SetDevPageLink/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCatalog-SetDevPageLink) (404 on store)

### StoreCuration (2/2 exposed)

 * GET [/um/StoreCuration/GetListDetails/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCuration-GetListDetails)
 * GET [/um/StoreCuration/GetLists/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreCuration-GetLists)

### StoreMarketing (2/2 exposed)

 * GET [/um/StoreMarketing/GetFrontPageConfig/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreMarketing-GetFrontPageConfig)
 * GET [/um/StoreMarketing/GetItemsToFeature/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreMarketing-GetItemsToFeature)

### StorePreferences (0/1 exposed)

 * GET [/um/StorePreferences/GetIgnoreList/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StorePreferences-GetIgnoreList) (404 on store)

### StoreQuery (4/6 exposed)

 * GET [/um/StoreQuery/GetItemByUserCombinedTagsPriority/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-GetItemByUserCombinedTagsPriority) (404 on store)
 * GET [/um/StoreQuery/GetItemsByUserRecommendedTags/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-GetItemsByUserRecommendedTags) ([*](#authentication))
 * GET [/um/StoreQuery/GetSaleBrowserItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-GetSaleBrowserItems)
 * GET [/um/StoreQuery/MoreLikeThis/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-MoreLikeThis) (404 on store)
 * GET [/um/StoreQuery/Query/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-Query)
 * GET [/um/StoreQuery/SearchSuggestions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreQuery-SearchSuggestions)

### StoreRecommendations (1/3 exposed)

 * GET [/um/StoreRecommendations/GetLiveSales/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreRecommendations-GetLiveSales)
 * GET [/um/StoreRecommendations/GetPackagePurchaseRecommendations/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreRecommendations-GetPackagePurchaseRecommendations) (404 on store)
 * GET [/um/StoreRecommendations/GetPackagePurchaseRecommendationsForItems/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreRecommendations-GetPackagePurchaseRecommendationsForItems) (404 on store)

### StoreSales (3/3 exposed)

 * GET [/um/StoreSales/GetUserVotes/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreSales-GetUserVotes) ([*](#authentication))
 * GET [/um/StoreSales/GetVoteDefinitions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreSales-GetVoteDefinitions)
 * POST [/um/StoreSales/SetVote/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-StoreSales-SetVote) ([*](#authentication))

### TwoFactor (1/8 exposed)

 * POST [/um/TwoFactor/AddAuthenticator/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-AddAuthenticator) (404 on store)
 * POST [/um/TwoFactor/FinalizeAddAuthenticator/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-FinalizeAddAuthenticator) (404 on store)
 * POST [/um/TwoFactor/QueryStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-QueryStatus) (404 on store)
 * POST [/um/TwoFactor/QueryTime/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-QueryTime)
 * POST [/um/TwoFactor/RemoveAuthenticator/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-RemoveAuthenticator) (404 on store)
 * POST [/um/TwoFactor/RemoveAuthenticatorViaChallengeContinue/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-RemoveAuthenticatorViaChallengeContinue) (404 on store)
 * POST [/um/TwoFactor/RemoveAuthenticatorViaChallengeStart/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-RemoveAuthenticatorViaChallengeStart) (404 on store)
 * POST [/um/TwoFactor/UpdateTokenVersion/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-TwoFactor-UpdateTokenVersion) (404 on store)

### UserAccount (4/13 exposed)

 * GET [/um/UserAccount/GetAvailableValveDiscountPromotions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetAvailableValveDiscountPromotions)
 * GET [/um/UserAccount/GetOptOutEmailOptions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetOptOutEmailOptions) ([*](#authentication))
 * POST [/um/UserAccount/CancelLicenseForApp/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-CancelLicenseForApp) (404 on store)
 * POST [/um/UserAccount/CreateFriendInviteToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-CreateFriendInviteToken) (404 on store)
 * POST [/um/UserAccount/GetAccountLinkStatus/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetAccountLinkStatus) (404 on store)
 * POST [/um/UserAccount/GetClientWalletDetails/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetClientWalletDetails) ([*](#authentication))
 * POST [/um/UserAccount/GetFriendInviteTokens/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetFriendInviteTokens) (404 on store)
 * POST [/um/UserAccount/GetUserCountry/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-GetUserCountry) (404 on store)
 * POST [/um/UserAccount/RedeemFriendInviteToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-RedeemFriendInviteToken) (404 on store)
 * POST [/um/UserAccount/RegisterCompatTool/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-RegisterCompatTool) (404 on store)
 * POST [/um/UserAccount/RevokeFriendInviteToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-RevokeFriendInviteToken) (404 on store)
 * POST [/um/UserAccount/SetOptOutEmailOptions/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-SetOptOutEmailOptions) ([*](#authentication))
 * POST [/um/UserAccount/ViewFriendInviteToken/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserAccount-ViewFriendInviteToken) (404 on store)

### UserStoreVisit (2/2 exposed)

 * GET [/um/UserStoreVisit/GetFrequentlyVisitedPages/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserStoreVisit-GetFrequentlyVisitedPages) ([*](#authentication))
 * GET [/um/UserStoreVisit/GetMostVisitedItemsOnStore/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-UserStoreVisit-GetMostVisitedItemsOnStore)

### Wishlist (14/14 exposed)

 * GET [/um/Wishlist/GetItemCategories/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetItemCategories) ([*](#authentication))
 * GET [/um/Wishlist/GetSharedWishlistCategories/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetSharedWishlistCategories)
 * GET [/um/Wishlist/GetWishlist/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetWishlist)
 * GET [/um/Wishlist/GetWishlistCategories/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetWishlistCategories) ([*](#authentication))
 * GET [/um/Wishlist/GetWishlistItemCount/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetWishlistItemCount)
 * GET [/um/Wishlist/GetWishlistItemsOnSale/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetWishlistItemsOnSale) ([*](#authentication))
 * GET [/um/Wishlist/GetWishlistSortedFiltered/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-GetWishlistSortedFiltered)
 * POST [/um/Wishlist/AddToWishlist/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-AddToWishlist) ([*](#authentication))
 * POST [/um/Wishlist/AddWishlistItemCategory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-AddWishlistItemCategory) ([*](#authentication))
 * POST [/um/Wishlist/RemoveFromWishlist/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-RemoveFromWishlist) ([*](#authentication))
 * POST [/um/Wishlist/RemoveWishlistItemCategory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-RemoveWishlistItemCategory) ([*](#authentication))
 * POST [/um/Wishlist/RenameWishlistCategory/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-RenameWishlistCategory) ([*](#authentication))
 * POST [/um/Wishlist/SetWishlistCategoryNotifications/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-SetWishlistCategoryNotifications) ([*](#authentication))
 * POST [/um/Wishlist/SetWishlistItemCategoryBulk/](https://github.com/Revadike/InternalSteamWebAPI/wiki/UM-Wishlist-SetWishlistItemCategoryBulk) ([*](#authentication))

