# GET /ajaxappreviews/:appid

Returns user reviews for the given app, in batches of 20.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/ajaxappreviews/:appid`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cursor` | string | No | Reviews are returned in batches of 20, so pass `*` for the first set, then the value of `cursor` from the response for the next set, etc. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `query_summary` | object | Summary information on all reviews of the app |
> | `query_summary.num_reviews` | number | Number of reviews returned in the response |
> | `query_summary.review_score` | number | Aggregate review score |
> | `query_summary.review_score_desc` | string | Aggregate review score description |
> | `query_summary.total_positive` | number | Total number of positive reviews |
> | `query_summary.total_negative` | number | Total number of negative reviews |
> | `query_summary.total_reviews` | number | Total number of all reviews |
> | `cursor` | string | Identifier of the next review page; pass it to the `cursor` query parameter |
> | `reviews[]` | array | The reviews |
> | `reviews[].recommendationid` | string | Recommendation ID |
> | `reviews[].author` | object | The review author |
> | `reviews[].author.steamid` | string | The 64-bit SteamID of the review author |
> | `reviews[].author.num_games_owned` | number | Number of games owned by the review author |
> | `reviews[].author.num_reviews` | number | Number of reviews published by the review author |
> | `reviews[].author.playtime_forever` | number | Total playtime of the review author |
> | `reviews[].author.playtime_last_two_weeks` | number | Playtime of the review author in the last two weeks |
> | `reviews[].author.playtime_at_review` | number | Playtime of the review author at the time of the review |
> | `reviews[].author.last_played` | number | Unix timestamp of the last time the review author started the reviewed game |
> | `reviews[].author.personaname` | string | The persona name of the review author |
> | `reviews[].author.persona_status` | string | The persona status of the review author |
> | `reviews[].author.profile_url` | string | URL of the review author's profile |
> | `reviews[].author.deck_playtime_at_review` | number | Playtime on Steam Deck of the review author at the time of the review |
> | `reviews[].author.avatar` | string | Hash of the review author's avatar |
> | `reviews[].language` | string | Language of the review |
> | `reviews[].review` | string | Review text |
> | `reviews[].timestamp_created` | number | Unix timestamp of the review creation |
> | `reviews[].timestamp_updated` | number | Unix timestamp of the review update |
> | `reviews[].voted_up` | boolean | Whether the review gave the reviewed game an upvote |
> | `reviews[].votes_up` | number | Number of upvotes for the review |
> | `reviews[].votes_funny` | number | Number of funny votes for the review |
> | `reviews[].weighted_vote_score` | string | Helpfulness score as a percentage weight |
> | `reviews[].comment_count` | number | Number of comments on the review |
> | `reviews[].steam_purchase` | boolean | Whether the reviewer bought the game on Steam |
> | `reviews[].received_for_free` | boolean | Whether the reviewer received the game for free |
> | `reviews[].written_during_early_access` | boolean | Whether the review was written during Early Access |
> | `reviews[].primarily_steam_deck` | boolean | Whether the review was written primarily on Steam Deck |
> | `reviews[].refunded` | boolean | Whether the reviewer refunded the game |
> | `reviews[].location` | string | The reviewer's location |
> | `reviews[].reactions[]` | array | The reactions to the review |
> | `reviews[].reactions[].reaction_type` | number | The numeric reaction type |
> | `reviews[].reactions[].count` | number | The number of reactions of this type |
> | `cAppRecommendationCount` | number | The total number of recommendations for the app |
> | `rgReviewTags[]` | array | The review tags (empty in the observed response) |

