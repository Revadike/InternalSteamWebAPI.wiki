# GET /saleaction/ajaxgetpricestops

Returns the price-stop buckets (price ranges) used for the store's max-price search filter.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/saleaction/ajaxgetpricestops`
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
> | `success` | number | Whether the request was successful |
> | `rgPriceStops[]` | array | The price-stop buckets |
> | `rgPriceStops[].price` | number | The upper price bound of the bucket in the local currency (`free` for free games, `null` for no limit) |
> | `rgPriceStops[].label` | string | The display label of the bucket |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetpricestops?cc=US&l=english
```
```json
{
    "success": 1,
    "rgPriceStops": [
        {
            "price": "free",
            "label": "Free"
        },
        {
            "price": 5,
            "label": "Under $5.00"
        },
        {
            "price": 10,
            "label": "Under $10.00"
        },
        {
            "price": 15,
            "label": "Under $15.00"
        },
        {
            "price": 20,
            "label": "Under $20.00"
        },
        {
            "price": 25,
            "label": "Under $25.00"
        },
        {
            "price": 30,
            "label": "Under $30.00"
        },
        {
            "price": 35,
            "label": "Under $35.00"
        },
        {
            "price": 40,
            "label": "Under $40.00"
        },
        {
            "price": 45,
            "label": "Under $45.00"
        },
        {
            "price": 50,
            "label": "Under $50.00"
        },
        {
            "price": 55,
            "label": "Under $55.00"
        },
        {
            "price": 60,
            "label": "Under $60.00"
        },
        {
            "price": null,
            "label": "Any Price"
        }
    ]
}
```
