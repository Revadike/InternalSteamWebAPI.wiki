# GET /actions/GameAvatarsForGame/:appid

Returns the game avatars available for a game.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/GameAvatarsForGame/:appid`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The avatars of the game |
> | `[].ordinal` | number | The position of the avatar in the game's avatar list |
> | `[].avatar_hash` | string | The hash of the avatar image |
>
> ### 404 Not Found
> The response body is `null`.

## Example
```
GET https://steamcommunity.com/actions/GameAvatarsForGame/440
```
```json
[
    {
        "ordinal": 0,
        "avatar_hash": "d8ebede431682097c76492df1c2209b552c8f61b"
    },
    {
        "ordinal": 1,
        "avatar_hash": "0227a240393e6d62f539ee7b306dd048b0830eeb"
    },
    {
        "ordinal": 2,
        "avatar_hash": "b06db26b73c9c9a540c025a1289e3190b4118fba"
    },
    {
        "ordinal": 3,
        "avatar_hash": "1502f96efa6c4d308a49a4d3b95cac04245295ce"
    },
    {
        "ordinal": 4,
        "avatar_hash": "ec48cb48218a84e568a9b995a412e4532a640c81"
    },
    {
        "ordinal": 5,
        "avatar_hash": "c718b0c234a3f5ff5fc8f0b99c3f64f0de4ccefe"
    },
    {
        "ordinal": 6,
        "avatar_hash": "9130744dcfd7cc3f3fc4cfff50145aff87355b11"
    },
    {
        "ordinal": 7,
        "avatar_hash": "9cc5c77d13af4362f4442f6e826456a55432bff8"
    },
    {
        "ordinal": 8,
        "avatar_hash": "61ab70962972708287fbe01bbf30a073e02557fb"
    },
    {
        "ordinal": 9,
        "avatar_hash": "d473fddc38f6d7914b2ca7bef51a91ce49db8afd"
    },
    {
        "ordinal": 10,
        "avatar_hash": "6db2ac365ae4ee52c350ac4e9a34fdbf013c64ce"
    },
    {
        "ordinal": 11,
        "avatar_hash": "0c39a2279edbe13f82537b1768383d98461c6836"
    },
    {
        "ordinal": 12,
        "avatar_hash": "ff72daa915e0a7cb31c64cbe847870f47ad91706"
    },
    {
        "ordinal": 13,
        "avatar_hash": "2158a68090be7b64dcb7fe7d6e2c63a7a7808c23"
    },
    {
        "ordinal": 14,
        "avatar_hash": "d57b5d6d22715d64a96fbc640e6259378da832cc"
    },
    {
        "ordinal": 15,
        "avatar_hash": "c31d18ad931fd685ca3af5700db6a461e10bcfe8"
    },
    {
        "ordinal": 16,
        "avatar_hash": "3968104f2133d94d57773bdd874be2e5efa71160"
    },
    {
        "ordinal": 17,
        "avatar_hash": "8707319fd87ef78f9c3166d44d5a928d72230415"
    },
    {
        "ordinal": 18,
        "avatar_hash": "c110fd9fdea2504d7c3009b49b6719297663f08d"
    },
    {
        "ordinal": 19,
        "avatar_hash": "ae3b475531d3d31151b5b0c6484cbf6af466e874"
    },
    {
        "ordinal": 20,
        "avatar_hash": "f4e7432889c3773c1f585f0f5ccf488fec760a5b"
    },
    {
        "ordinal": 21,
        "avatar_hash": "62b40357c3cf2b9db0dcf975e75eb4718ba4127e"
    },
    {
        "ordinal": 22,
        "avatar_hash": "9ed36beb5d09f2eafba210f988322cf050f1eb08"
    },
    {
        "ordinal": 23,
        "avatar_hash": "9a95e6f5ebd6c280f82b3e7ce215f286746ad3e7"
    },
    {
        "ordinal": 24,
        "avatar_hash": "dba8bc60ad59bec7075fb6e61f1a29d7593d7e37"
    },
    {
        "ordinal": 25,
        "avatar_hash": "a92260a10daeb85ab4cae3f10bcab1f6c7b36173"
    },
    {
        "ordinal": 26,
        "avatar_hash": "f14a1a89f9ddddf64d0e1de53d255e15b3c4f53d"
    }
]
```
