# GET /um/StoreBrowse/GetContentHubConfig/

Calls the `StoreBrowse.GetContentHubConfig` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/StoreBrowse/GetContentHubConfig/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStoreBrowse_GetContentHubConfig_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_storebrowse.proto) protobuf message |
>
> **Message**: `CStoreBrowse_GetContentHubConfig_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `context` | object (`StoreBrowseContext`) | 1 | The store context |
> | `excluded_content_descriptorids` | array (int32) | 2 | Content descriptor IDs to exclude |

## Response
> ### 200 OK
>
> **Message**: `CStoreBrowse_GetContentHubConfig_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `hubconfigs` | array (object (`CStoreBrowse_GetContentHubConfig_Response_ContentHubConfig`)) | 1 | A list of `CStoreBrowse_GetContentHubConfig_Response_ContentHubConfig` objects |
>
> ### 400 Bad Request
>
> Returned when `input_protobuf_encoded` is missing.
>
> ### 405 Method Not Allowed
>
> Returned when the method is called with `POST`.

## Example
```http
GET https://store.steampowered.com/um/StoreBrowse/GetContentHubConfig/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "hubconfigs": [
        {
            "hubcategoryid": 1,
            "type": "tagids",
            "handle": "action",
            "display_name": "Action",
            "url_path": "category/action",
            "replaces_tags": [
                19
            ],
            "must_have_tags": [
                19
            ]
        },
        {
            "hubcategoryid": 2,
            "type": "tagids",
            "handle": "shooter",
            "display_name": "Shooters",
            "url_path": "category/shooter",
            "replaces_tags": [
                1774
            ],
            "must_have_tags": [
                1774
            ]
        },
        {
            "hubcategoryid": 3,
            "type": "tagids",
            "handle": "action_fps",
            "display_name": "First-Person Shooter",
            "url_path": "category/action_fps",
            "replaces_tags": [
                1663
            ],
            "must_have_tags": [
                1774
            ],
            "any_one_of_tags": [
                1663,
                3839
            ]
        },
        "..."
    ]
}
```
