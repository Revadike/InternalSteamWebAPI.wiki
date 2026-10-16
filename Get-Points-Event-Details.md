# GET /points/ajaxgeteventdetails

Returns details about a Steam Points Shop event (title, banner images, included apps, and end time).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/points/ajaxgeteventdetails`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `event_name` | string | Yes | The name of the points shop event (e.g. `sale_halloween_2024`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `details` | object | The event details |
> | `details.title` | string | The title of the event |
> | `details.url` | string | The URL path of the event page |
> | `details.priority_apps[]` | array | Array of priority Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `details.included_apps[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) included in the event |
> | `details.rtime_event_end` | number | Unix timestamp when the event ends |
> | `details.radial_color_override` | string | CSS color that overrides the center of the page background radial gradient |
> | `details.radial_edge_color_override` | string | CSS color that overrides the edge of the page background radial gradient |
> | `details.strPageBackground` | string | URL of the page background image |
> | `details.strPageHeader` | string | URL of the page header image |

## Example
```
GET https://store.steampowered.com/points/ajaxgeteventdetails?event_name=sale_halloween_2024
```
```json
{
    "success": 1,
    "details": {
        "title": "Steam Scream Fest 3 (Halloween 2024)",
        "url": "/scream",
        "priority_apps": [
            3257180
        ],
        "included_apps": [
            2603600,
            2196160,
            1768020
        ],
        "rtime_event_end": 1730743200,
        "radial_color_override": null,
        "radial_edge_color_override": null,
        "strPageBackground": "https://shared.akamai.steamstatic.com/store_item_assets/steam/clusters/sale_halloween_2024/fcdfcb1706fe1df8a30a7b50/point_shop_bg_english.jpg?t=1727825023",
        "strPageHeader": "https://shared.akamai.steamstatic.com/store_item_assets/steam/clusters/sale_halloween_2024/fcdfcb1706fe1df8a30a7b50/point_shop_header_english.png?t=1727825023"
    }
}
```
