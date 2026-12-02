# GET /um/Player/GetPlayerLinkDetails/

Calls the `Player.GetPlayerLinkDetails` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Player/GetPlayerLinkDetails/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CPlayer_GetPlayerLinkDetails_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_player.proto) protobuf message |
>
> **Message**: `CPlayer_GetPlayerLinkDetails_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `steamids` | array (uint64) | 1 | A list of 64-bit SteamIDs |

## Response
> ### 200 OK
>
> **Message**: `CPlayer_GetPlayerLinkDetails_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `accounts` | array (object (`CPlayer_GetPlayerLinkDetails_Response_PlayerLinkDetails`)) | 1 | A list of `CPlayer_GetPlayerLinkDetails_Response_PlayerLinkDetails` objects |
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
GET https://store.steampowered.com/um/Player/GetPlayerLinkDetails/?input_protobuf_encoded=CLOOkZiQgICIAQiTuKKYkICAiAEI%2B%2F%2FJmJCAgIgBCOHN%2BpiQgICIAQjZw4WZkICAiAEItoGmmZCAgIgBCMfNvpmQgICIAQjcteyZkICAiAEI8Lz0mZCAgIgBCJ3j95mQgICIAQiOzJ2akICAiAEIyrvXmpCAgIgBCK7po5uQgICIAQjbqsKbkICAiAEI75vEm5CAgIgBCOW5gZyQgICIAQi8q52ckICAiAEI1dnXnJCAgIgBCIqz6JyQgICIAQiDnICdkICAiAEIo%2FeJnZCAgIgBCJejnZ2QgICIAQil5pCekICAiAEImZzVnpCAgIgBCKmT2p6QgICIAQjT5%2FKekICAiAEIl5j2npCAgIgBCLmv956QgICIAQjw9%2FuekICAiAEIhPuGn5CAgIgBCNbtip%2BQgICIAQisv6OfkICAiAEI%2B8Gun5CAgIgBCNborp%2BQgICIAQjVzLmfkICAiAEIx%2FnJn5CAgIgBCPOV2p%2BQgICIAQjHiOafkICAiAEIhfeRoJCAgIgBCKDJnqCQgICIAQjA5LCgkICAiAEI96vxoJCAgIgBCJC09qCQgICIAQju3IOhkICAiAEI056SoZCAgIgBCNK8lKGQgICIAQjXkcGhkICAiAEItrHCoZCAgIgBCK6u0aGQgICIAQjsweChkICAiAEIiNDpoZCAgIgBCPSu9aGQgICIAQjE9JSikICAiAEIyo%2B1opCAgIgBCLHmmKOQgICIAQiP7c6jkICAiAEIh%2BH0o5CAgIgBCJyczKSQgICIAQj6x%2BmkkICAiAEI5biApZCAgIgBCPKl9aWQgICIAQjMtYOmkICAiAEIvqOuppCAgIgBCKHPy6aQgICIAQjIjdSmkICAiAEIndOPp5CAgIgBCL3S2KeQgICIAQijkOankICAiAEI1%2BX0p5CAgIgBCMOMhaiQgICIAQj%2BooqokICAiAEIjK6OqJCAgIgBCJji1KiQgICIAQi8%2FOCokICAiAEIqOfrqJCAgIgBCOXo%2BaiQgICIAQia2KipkICAiAEIkuXAqZCAgIgBCP6A7amQgICIAQjR1oGqkICAiAEImPmTqpCAgIgBCLbgtaqQgICIAQiqpsCqkICAiAEIsNLAqpCAgIgBCK31zqqQgICIAQiPr%2FeqkICAiAEIkYrJq5CAgIgBCM7N6quQgICIAQi%2B4%2FOrkICAiAEIgNT%2FrJCAgIgBCIrtkK2QgICIAQjQ55GtkICAiAEI0uaTrZCAgIgBCOqU%2BK2QgICIAQjD6eGukICAiAEI0vmRr5CAgIgBCN%2B1lq%2BQgICIAQjr7bmvkICAiAEIpZTOr5CAgIgBCKmq%2F6%2BQgICIAQ%3D%3D
```
```json
{
    "steamids": [
        "76561198010877747",
        "76561198011161619",
        "76561198011809787",
        "..."
    ]
}
```
`X-eresult: 1`
```json
{
    "accounts": [
        {
            "public_data": {
                "steamid": "76561198011809787",
                "visibility_state": 3,
                "profile_state": 1,
                "sha_digest_avatar": "l5Ky90lAqRcqbfJ/KYx6+U/E8Cw=",
                "persona_name": "remike",
                "profile_url": "r3mike",
                "content_country_restricted": false
            },
            "private_data": {
                "time_created": 1247396871,
                "last_logoff_time": 1793539768,
                "last_seen_online": 1792174703
            }
        },
        {
            "public_data": {
                "steamid": "76561198035579015",
                "visibility_state": 3,
                "profile_state": 1,
                "sha_digest_avatar": "A5TU1dM1ERawMcph++9gFXJ/Fys=",
                "persona_name": "paolo97",
                "profile_url": "paolo97",
                "content_country_restricted": false
            },
            "private_data": {
                "time_created": 1293268839,
                "last_logoff_time": 1795107549,
                "last_seen_online": 1795107549
            }
        },
        {
            "public_data": {
                "steamid": "76561198044320126",
                "visibility_state": 3,
                "profile_state": 1,
                "sha_digest_avatar": "HBniXNna0NfZ+jVI0Ue/T/mmorQ=",
                "persona_name": "Maximus",
                "profile_url": "",
                "content_country_restricted": false
            },
            "private_data": {
                "time_created": 1309351822,
                "last_logoff_time": 1795472457,
                "last_seen_online": 1795472457
            }
        },
        "..."
    ]
}
```
