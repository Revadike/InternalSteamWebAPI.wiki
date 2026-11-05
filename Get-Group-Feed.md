# GET /gid/:groupid/rss/

Returns the group's announcements and events as an RSS feed.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/rss/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 64-bit SteamID of the group |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `channel` | object | The feed |
> | `channel.atom:link` | object | Self-referencing link to the feed |
> | `channel.title` | string | The title of the feed |
> | `channel.link` | string | URL of the group |
> | `channel.description` | string | The description of the feed |
> | `channel.language` | string | The language of the feed |
> | `channel.generator` | string | The software that generated the feed |
> | `channel.item[]` | array | The group's announcements and events, newest first |
> | `channel.item[].title` | string | The title of the announcement |
> | `channel.item[].description` | string | The content of the announcement (BBCode) |
> | `channel.item[].link` | string | URL of the announcement |
> | `channel.item[].pubDate` | string | The publication date in RFC 822 format |
> | `channel.item[].author` | string | The name of the author |
> | `channel.item[].guid` | string | The unique identifier of the item |

## Example
```
GET https://steamcommunity.com/gid/103582791434672565/rss/
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Generated on Thu, 05 Nov 2026 05:23:43 -0800 -->
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <atom:link href="https://steamcommunity.com/groups/steamuniverse" rel="self" type="application/rss+xml" />
    <title>Steam Universe RSS Feed</title>
    <link><![CDATA[https://steamcommunity.com/groups/steamuniverse]]></link>
    <description><![CDATA[Events and Announcements for Steam Universe]]></description>
    <language>en-us</language>
    <generator>Steam Community RSS</generator>
    <item>
      <title>SteamOS: Unresponsive Steam Controller after recent Beta update</title>
      <description>If you have been experiencing issues with the Steam Controller after the 11/22 Steam client Beta update, please follow these steps to install the latest SteamOS hotfix:&lt;br&gt;&lt;ul class=&quot;bb_ul&quot;&gt;&lt;li...</description>
      <link><![CDATA[https://steamcommunity.com/groups/steamuniverse/announcements/detail/683814770823055580]]></link>
      <pubDate>Thu, 24 Nov 2016 05:28:31 +0000</pubDate>
      <author>Pierre-Loup</author>
      <guid isPermaLink="true">https://steamcommunity.com/groups/steamuniverse/announcements/detail/683814770823055580</guid>
    </item>
    <item>
      <title>Introducing SteamOS &quot;brewmaster&quot;</title>
      <description>Valve is pleased to announce the preview of the next SteamOS release, codenamed &amp;quot;brewmaster&amp;quot; and based on the latest Debian 8.1 stable release.&lt;br&gt;&lt;br&gt;Please note that this is a very early p...</description>
      <link><![CDATA[https://steamcommunity.com/groups/steamuniverse/announcements/detail/83663183294752597]]></link>
      <pubDate>Thu, 25 Jun 2015 23:07:26 +0000</pubDate>
      <author>jvert</author>
      <guid isPermaLink="true">https://steamcommunity.com/groups/steamuniverse/announcements/detail/83663183294752597</guid>
    </item>
  </channel>
</rss>
```
