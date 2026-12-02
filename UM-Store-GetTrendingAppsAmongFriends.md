# GET /um/Store/GetTrendingAppsAmongFriends/

Calls the `Store.GetTrendingAppsAmongFriends` service method through Steam's Unified Messages gateway (`/um/`).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/um/Store/GetTrendingAppsAmongFriends/`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `input_protobuf_encoded` | string | Yes | The Base64-encoded [`CStore_GetTrendingAppsAmongFriends_Request`](https://github.com/SteamDatabase/Protobufs/blob/master/webui/service_store.proto) protobuf message |
>
> **Message**: `CStore_GetTrendingAppsAmongFriends_Request`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `num_apps` | uint32 | 1 | `TODO` |
> | `num_top_friends` | uint32 | 2 | `TODO` |

## Response
> ### 404 Not Found
>
> Returned on `store.steampowered.com`; the method is not exposed on this host. Other hosts expose their own method sets, see [Unified Messages](https://github.com/Revadike/InternalSteamWebAPI/wiki/Unified-Messages).
>
> ### 200 OK
>
> **Message**: `CStore_GetTrendingAppsAmongFriends_Response`
>
> | **Field** | **Type** | **Number** | **Description** |
> |:---|:---|:---|:---|
> | `trending_apps` | array (object (`CStore_GetTrendingAppsAmongFriends_Response_TrendingAppData`)) | 1 | A list of `CStore_GetTrendingAppsAmongFriends_Response_TrendingAppData` objects |

## Example
`TODO`
