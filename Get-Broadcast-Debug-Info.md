# GET /broadcast/broadcastdebuginfo

Returns internal debug information for the given user's active broadcast.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/broadcast/broadcastdebuginfo`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | string | Yes | The 64-bit SteamID of the broadcaster |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The result code (`1` = OK, `8` = invalid parameter, `21` = access denied) |
> | `last_error_result` | number | The numeric EResult of the last broadcast error |
> | `last_error_time` | number | Unix timestamp of the last broadcast error |
> | `steam_id` | number | The 32-bit account ID of the broadcaster |
> | `directory_server` | string | The directory server address |
> | `broadcast_id` | number | The broadcast session ID |
> | `relay_server` | string | The relay (ingester) server address |
> | `upload_id` | number | The upload ID |
> | `origin_server` | string | The origin server address |
> | `chat_server` | string | The chat server address |
> | `chat_id` | number | The chat session ID |
> | `transcode_server` | string | The transcoder server address |
> | `remote_address` | string | The remote (client) address |
> | `is_rtmp` | boolean | `true` when the upload uses RTMP, `false` for the Steam client |
> | `upload_height` | number | Video upload height in pixels |
> | `upload_width` | number | Video upload width in pixels |
> | `upload_fps` | number | Uploaded video frames per second |
> | `upload_bandwidth` | number | Upload bandwidth in kbps |
> | `upload_audio_channels` | number | Number of audio channels |
> | `upload_audio_samplerate` | number | Audio sample rate in Hz |
> | `upload_audio_bitrate` | number | Audio bitrate |
> | `upload_avg_fps` | number | Average upload frames per second |
> | `upload_avg_bandwidth` | number | Average upload bandwidth in kbps |
> | `upload_avg_key_interval` | number | Average keyframe interval in milliseconds |
> | `upload_total_frames_received` | number | Total video frames received |
> | `upload_current_video_pts` | number | Current video presentation timestamp |
> | `upload_first_video_pts` | number | First video presentation timestamp |
> | `upload_video_timescale` | number | Video timescale |
> | `upload_total_bytes_uploaded` | number | Total bytes uploaded |

## Example
```
GET https://steamcommunity.com/broadcast/broadcastdebuginfo?steamid=76561198786103331&origin=https://steamcommunity.com
```
```json
{
    "success": 21
}
```