## Example
```
GET https://store.steampowered.com/ajaxappreviews/440
```
```json
{
    "success": 1,
    "query_summary": {
        "num_reviews": 20,
        "review_score": 6,
        "review_score_desc": "Mostly Positive",
        "total_positive": 21227,
        "total_negative": 6381,
        "total_reviews": 27608
    },
    "cursor": "AoIFQFaAAAAAAAB48e6EBw==",
    "reviews": [
        {
            "recommendationid": "236692607",
            "author": {
                "steamid": "76561198254027512",
                "num_games_owned": 795,
                "num_reviews": 49,
                "playtime_forever": 166983,
                "playtime_last_two_weeks": 0,
                "playtime_at_review": 166983,
                "last_played": 1790942344,
                "personaname": "Punished \"Venom\" Penguin",
                "persona_status": "online",
                "profile_url": "https://steamcommunity.com/id/PenguinSucksAtTF2/",
                "deck_playtime_at_review": 295,
                "avatar": "763ee547334a678f567dd665777b90f84bf61e64"
            },
            "language": "english",
            "review": "Adding Wutville was a humiliation ritual, and now we have Trainsawlaser as an official map just in case you actually thought Valve or the community still cared at all about this game for some ♥♥♥♥♥♥♥ reason. (You can have some integrity and say NO to Valve ffs.)\n\nStill no MVM update and the Christmas update is going to add even more shitty maps no one wants to play.\n\nI started playing this game in 2015 and that was really LATE into it's active lifespan, Watching it rot because Valve outsourced everything to the \"Community\" while imposing next to no standards on quality for the last 10 years is heartbreaking.\n\nI miss seeing sprays, I miss hearing F2Ps, I miss community servers and projects that were not run by someone trying to make up for either a lack of family and friends in their life or penis size, and most importantly I miss my friends who cut their losses long ago and quit playing before it got this bad.\n\nThe new players deserve better from Valve and the Community.",
            "timestamp_created": 1790943951,
            "timestamp_updated": 1791276959,
            "voted_up": false,
            "votes_up": 93,
            "votes_funny": 16,
            "weighted_vote_score": "0.6814447641372681",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "refunded": false,
            "location": "",
            "reactions": [
                {
                    "reaction_type": 31,
                    "count": 3
                },
                {
                    "reaction_type": 32,
                    "count": 1
                }
            ]
        },
        {
            "recommendationid": "236941396",
            "author": {
                "steamid": "76561199426521761",
                "num_games_owned": 0,
                "num_reviews": 25,
                "playtime_forever": 36749,
                "playtime_last_two_weeks": 74,
                "playtime_at_review": 36674,
                "last_played": 1791360081,
                "personaname": "boogerwhoop",
                "persona_status": "offline",
                "profile_url": "https://steamcommunity.com/id/probioticyoghurt/",
                "avatar": "0700a59922f0637b6c3c577f8b8ab6c2ead2d2a1"
            },
            "language": "english",
            "review": "valve is neglecting this game\n\n-Every update shatters the casual matchmaker, because Valve refuses to just give it up and remove it\n-They shovel community made slop down the case openers' gullets like pigs at a trough, and make Millions of dollars by literally doing nothing but sitting on the bloated dead bodies of their videogames. All the while doing the bare minimum to keep the game running.\n-Cosmetics, Maps, Warpaints, and Hats, even bugfixes are entirely made by the community, some of which don't even play TF2, nor care about the original look and style of the game.\n-The bot issue that many people had to deal with for nearly a decade.\n-Nearly 200 maps in the current pool, half of which nobody really plays.\n-MyM has completely broken what this game used to be, then that backfired and Valve threw up their arms and left it to die while profiting from it's funeral. (-pretty neato update)\n\n\nI love this game, and it's unfortunate to see how so many people are blind to valve's laziness and sloth when it comes to all of their games, all the while making Millions of dollars from TF2 alone by not doing a single thing. \n\nValve is not a small indie company where mistakes can happen, they instead willingly let their players go through the mistreatment of their titles all while making Billions of dollars in estimated revenue every year for doing sub-bare minimum work",
            "timestamp_created": 1791173483,
            "timestamp_updated": 1791173517,
            "voted_up": false,
            "votes_up": 44,
            "votes_funny": 3,
            "weighted_vote_score": "0.6677342653274536",
            "comment_count": 0,
            "steam_purchase": true,
            "received_for_free": false,
            "written_during_early_access": false,
            "primarily_steam_deck": false,
            "refunded": false,
            "location": "",
            "reactions": [
                {
                    "reaction_type": 31,
                    "count": 3
                },
                {
                    "reaction_type": 28,
                    "count": 2
                },
                {
                    "reaction_type": 32,
                    "count": 1
                }
            ]
        }
    ],
    "cAppRecommendationCount": 163,
    "rgReviewTags": []
}
```
