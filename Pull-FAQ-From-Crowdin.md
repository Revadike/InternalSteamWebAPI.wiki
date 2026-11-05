# POST /faqs/:vanity_url/ajaxpullfromcrowdin/:faqid

Imports translated drafts of a group FAQ from the group's Crowdin project. Requires permission to edit the group's FAQs.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/faqs/:vanity_url/ajaxpullfromcrowdin/:faqid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:vanity_url` | string | The vanity URL of the group |
> | `:faqid` | string | The FAQ ID formatted as an uppercase hexadecimal GUID, `XXXX-XXXX-XXXX-XXXX` (the decimal FAQ ID left-padded to 16 hex digits) |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `languages` | string | Yes | Comma-separated list of the language codes to import |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `updated` | object | The languages updated per FAQ ID |
> | `updated.:faqid` | array | Array of the language codes that were updated for `:faqid` |

> ### 302 Found
> The response body is empty and `Location` is `https://steamcommunity.com/` when the group has no FAQ app access for the authenticated user.

## Example
```
POST https://steamcommunity.com/faqs/steamworks/ajaxpullfromcrowdin/0000-0000-0000-0001 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", languages: "6,7" }
```
`TODO`
