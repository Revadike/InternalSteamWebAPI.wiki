# POST /curator/:clanid/ajaxappsearchsuggest/

App search autocomplete used by the curator's "Add to list" and "Create review" dialogs.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/ajaxappsearchsuggest/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `term` | string | Yes | The search term |
> | `cc` | string | No | Country code |
> | `language` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `id` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `type` | string | The type of app (`game`, `dlc`, `mod` or `software`) |
> | `name` | string | The name |

## Example
```
POST https://store.steampowered.com/curator/31780023/ajaxappsearchsuggest/ { term: "portal", cc: "US", language: "english" }
```
```json
[
  { "id": "620", "type": "game", "name": "Portal 2" },
  { "id": "400", "type": "game", "name": "Portal" },
  { "id": "374040", "type": "game", "name": "Portal Knights" },
  { "id": "684410", "type": "game", "name": "Bridge Constructor Portal" },
  { "id": "1113550", "type": "dlc", "name": "Bridge Constructor Portal - Portal Proficiency" },
  { "id": "1255980", "type": "mod", "name": "Portal Reloaded" },
  { "id": "601360", "type": "mod", "name": "Portal: Revolution" },
  { "id": "1679220", "type": "game", "name": "Portal Dungeon" },
  { "id": "617090", "type": "dlc", "name": "Portal Knights - Portal Pioneer Pack" },
  { "id": "1178460", "type": "software", "name": "Desktop Portal" }
]
```
