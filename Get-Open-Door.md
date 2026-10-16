# GET /saleaction/ajaxgetopendoor

Returns the open-door status for each day of the store's open-door sale event.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Optional
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetopendoor`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `doordata` | array | The open-door status for each day of the sale event |
> | `doordata[].day` | number | The zero-based day number of the event |
> | `doordata[].opened` | number | Whether the door for this day has been opened (`0` when closed; `false` when not authenticated) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetopendoor
```
```json
{
    "success": 1,
    "doordata": [
        {
            "day": 0,
            "opened": 0
        },
        {
            "day": 1,
            "opened": 0
        },
        {
            "day": 2,
            "opened": 0
        },
        {
            "day": 3,
            "opened": 0
        },
        {
            "day": 4,
            "opened": 0
        },
        {
            "day": 5,
            "opened": 0
        },
        {
            "day": 6,
            "opened": 0
        }
    ]
}
```
