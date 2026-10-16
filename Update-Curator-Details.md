# POST /curator/:clanid/admin/ajaxupdatecuratordetails/

Updates the curator's profile details (description, tags, platforms, links).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatecuratordetails/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `description` | string | No | The description |
> | `google_id` | string | No | The Google Analytics ID |
> | `platform_windows` | number | No | Whether to target Windows |
> | `platform_mac` | number | No | Whether to target macOS |
> | `platform_linux` | number | No | Whether to target Linux |
> | `vr_content` | number | No | Whether the curator focuses on VR content |
> | `website_title` | string | No | The website title |
> | `website_url` | string | No | The website URL |
> | `discussions_url` | string | No | The discussions URL |
> | `show_broadcast` | number | No | Whether to show broadcasts |
> | `tags_preferred` | array | No | Array of preferred tag names |
> | `social_media` | string | No | The social media links |
> | `tagline_locs` | string | No | JSON-encoded localized taglines |
> | `hide_page` | number | No | Whether to hide the curator page |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `async` | number | No | Whether to run asynchronously |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatecuratordetails/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
