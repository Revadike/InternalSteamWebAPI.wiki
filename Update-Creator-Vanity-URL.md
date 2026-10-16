# POST /curator/:clanid/admin/ajaxupdatecreatorvanityurl/

Sets or removes a custom vanity URL (publisher, developer or franchise).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatecreatorvanityurl/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `vanity_url` | string | Yes | The vanity URL |
> | `vanity_partner` | string | Yes | The partner type for the vanity URL (`publisher`, `developer`, `franchise`) |
> | `remove_vanity` | boolean | No | When `true`, removes the existing vanity URL |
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
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatecreatorvanityurl/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", vanity_url: "example", vanity_partner: "publisher" }
```
`TODO`
