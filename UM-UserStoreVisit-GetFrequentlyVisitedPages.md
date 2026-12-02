# GET /um/UserStoreVisit/GetFrequentlyVisitedPages/

Calls the `UserStoreVisit.GetFrequentlyVisitedPages` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/UserStoreVisit/GetFrequentlyVisitedPages/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CUserStoreVisit_GetFrequentlyVisitedPages_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_userstorevisit.proto) protobuf message |
>
> **Message**: `CUserStoreVisit_GetFrequentlyVisitedPages_Request`
>
> The `CUserStoreVisit_GetFrequentlyVisitedPages_Request` message has no fields.

## Response
> ### 200 OK
>
> **Message**: `CUserStoreVisit_GetFrequentlyVisitedPages_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `visit_data` | object (`CUserStoreVisitData`) | 1 | A `CUserStoreVisitData` object |
> | `frequent_hubs` | array (object (`CUserStoreVisit_GetFrequentlyVisitedPages_Response_FrequentHubs`)) | 2 | A list of `CUserStoreVisit_GetFrequentlyVisitedPages_Response_FrequentHubs` objects |
>
> Without the `steamLoginSecure` cookie, the response body is empty and `X-eresult` is `8` with `X-error_message: Token is required but was not set.`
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
GET https://store.steampowered.com/um/UserStoreVisit/GetFrequentlyVisitedPages/?input_protobuf_encoded=
```
`X-eresult: 1`
```json
{
    "visit_data": {
        "recent_apps": [
            {
                "item_id": {
                    "packageid": 469
                },
                "time_visit": 1796244051
            },
            {
                "item_id": {
                    "appid": 440
                },
                "time_visit": 1796244049
            },
            {
                "item_id": {
                    "appid": 2358720
                },
                "time_visit": 1796057070
            },
            "..."
        ]
    },
    "frequent_hubs": [
        {
            "item_id": {
                "hubcategoryid": 113
            },
            "time_visit": 1796232474,
            "visit_count": 350
        },
        {
            "item_id": {
                "hubcategoryid": 6
            },
            "time_visit": 1789742261,
            "visit_count": 1
        },
        {
            "item_id": {
                "hubcategoryid": 89
            },
            "time_visit": 1789741766,
            "visit_count": 1
        },
        "..."
    ]
}
```
