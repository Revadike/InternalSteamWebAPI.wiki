# POST /gid/:clanid/ajaxuploadlocalizedimage/

Uploads an image to a group as the localized variant of an existing image, used when editing group images per language. The non-localized upload path is `/gid/:clanid/uploadimage/`.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:clanid/ajaxuploadlocalizedimage/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 64-bit SteamID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanimage` | file | Yes | The image file to upload |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `origimagehash` | string | Yes | The hash of the image this upload localizes |
> | `thumbhash` | string | No | The hash of the original image's thumbnail |
> | `extension` | number | Yes | The file type of the original image |
> | `language` | number | Yes | The language code the image is localized for |
> | `arttype` | string | No | The artwork type of the image slot |
> | `resize` | string | No | Comma-separated list of the sizes to generate, each formatted as `<width>x<height>` (e.g. `200x200,400x400`) |
> | `clan_images_v2` | number | No | When `1`, uploads to the group's v2 image store |
> | `video_width` | number | No | The video width, sent instead of an image when uploading a `webm`/`mp4` file |
> | `video_height` | number | No | The video height, sent instead of an image when uploading a `webm`/`mp4` file |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://steamcommunity.com/gid/103582791461301431/ajaxuploadlocalizedimage/ { clanimage: <file>, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", origimagehash: "abc123", extension: 1, language: 6 }
```
```json
{
    "success": 8,
    "message": "Invalid Inputs"
}
```
