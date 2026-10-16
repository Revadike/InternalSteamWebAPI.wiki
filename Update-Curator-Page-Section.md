# POST /curator/:clanid/admin/ajaxupdatepagesection/

Updates a section on the curator's page (featured list, tag, app, or header background).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatepagesection/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `type` | string | No | The section type |
> | `listid` | string | No | The unique identifier of the list |
> | `tagid` | string | No | The tag ID |
> | `sort` | string | No | The sort order |
> | `linktitle` | string | No | The link title |
> | `linkedhomepages` | string | No | JSON-encoded array of linked homepages |
> | `tagid_label` | string | No | The tag label |
> | `listid_label` | string | No | The list label |
> | `presentation` | string | No | The presentation style |
> | `index` | number | No | The section index |
> | `appid` | string | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `takeover` | string | No | The header background image (`<hash>.<ext>` or `none`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatepagesection/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
