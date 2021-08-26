# Welcome
Welcome to the internal Steam Web API Documentation!

# About the wiki
Please, check out the [README.md](/Revadike/InternalSteamWebAPI/blob/master/README.md).

# Documentation

*Requires session to be authenticated / logged in to Steam

 * GET [/about/stats](/Revadike/InternalSteamWebAPI/wiki/Get-About-Stats)
 * GET [/actions/ajaxgetstorecategories](/Revadike/InternalSteamWebAPI/wiki/Get-Store-Categories)
 * GET [/actions/ajaxgetstoretags](/Revadike/InternalSteamWebAPI/wiki/Get-Store-Tags)
 * GET [/actions/ajaxresolveusers](/Revadike/InternalSteamWebAPI/wiki/Resolve-Users)
 * GET [/actions/EmoticonData](/Revadike/InternalSteamWebAPI/wiki/Get-Emoticon-Data)
 * GET [/actions/GameAvatars](/Revadike/InternalSteamWebAPI/wiki/Get-Game-Avatars)
 * GET [/actions/GetNotificationCounts](/Revadike/InternalSteamWebAPI/wiki/Get-Notification-Counts) ([*](#documentation))
 * GET [/actions/QueryLocations/:country/:region](/Revadike/InternalSteamWebAPI/wiki/Get-QueryLocations)
 * GET [/api/appdetails](/Revadike/InternalSteamWebAPI/wiki/Get-App-Details)
 * GET [/api/appuserdetails](/Revadike/InternalSteamWebAPI/wiki/Get-App-User-Details) ([*](#documentation))
 * GET [/api/featured](/Revadike/InternalSteamWebAPI/wiki/Get-Featured-Apps)
 * GET [/api/featuredcategories](/Revadike/InternalSteamWebAPI/wiki/Get-Featured-Categories)
 * GET [/api/libraryappdetails](/Revadike/InternalSteamWebAPI/wiki/Get-library-app-details)
 * GET [/api/messages](/Revadike/InternalSteamWebAPI/wiki/Get-Marketing-Messages)
 * GET [/api/packagedetails](/Revadike/InternalSteamWebAPI/wiki/Get-Package-Details)
 * GET [/api/salepage](/Revadike/InternalSteamWebAPI/wiki/Get-Sale-Page)
 * GET [/api/storesearch](/Revadike/InternalSteamWebAPI/wiki/Search-Store)
 * GET [/apphover/:appid](/Revadike/InternalSteamWebAPI/wiki/Get-App-Hover)
 * GET [/apphoverpublic/:appid](/Revadike/InternalSteamWebAPI/wiki/Get-App-Hover-Public)
 * GET /appreviewhistogram/:appid
 * GET /appreviews/:appid
 * GET /broadcast/ajaxcheckbroadcast
 * GET [/broadcast/ajaxgetappinfoforcap](/Revadike/InternalSteamWebAPI/wiki/Get-App-Info-For-Cap)
 * GET [/broadcast/ajaxgetbatchappcapsuleinfo](/Revadike/InternalSteamWebAPI/wiki/Get-Batch-App-Capsule)
 * GET /broadcast/ajaxgetpopularpartnerbroadcasts
 * GET /broadcast/ajaxgetstreamersforpage
 * GET [/broadcast/getbroadcastinfo](/Revadike/InternalSteamWebAPI/wiki/Get-Broadcast)
 * GET [/broadcast/getbroadcastmpd](/Revadike/InternalSteamWebAPI/wiki/Get-Broadcast-Status) ([*](#documentation))
 * GET [/broadcast/getbroadcastviewers](/Revadike/InternalSteamWebAPI/wiki/Get-Broadcast-Viewers)
 * GET [/broadcast/getchatinfo](/Revadike/InternalSteamWebAPI/wiki/Get-Broadcast-Chat)
 * GET [/cart/getcartstate](/Revadike/InternalSteamWebAPI/wiki/Get-Cart-State)
 * GET /comment/Clan/delete/:clanid
 * GET /comment/Clan/hideandreport/:clanid
 * GET /comment/Clan/post/:clanid
 * GET /comment/Clan/render/:clanid
 * GET /comment/ClanEvent/delete/:eventid
 * GET /comment/ClanEvent/hideandreport/:eventid
 * GET /comment/ClanEvent/post/:eventid
 * GET /comment/ClanEvent/render/:eventid
 * GET /comment/ForumTopic/delete/:groupid/:gidforum
 * GET /comment/ForumTopic/hideandreport/:groupid/:gidforum
 * GET /comment/ForumTopic/post/:groupid/:gidforum
 * GET /comment/ForumTopic/render/:groupid/:gidforum
 * GET /comment/Profile/delete/:steamid
 * GET /comment/Profile/hideandreport/:steamid
 * GET /comment/Profile/post/:steamid
 * GET [/comment/Profile/render/:steamid](/Revadike/InternalSteamWebAPI/wiki/Get-Profile-Comments)
 * GET /comment/PublishedFile_Public/delete/:steamid/:sharedfileid
 * GET /comment/PublishedFile_Public/hideandreport/:steamid/:sharedfileid
 * GET /comment/PublishedFile_Public/post/:steamid/:sharedfileid
 * GET /comment/PublishedFile_Public/render/:steamid/:sharedfileid
 * GET /comment/Recommendation/delete/:steamid/:appid
 * GET /comment/Recommendation/hideandreport/:steamid/:appid
 * GET /comment/Recommendation/post/:steamid/:appid
 * GET /comment/Recommendation/render/:steamid/:appid
 * GET /contenthub/querypaginated/tags/:tab/render
 * GET [/curator/:clanid/ajaxgetfilteredrecommendations](/Revadike/InternalSteamWebAPI/wiki/Get-Filtered-Recommendations)
 * GET /curators/ajaxgetcurators
 * GET /curators/ajaxgetmycuratorsalelists
 * GET /default/home_additional
 * GET [/dynamicstore/userdata](/Revadike/InternalSteamWebAPI/wiki/Get-Dynamic-Store-User-Data) ([*](#documentation))
 * GET /economy/emoticonhoverjson/:emoticon_name
 * GET /events/ajaxgetadjacentpartnerevents
 * GET /events/ajaxgetbesteventsforuser
 * GET /events/ajaxgetpartnerevent
 * GET /events/ajaxgetusereventcalendarrange
 * GET [/events/ajaxgeteventdetails](/Revadike/InternalSteamWebAPI/wiki/Get-Event-Details)
 * GET /forum/:owner/General/render/:gidfeature
 * GET [/gid/:groupid/ajaxgetpartnereventpermissions](/Revadike/InternalSteamWebAPI/wiki/Get-Partner-Event-Permissions) ([*](#documentation))
 * GET [/gid/:groupid/ajaxgetvanityandclanid/](/Revadike/InternalSteamWebAPI/wiki/Get-vanity-and-clanid)
 * GET /library/appcommunityfeed/:appid
 * GET [/market/itemordersactivity](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Item-Orders-Activity)
 * GET [/market/itemordershistogram](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Item-Orders-Histogram)
 * GET [/market/myhistory](/Revadike/InternalSteamWebAPI/wiki/Get-My-Market-History)
 * GET [/market/mylistings](/Revadike/InternalSteamWebAPI/wiki/Get-My-Market-Listings)
 * GET [/market/popular](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Popular)
 * GET [/market/priceoverview](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Price-Overview)
 * GET [/market/pricehistory](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Price-History)
 * GET [/market/recent](/Revadike/InternalSteamWebAPI/wiki/Get-Recent-Market-Listings)
 * GET [/market/search/render](/Revadike/InternalSteamWebAPI/wiki/Search-Market)
 * GET [/miniprofile/:accountid/json/](/Revadike/InternalSteamWebAPI/wiki/Get-miniprofile)
 * GET [/points/heroimage](/Revadike/InternalSteamWebAPI/wiki/Get-Hero-Image)
 * GET [/pointssummary/ajaxgetasyncconfig](/Revadike/InternalSteamWebAPI/wiki/Get-Points-Summary-Config) ([*](#documentation))
 * GET /profiles/:steamid/ajaxgetbadgeinfo/:appid ([*](#documentation))
 * GET [/profiles/:steamid/ajaxgroupinvite](/Revadike/InternalSteamWebAPI/wiki/Get-Groups)
 * GET /reservation/ajaxgetuserstate
 * GET [/sale/ajaxgetcategoriesbytag](/Revadike/InternalSteamWebAPI/wiki/Get-Categories-By-Tag)
 * GET [/saleaction/ajaxgetsaledynamicappquery](/Revadike/InternalSteamWebAPI/wiki/Get-Sale-Dynamic-App-Query)
 * GET /search/results
 * GET [/textfilter/ajaxgetcommunitypreferences](/Revadike/InternalSteamWebAPI/wiki/Get-Community-Preferences)
 * GET [/textfilter/ajaxgetfriendslist](/Revadike/InternalSteamWebAPI/wiki/Get-Friends-List)
 * GET [/textfilter/ajaxgettextfiltercustomwords](/Revadike/InternalSteamWebAPI/wiki/Get-Textfilter-Words)
 * GET [/textfilter/gettextfilterdictionary](/Revadike/InternalSteamWebAPI/wiki/Get-Textfilter-Dictionary)
 * GET [/updated/ajaxgetmyappsraw](/Revadike/InternalSteamWebAPI/wiki/Get-my-apps-raw) ([*](#documentation))
 * GET /userreviews/ajaxgetvotes
 * POST [/account/removelicense](/Revadike/InternalSteamWebAPI/wiki/Remove-Free-Package) ([*](#documentation))
 * POST /api/addtowishlist ([*](#documentation))
 * POST /api/removefromwishlist ([*](#documentation))
 * POST [/ajaxrequestplaytestaccess/:appid](/Revadike/InternalSteamWebAPI/wiki/Request-Playtest-Access) ([*](#documentation))
 * POST /friends/recommendgame ([*](#documentation))
 * POST [/checkout/addfreebundle/:bundleid](/Revadike/InternalSteamWebAPI/wiki/Request-Free-Bundle) ([*](#documentation))
 * POST [/checkout/addfreelicense/:packageid](/Revadike/InternalSteamWebAPI/wiki/Request-Free-Package) ([*](#documentation))
 * POST [/wizard/AjaxDoPackageRemove](/Revadike/InternalSteamWebAPI/wiki/Remove-Package) ([*](#documentation))
 * POST [/wizard/AjaxDoPackageRestore](/Revadike/InternalSteamWebAPI/wiki/Restore-Package) ([*](#documentation))

# About group & profiles endpoints
These endpoints may use the following URL variations:
 * Group: `/gid/:groupid/*`
    * Also accepts: `/groups/:vanity_url/*`, `/ogg/:appid/*` (if ogg), `/games/:vanity_url/*` (if ogg)
 * Profiles: `/profiles/:steamid/*`
    * Also accepts: `/id/:vanity_url/*` (if custom URL set), `/my/*` (if logged in)

# About HTTP methods
Some endpoints support multiple HTTP methods.
The displayed method is determined using the following priority order:
 1. `GET`
 2. `POST`