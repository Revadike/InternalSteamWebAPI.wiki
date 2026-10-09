# GET /api/getgenrelist

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/getgenrelist/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `genres[]` | array | The genres |
> | `genres[].id` | string | The unique identifier |
> | `genres[].name` | string | The name |
> | `genres[].items[]` | array | The items |
> | `genres[].items[].type` | number | The type |
> | `genres[].items[].id` | number | The unique identifier |
> | `status` | number | The status code |

## Example
```
GET https://store.steampowered.com/api/getgenrelist/?cc=us&l=english
```
```json
{
    "genres": [
        {
            "id": "Free to Play",
            "name": "Free To Play",
            "items": [
                {
                    "type": 0,
                    "id": 570
                }
            ]
        },
        {
            "id": "Action",
            "name": "Action",
            "items": [
                {
                    "type": 0,
                    "id": 218620
                },
                {
                    "type": 0,
                    "id": 290080
                },
                {
                    "type": 0,
                    "id": 241930
                },
                {
                    "type": 0,
                    "id": 214190
                },
                {
                    "type": 0,
                    "id": 236430
                }
            ]
        },
        {
            "id": "Adventure",
            "name": "Adventure",
            "items": [
                {
                    "type": 0,
                    "id": 298110
                },
                {
                    "type": 0,
                    "id": 230230
                },
                {
                    "type": 0,
                    "id": 305620
                },
                {
                    "type": 0,
                    "id": 272510
                },
                {
                    "type": 0,
                    "id": 241930
                }
            ]
        },
        {
            "id": "Strategy",
            "name": "Strategy",
            "items": [
                {
                    "type": 0,
                    "id": 262750
                },
                {
                    "type": 0,
                    "id": 259060
                },
                {
                    "type": 0,
                    "id": 245620
                },
                {
                    "type": 0,
                    "id": 230230
                },
                {
                    "type": 0,
                    "id": 313500
                }
            ]
        },
        {
            "id": "RPG",
            "name": "RPG",
            "items": [
                {
                    "type": 0,
                    "id": 245620
                },
                {
                    "type": 0,
                    "id": 236430
                },
                {
                    "type": 0,
                    "id": 247950
                },
                {
                    "type": 0,
                    "id": 265300
                },
                {
                    "type": 0,
                    "id": 288470
                }
            ]
        },
        {
            "id": "Indie",
            "name": "Indie",
            "items": [
                {
                    "type": 0,
                    "id": 230860
                },
                {
                    "type": 0,
                    "id": 298630
                },
                {
                    "type": 0,
                    "id": 285900
                },
                {
                    "type": 0,
                    "id": 305620
                },
                {
                    "type": 0,
                    "id": 302270
                }
            ]
        },
        {
            "id": "Massively Multiplayer",
            "name": "Massively Multiplayer",
            "items": [
                {
                    "type": 0,
                    "id": 301520
                },
                {
                    "type": 0,
                    "id": 257730
                },
                {
                    "type": 0,
                    "id": 8500
                },
                {
                    "type": 0,
                    "id": 238960
                },
                {
                    "type": 0,
                    "id": 237310
                }
            ]
        },
        {
            "id": "Casual",
            "name": "Casual",
            "items": [
                {
                    "type": 0,
                    "id": 304730
                },
                {
                    "type": 0,
                    "id": 285900
                },
                {
                    "type": 0,
                    "id": 221680
                },
                {
                    "type": 0,
                    "id": 246620
                },
                {
                    "type": 0,
                    "id": 320970
                }
            ]
        },
        {
            "id": "Simulation",
            "name": "Simulation",
            "items": [
                {
                    "type": 0,
                    "id": 289950
                },
                {
                    "type": 0,
                    "id": 305260
                },
                {
                    "type": 0,
                    "id": 313340
                },
                {
                    "type": 0,
                    "id": 307960
                },
                {
                    "type": 0,
                    "id": 244850
                }
            ]
        },
        {
            "id": "Racing",
            "name": "Racing",
            "items": [
                {
                    "type": 0,
                    "id": 255220
                },
                {
                    "type": 0,
                    "id": 300380
                },
                {
                    "type": 0,
                    "id": 116100
                },
                {
                    "type": 0,
                    "id": 264120
                },
                {
                    "type": 0,
                    "id": 244210
                }
            ]
        },
        {
            "id": "Sports",
            "name": "Sports",
            "items": [
                {
                    "type": 0,
                    "id": 250870
                },
                {
                    "type": 0,
                    "id": 300380
                },
                {
                    "type": 0,
                    "id": 255260
                },
                {
                    "type": 0,
                    "id": 243450
                },
                {
                    "type": 0,
                    "id": 265400
                }
            ]
        },
        {
            "id": "Accounting",
            "name": "Accounting",
            "items": [
                {
                    "type": 0,
                    "id": 227320
                }
            ]
        },
        {
            "id": "Audio Production",
            "name": "Audio Production",
            "items": [
                {
                    "type": 0,
                    "id": 224380
                },
                {
                    "type": 0,
                    "id": 277150
                },
                {
                    "type": 0,
                    "id": 241790
                },
                {
                    "type": 0,
                    "id": 269470
                },
                {
                    "type": 0,
                    "id": 305280
                }
            ]
        },
        {
            "id": "Education",
            "name": "Education",
            "items": [
                {
                    "type": 0,
                    "id": 220980
                },
                {
                    "type": 0,
                    "id": 230780
                },
                {
                    "type": 0,
                    "id": 253370
                },
                {
                    "type": 0,
                    "id": 274980
                }
            ]
        },
        {
            "id": "Photo Editing",
            "name": "Photo Editing",
            "items": [
                {
                    "type": 0,
                    "id": 220960
                },
                {
                    "type": 0,
                    "id": 277210
                }
            ]
        },
        {
            "id": "Software Training",
            "name": "Software Training",
            "items": [
                {
                    "type": 0,
                    "id": 224380
                },
                {
                    "type": 0,
                    "id": 220980
                },
                {
                    "type": 0,
                    "id": 269290
                }
            ]
        },
        {
            "id": "Utilities",
            "name": "Utilities",
            "items": [
                {
                    "type": 0,
                    "id": 223850
                },
                {
                    "type": 0,
                    "id": 253370
                },
                {
                    "type": 0,
                    "id": 227260
                },
                {
                    "type": 0,
                    "id": 269470
                },
                {
                    "type": 0,
                    "id": 234820
                }
            ]
        },
        {
            "id": "Video Production",
            "name": "Video Production",
            "items": [
                {
                    "type": 0,
                    "id": 200530
                },
                {
                    "type": 0,
                    "id": 228180
                },
                {
                    "type": 0,
                    "id": 288270
                },
                {
                    "type": 0,
                    "id": 1840
                },
                {
                    "type": 0,
                    "id": 267440
                }
            ]
        },
        {
            "id": "Web Publishing",
            "name": "Web Publishing",
            "items": [
                {
                    "type": 0,
                    "id": 220700
                },
                {
                    "type": 0,
                    "id": 316460
                }
            ]
        },
        {
            "id": "Early Access",
            "name": "Early Access",
            "items": [
                {
                    "type": 0,
                    "id": 265970
                },
                {
                    "type": 0,
                    "id": 207140
                },
                {
                    "type": 0,
                    "id": 242760
                },
                {
                    "type": 0,
                    "id": 299340
                },
                {
                    "type": 0,
                    "id": 298630
                }
            ]
        },
        {
            "id": "Controller support",
            "name": "Controller-Friendly",
            "items": [
                {
                    "type": 0,
                    "id": 5164070
                },
                {
                    "type": 0,
                    "id": 3763720
                },
                {
                    "type": 0,
                    "id": 5113460
                },
                {
                    "type": 0,
                    "id": 2680280
                },
                {
                    "type": 0,
                    "id": 3358360
                }
            ]
        },
        {
            "id": "Mac OS X",
            "name": "macOS",
            "items": false
        },
        {
            "id": "Linux",
            "name": "SteamOS + Linux",
            "items": false
        },
        {
            "id": "genre_demos",
            "name": "Demos",
            "items": [
                {
                    "type": 0,
                    "id": 4840710
                },
                {
                    "type": 0,
                    "id": 5329030
                },
                {
                    "type": 0,
                    "id": 5376310
                },
                {
                    "type": 0,
                    "id": 5359650
                },
                {
                    "type": 0,
                    "id": 5179290
                }
            ]
        }
    ],
    "status": 1
}
```