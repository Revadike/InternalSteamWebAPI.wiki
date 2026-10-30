# GET /gid/:groupid/getimages/

Returns the images uploaded for the group's avatar.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/getimages/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 64-bit SteamID of the group |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `images[]` | array | Array of the group's uploaded images |
> | `images[].file_name` | string | The file name of the image |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `images[]` | array | Array of the group's uploaded images |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/getimages/
```
`TODO`
