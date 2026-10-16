# GET /actions/ajaxgetdiscounts

Returns a list of Steam AppIDs for apps that currently have an active discount.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/actions/ajaxgetdiscounts`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | Country code |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgAppIDs[]` | number[] | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) with an active discount |
> | `rgSolrFacetCounts` | object | Search facet counts; `null` in the observed response |
> | `nMatchCount` | number | The total number of apps with an active discount |

## Example
```
GET https://store.steampowered.com/actions/ajaxgetdiscounts?cc=US
```
```json
{
    "rgAppIDs": [
        1203620,
        2929250,
        632360,
        1374490,
        3768760,
        4954910,
        1091500,
        3569420,
        2215200,
        2183900
    ],
    "rgSolrFacetCounts": null,
    "nMatchCount": 12662
}
```

The live response returns up to 3,000 AppIDs in `rgAppIDs`; the example above is truncated.
