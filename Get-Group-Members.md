# GET /gid/:groupid/memberslistxml/

Returns the group's member list.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:groupid/memberslistxml/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 64-bit SteamID of the group |
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `xml` | number | No | Has no effect; the response is always XML |
> | `p` | number | No | The page of the member list to return, `1` by default; a page holds 1000 members |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `groupID64` | string | The 64-bit SteamID of the group |
> | `groupDetails` | object | The group's details |
> | `groupDetails.groupName` | string | The name of the group |
> | `groupDetails.groupURL` | string | The vanity URL of the group |
> | `groupDetails.headline` | string | The headline of the group |
> | `groupDetails.summary` | string | The summary of the group |
> | `groupDetails.avatarIcon` | string | URL of the group's small avatar |
> | `groupDetails.avatarMedium` | string | URL of the group's medium avatar |
> | `groupDetails.avatarFull` | string | URL of the group's full avatar |
> | `groupDetails.memberCount` | number | The number of members shown on the group page |
> | `groupDetails.membersInChat` | number | The number of members currently in the group chat |
> | `groupDetails.membersInGame` | number | The number of members currently in a game |
> | `groupDetails.membersOnline` | number | The number of members currently online |
> | `memberCount` | number | The number of entries the member list is paged over |
> | `totalPages` | number | The number of pages the member list spans |
> | `currentPage` | number | The page number of the returned page |
> | `startingMember` | number | The index of the first member on the returned page |
> | `members` | object | The members on the returned page |
> | `members.steamID64[]` | array | Array of the 64-bit SteamIDs of the members |
> | `nextPageLink` | string | URL of the next page; absent on the last page |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/memberslistxml/?xml=1
```
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><memberList>
<groupID64>103582791474397691</groupID64>
<groupDetails>
                <groupName><![CDATA[ՏteamKey.Trade]]></groupName>
                <groupURL><![CDATA[steamkeytrade]]></groupURL>
                <headline><![CDATA[]]></headline>
                <summary><![CDATA[No information given.]]></summary>
                <avatarIcon><![CDATA[https://avatars.fastly.steamstatic.com/df22a8c8fabb4bd96816b36c7e43af64c8ab52cb.jpg]]></avatarIcon>
                <avatarMedium><![CDATA[https://avatars.fastly.steamstatic.com/df22a8c8fabb4bd96816b36c7e43af64c8ab52cb_medium.jpg]]></avatarMedium>
                <avatarFull><![CDATA[https://avatars.fastly.steamstatic.com/df22a8c8fabb4bd96816b36c7e43af64c8ab52cb_full.jpg]]></avatarFull>
                <memberCount>116</memberCount>
                <membersInChat>11</membersInChat>
                <membersInGame>15</membersInGame>
                <membersOnline>46</membersOnline>
</groupDetails>
<memberCount>117</memberCount>
<totalPages>1</totalPages>
<currentPage>1</currentPage>
<startingMember>0</startingMember>
<members>
<steamID64>76561198042965266</steamID64>
<steamID64>76561198786103331</steamID64>
<steamID64>76561198093753361</steamID64>
...
</members>
</memberList>
```
