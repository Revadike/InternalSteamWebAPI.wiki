# GET /faqs/:vanity_url/ajaxpushtocrowdin/:faqid

Exports the English draft of a group FAQ to the group's Crowdin project for translation. Requires permission to edit the group's FAQs.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/faqs/:vanity_url/ajaxpushtocrowdin/:faqid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:vanity_url` | string | The vanity URL of the group |
> | `:faqid` | string | The FAQ ID formatted as an uppercase hexadecimal GUID, `XXXX-XXXX-XXXX-XXXX` (the decimal FAQ ID left-padded to 16 hex digits) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 302 Found
> The response body is empty and `Location` is `https://steamcommunity.com/` when the group has no FAQ app access for the authenticated user.

## Example
```
GET https://steamcommunity.com/faqs/steamworks/ajaxpushtocrowdin/0000-0000-0000-0001
```
`TODO`
