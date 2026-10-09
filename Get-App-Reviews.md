# GET /appreviews/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/appreviews/:appid`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cursor` | string | No | reviews are returned in batches of 20, so pass "*" for the first set, then the value of "cursor" that was returned in the response for the next set, etc. Note that cursor values may contain characters that need to be URLEncoded for use in the querystring. |
> | `json` | string | No | 1 – true, returns the response in the JSON format<br>0 – false, returns the response as JSON with HTML fields. |
> | `day_range` | string | No | range from now to n days ago to look for helpful reviews. Only applicable for the “all” filter. Maximum value is 365. |
> | `start_date` | string | No | unix timestamp marking the earliest time to include or exclude reviews. See `date_range_type`. |
> | `end_date` | string | No | unix timestamp marking the latest time to include or exclude reviews. See `date_range_type`. |
> | `date_range_type` | string | No | include – include only reviews between `start_date` and `end_date`<br>exclude – exclude all reviews between `start_date` and `end_date`<br>all – (default) include all reviews irrespective of time. Ignores `start_date` and `end_date`. |
> | `filter` | string | No | recent – sorted by creation time<br>updated – sorted by last updated time<br>all – sorted by helpfulness, with sliding windows based on day_range parameter, will always find results to return.<br>summary – (default) sorted by helpfulness, strictly returns 10 reviews without paging (ignores `num_per_page`), represents the summary score by including reviews based on the proportion of positive to negative votes (see the corresponding [blog article](https://steamcommunity.com/games/593110/announcements/detail/2666556941788470579))<br><br>If paging through the reviews with cursor then choose either the recent option or the updated option to eventually receive an empty response list. |
> | `language` | string | No | Comma-seperated list of review languages. Reviews written in a different language will be filted out. See https://partner.steamgames.com/documentation/languages (and use the API language code list) or pass “all” for all reviews |
> | `l` | string | No | Language. If specified, it will return language data for the requested language. Does not change the language filter for reviews, but changes the language of language data provided by Steam. |
> | `review_type` | string | No | all – all reviews (default)<br>positive – only positive reviews<br>negative – only negative reviews |
> | `purchase_type` | string | No | all – all reviews<br>non_steam_purchase – reviews written by users who did not pay for the product on Steam<br>steam – reviews written by users who paid for the product on Steam (default) |
> | `playtime_filter_min` | string | No | minimum number of hours of time that reviewers need to have played a game, otherwise they are filtered out and are not returned in this API. Pass 0 to ignore minimum playtime. |
> | `playtime_filter_max` | string | No | maximum number of hours of time that reviewers need to have played a game, otherwise they are filtered out and are not returned in this API. Pass 0 to ignore maximum playtime. |
> | `filter_offtopic_activity` | string | No | by default, off-topic reviews (aka "Review Bombs") are filtered out and are not returned in this API. Pass 0 to include them. |
> | `summary_num_positive_reviews` | string | No | `TODO` |
> | `summary_num_reviews` | string | No | `TODO` |
> | `num_per_page` | string | No | by default, up to 20 reviews will be returned. More reviews can be returned based on this parameter (with a maximum of 100 reviews) |
> | `use_review_quality` | string | No | by default, not informative reviews are filtered out by the [New Helpfulness System](https://store.steampowered.com/news/app/593110/view/4326355263805583415). Pass 0 to include them. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Query status code<br>1 – Successful<br>2 – Not successful |
> | `query_summary` | object | Summary information on all reviews on the given appid |
> | `query_summary.num_reviews` | number | Number of reviews returned in the response |
> | `query_summary.review_score` | number | Aggregate review score |
> | `query_summary.review_score_desc` | string | Aggregate review score description |
> | `query_summary.total_positive` | number | Total number of positive reviews |
> | `query_summary.total_negative` | number | Total number of negative reviews |
> | `query_summary.total_reviews` | number | Total number of all reviews |
> | `reviews[]` | array | Data on the review |
> | `reviews[].recommendationid` | string | Recommendation ID |
> | `reviews[].author` | object | Data on the review author |
> | `reviews[].author.steamid` | string | Steam ID64 of the review author |
> | `reviews[].author.num_games_owned` | number | Number of owned games of the review author |
> | `reviews[].author.num_reviews` | number | Number of published reviews by the review author |
> | `reviews[].author.playtime_forever` | number | Total playtime of the review author |
> | `reviews[].author.playtime_last_two_weeks` | number | Playtime of the review author in the last two weeks |
> | `reviews[].author.playtime_at_review` | number | Playtime of the review author at the time of the review |
> | `reviews[].author.last_played` | number | Unix timestamp of the last time the review author has started the reviewed game |
> | `reviews[].language` | string | Language of the review |
> | `reviews[].review` | string | Review text |
> | `reviews[].timestamp_created` | number | Unix timestamp of the review creation |
> | `reviews[].timestamp_updated` | number | Unix timestamp of the review update |
> | `reviews[].voted_up` | boolean | Whether the review has given the reviewed game an upvote |
> | `reviews[].votes_up` | number | Number of upvotes for the review |
> | `reviews[].votes_funny` | number | Number of funny votes for the review |
> | `reviews[].weighted_vote_score` | string | Helpfulness score as a percentage weight where scores closer to one are deemed more helpful and scores closer to 0 less helpful, see the corresponding [blog article](https://steamcommunity.com/games/593110/announcements/detail/2666556941788470579) |
> | `reviews[].comment_count` | number | Number of comments on the review |
> | `reviews[].steam_purchase` | boolean | Whether the reviewer bought the game on Steam |
> | `reviews[].received_for_free` | boolean | Whether the reviewer received the game for free |
> | `reviews[].written_during_early_access` | boolean | Whether the review was written during Early Access |
> | `cursor` | string | Identifier of a review page. Pass this to the `cursor` argument of the query to retrieve the next page. Useful for iterating through reviews if the demanded number of reviews exceeds `num_per_page`. If `filter` is "summary", this value is always `*`. |

## Example
```
GET https://store.steampowered.com/appreviews/440?cursor=*&json=1&day_range=30&start_date=-1&end_date=-1&date_range_type=all&filter=summary&language=english%2Cdutch&l=english&review_type=all&purchase_type=all&playtime_filter_min=0&playtime_filter_max=0&filter_offtopic_activity=0&summary_num_positive_reviews=25938&summary_num_reviews=28651
```
```json
{
    "success": 1,
    "query_summary": {
        "num_reviews": 10,
        "review_score": 8,
        "review_score_desc": "Very Positive",
        "total_positive": 672753,
        "total_negative": 74338,
        "total_reviews": 747091
    },
    "reviews": [
        {
            "recommendationid": "234973533",
            "author": {
                "steamid": "76561198722353745",
                "personaname": "Bread Knight",
                "persona_status": "online",
                "profile_url": "https://steamcommunity.com/profiles/76561198722353745/",
                "num_games_owned": 0,
                "num_reviews": 2,
                "playtime_forever": 19186,
                "playtime_last_two_weeks": 2571,
                "playtime_at_review": 12689,
                "last_played": 1791565450,
                "avatar": "354e3b484e0c515a94bf5b05bca518e023356f24"
            },
            "language": "english",
            "review": "i am bird and like to give sandvich to people who are nice and pretty. it is funny game\n\n\n\n\nps: how do i get to sorce film maker",
            "timestamp_created": 1789088565,
            "timestamp_updated": 1789088565,
            "voted_up": true,
            "votes_up": 59,
            "votes_funny": 17,
            "weighted_vote_score": "0.79540020227432251",
            "comment_count": 4,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": [
                {
                    "reaction_type": 26,
                    "count": 1
                },
                {
                    "reaction_type": 35,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "234992366",
            "author": {
                "steamid": "76561199547629631",
                "personaname": "MENTO",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/id/-Mento-/",
                "num_games_owned": 400,
                "num_reviews": 130,
                "playtime_forever": 311,
                "playtime_last_two_weeks": 0,
                "playtime_at_review": 311,
                "last_played": 1786722808,
                "avatar": "a0699ff2390554095dc1180202727f4d58b09eff"
            },
            "language": "english",
            "review": "TF2 is chaotic hilarious and insanely fun—but the bots matchmaking and endless updates can be a pain Still the gameplay is so good that I keep coming back Classic for a reason",
            "timestamp_created": 1789113056,
            "timestamp_updated": 1789113056,
            "voted_up": true,
            "votes_up": 35,
            "votes_funny": 10,
            "weighted_vote_score": "0.721990346908569336",
            "comment_count": 2,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": [
                {
                    "reaction_type": 34,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "236692607",
            "author": {
                "steamid": "76561198254027512",
                "personaname": "Punished \"Venom\" Penguin",
                "persona_status": "in-game",
                "profile_url": "https://steamcommunity.com/id/PenguinSucksAtTF2/",
                "num_games_owned": 794,
                "num_reviews": 49,
                "playtime_forever": 166983,
                "playtime_last_two_weeks": 7,
                "playtime_at_review": 166983,
                "deck_playtime_at_review": 295,
                "last_played": 1790942344,
                "avatar": "763ee547334a678f567dd665777b90f84bf61e64"
            },
            "language": "english",
            "review": "Adding Wutville was a humiliation ritual, and now we have Trainsawlaser as an official map just in case you actually thought Valve or the community still cared at all about this game for some ♥♥♥♥♥♥♥ reason. (You can have some integrity and say NO to Valve ffs.)\n\nStill no MVM update and the Christmas update is going to add even more ♥♥♥♥♥♥ maps no one wants to play.\n\nI started playing this game in 2015 and that was really LATE into it's active lifespan, Watching it rot because Valve outsourced everything to the \"Community\" while imposing next to no standards on quality for the last 10 years is heartbreaking.\n\nI miss seeing sprays, I miss hearing F2Ps, I miss community servers and projects that were not run by someone trying to make up for either a lack of family and friends in their life or penis size, and most importantly I miss my friends who cut their losses long ago and quit playing before it got this bad.\n\nThe new players deserve better from Valve and the Community.",
            "timestamp_created": 1790943951,
            "timestamp_updated": 1791276959,
            "voted_up": false,
            "votes_up": 48,
            "votes_funny": 5,
            "weighted_vote_score": "0.679188191890716553",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": [
                {
                    "reaction_type": 31,
                    "count": 2
                },
                {
                    "reaction_type": 32,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "235417877",
            "author": {
                "steamid": "76561199341700933",
                "personaname": "Air_Destroyer",
                "persona_status": "online",
                "profile_url": "https://steamcommunity.com/profiles/76561199341700933/",
                "num_games_owned": 3,
                "num_reviews": 1,
                "playtime_forever": 77212,
                "playtime_last_two_weeks": 3694,
                "playtime_at_review": 70846,
                "last_played": 1791566268,
                "avatar": "2838543bebb8f47815ffc00297ac8ca378b74c8e"
            },
            "language": "english",
            "review": "Awesome game and fun to play. Only thing that is missing is updates but its still good.",
            "timestamp_created": 1789586608,
            "timestamp_updated": 1789586608,
            "voted_up": true,
            "votes_up": 19,
            "votes_funny": 2,
            "weighted_vote_score": "0.655671179294586182",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": [
                {
                    "reaction_type": 24,
                    "count": 1
                },
                {
                    "reaction_type": 31,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "234961956",
            "author": {
                "steamid": "76561199489696430",
                "personaname": "lcumbsbottom_82",
                "persona_status": "online",
                "profile_url": "https://steamcommunity.com/profiles/76561199489696430/",
                "num_games_owned": 0,
                "num_reviews": 13,
                "playtime_forever": 8659,
                "playtime_last_two_weeks": 108,
                "playtime_at_review": 7324,
                "last_played": 1791513782,
                "avatar": "4e6e7386a89d215ad3e69279433fe7e10e26761d"
            },
            "language": "english",
            "review": "What an amazing game. Sure hope Valve doesn't stop updating it.",
            "timestamp_created": 1789076723,
            "timestamp_updated": 1789076723,
            "voted_up": true,
            "votes_up": 17,
            "votes_funny": 40,
            "weighted_vote_score": "0.631517708301544189",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": []
        },
        {
            "recommendationid": "236278128",
            "author": {
                "steamid": "76561198095495104",
                "personaname": "Grassy",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/id/greengrassbluesky/",
                "num_games_owned": 85,
                "num_reviews": 32,
                "playtime_forever": 6964,
                "playtime_last_two_weeks": 4179,
                "playtime_at_review": 2784,
                "last_played": 1791484058,
                "avatar": "f54e09a2ad267e529d11c813ba43c5f85e8230a8"
            },
            "language": "english",
            "review": "A classic, and also one of the best multiplayer games I have ever played, the classes are all very different from one another and you can always learn something new.",
            "timestamp_created": 1790463462,
            "timestamp_updated": 1790463462,
            "voted_up": true,
            "votes_up": 9,
            "votes_funny": 1,
            "weighted_vote_score": "0.594926357269287109",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": []
        },
        {
            "recommendationid": "235624665",
            "author": {
                "steamid": "76561198196756887",
                "personaname": "VoiceKrizal (OLD)",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/profiles/76561198196756887/",
                "num_games_owned": 5,
                "num_reviews": 1,
                "playtime_forever": 19686,
                "playtime_last_two_weeks": 129,
                "playtime_at_review": 19365,
                "last_played": 1791319239,
                "avatar": "8bd75708171cf58f999b13d6f9173f69e988ef37"
            },
            "language": "english",
            "review": "Team Fortress 2 is a timeless, chaotic masterpiece (free MvM in casual included)",
            "timestamp_created": 1789837509,
            "timestamp_updated": 1789837509,
            "voted_up": true,
            "votes_up": 12,
            "votes_funny": 2,
            "weighted_vote_score": "0.583057820796966553",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": []
        },
        {
            "recommendationid": "236750896",
            "author": {
                "steamid": "76561198658032412",
                "personaname": "CharmBreaker96",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/id/CharmBreaker96/",
                "num_games_owned": 0,
                "num_reviews": 1,
                "playtime_forever": 494,
                "playtime_last_two_weeks": 494,
                "playtime_at_review": 73,
                "last_played": 1791466397,
                "avatar": "9a20d142b47d819201071a3e61da7fccc9020abb"
            },
            "language": "english",
            "review": "I just started playing and I was called the N word during my first match. 10/10.",
            "timestamp_created": 1790999268,
            "timestamp_updated": 1790999268,
            "voted_up": true,
            "votes_up": 6,
            "votes_funny": 11,
            "weighted_vote_score": "0.568624973297119141",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": [
                {
                    "reaction_type": 28,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "236006058",
            "author": {
                "steamid": "76561198164374701",
                "personaname": "DefinitelyKenji",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/profiles/76561198164374701/",
                "num_games_owned": 0,
                "num_reviews": 1,
                "playtime_forever": 81707,
                "playtime_last_two_weeks": 1225,
                "playtime_at_review": 80421,
                "last_played": 1791560279,
                "avatar": "74dd9729d4656aa56decdc65407b6891c51a688a"
            },
            "language": "english",
            "review": "It's been 10 years with this big W game even I met some imbiciles in the game, overall 100000/10. Thank you Valve for creating this masterpiece. Much much much and much appreciate with y'all hardwork and dedication on this game.",
            "timestamp_created": 1790229543,
            "timestamp_updated": 1790229543,
            "voted_up": true,
            "votes_up": 10,
            "votes_funny": 2,
            "weighted_vote_score": "0.567915081977844238",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": []
        },
        {
            "recommendationid": "237246708",
            "author": {
                "steamid": "76561198708009195",
                "personaname": "BROKENTERMINAL3000",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/profiles/76561198708009195/",
                "num_games_owned": 0,
                "num_reviews": 1,
                "playtime_forever": 73721,
                "playtime_last_two_weeks": 15176,
                "playtime_at_review": 73358,
                "last_played": 1791565870,
                "avatar": "1502f96efa6c4d308a49a4d3b95cac04245295ce"
            },
            "language": "english",
            "review": "GREAT GAME i love making maps and playing them with others if you like Halloween it also has it's own Halloween mode",
            "timestamp_created": 1791504820,
            "timestamp_updated": 1791504820,
            "voted_up": true,
            "votes_up": 2,
            "votes_funny": 0,
            "weighted_vote_score": "0.539406359195709229",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "refunded": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "app_release_date": "1191999600",
            "reactions": []
        }
    ],
    "cursor": "*"
}
```