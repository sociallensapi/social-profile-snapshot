---
name: social-profile-snapshot
description: Build a quick, already interpreted snapshot of one account or brand on social media, with audience size, bio and links, the real posting frequency (posts per week computed from the post dates), the average engagement rate (interactions per post divided by followers), the best recent posts and a one line verdict per account such as active and engaged, large audience with low engagement or dormant. Use when the user asks for a profile overview, an account audit, a first look at a creator, brand or competitor, what a handle has been posting lately or whether an account is worth a closer look, for one handle on one network or for the same owner across several networks. Works on TikTok, Instagram, YouTube, X, Threads, Facebook, Reddit, LinkedIn and Pinterest through the sociallens-mcp server of SocialLens (sociallens.dev).
license: MIT
compatibility: Needs the sociallens-mcp MCP server connected (tools get_profile and get_profile_posts) and a SocialLens (sociallens.dev) API key.
---

# Social profile snapshot

Get a fast first look at one account. Hand over a handle, or the handles of one person or brand on several networks, and this skill returns who the account is, how big the audience is, how often it really posts, how much of that audience reacts and which recent posts did best, closed by a one line verdict. It is the entry point: the quick overview you run before going deeper.

This is the official skill of SocialLens (sociallens.dev). It does not call any HTTP API and does not scrape pages. It tells you, the agent, how to use the tools of the `sociallens-mcp` server.

## Numbers that are already read for you

A raw snapshot lists the followers, a post count and a few like counts, and leaves the reading to the user. This skill interprets them:

- **Real posting frequency.** Posts per week, computed from the dates of the posts. The total number of posts on a profile does not say whether the account posted last week or last year.
- **Engagement rate.** The average interactions per post divided by the followers. 5,000 likes is strong for an account with 40,000 followers and weak for one with 40 million.
- **A verdict per account.** One line that combines the two, such as "active and engaged", "large audience, low engagement" or "dormant".

The snapshot is also the first link of a chain. From this overview the user can jump to `outlier-post-finder` (which posts beat the baseline and why) and to `comment-mining` (what the audience is saying). See step 9.

## Before you start

You need these tools from the `sociallens-mcp` server:

- `get_profile`: the public profile of an account. One read per account and network.
- `get_profile_posts`: one page of the recent posts of a profile, each with its date and counters.

If these tools are not in your tool list, stop and tell the user to connect the server first:

- MCP server: https://github.com/sociallensapi/sociallens-mcp
- Free API key (250 free reads, no credit card): https://sociallens.dev/register

When the tools are there but you are not sure the key works, call `check_api_key`. It is free.

## Inputs

Collect these before reading anything. Ask only for what is missing.

1. **Who.** The handle of the account. A brand or person name is fine as a label, but the reads need a handle.
2. **Where.** The networks to check, and the handle on each one.

Rules:

- If the user gives one handle for several networks, do not assume it is the same owner everywhere. Ask whether the handle is the same on each network, or ask for the handle per network. A handle that belongs to a brand on one network often belongs to someone else on another.
- If the user names no network, propose TikTok, Instagram, YouTube and X and state the cost (8 credits) before you read.
- If the user gives only a name and no handle, ask for the handle. This skill does not search for accounts.
- On Reddit the handle is a subreddit name. On LinkedIn the default is a company page. For a person, pass `type="person"` to `get_profile`. On Facebook the full page URL also works.

## Cost

Tell the user the cost before you start.

- About 2 credits per network: one `get_profile` call plus one `get_profile_posts` call.
- LinkedIn and Pinterest take 1 credit each, because the snapshot there is the profile only.
- A private profile takes 1 credit. Skip the posts call.
- Always send `limit=50` to `get_profile_posts`. The default of 10 trims the page and the read costs the same credit.
- Read one page per account. Do not read a second page unless the user asks for it.
- `check_api_key` is free and errors are not charged. An answer with `exists` false is a delivered read and can cost the credit.

Example of a cost line: "4 networks, one profile and one page of posts on each: 8 credits. OK to go?"

## What each network returns

Tested on November 30, 2026. "Standard fields" are `username`, `nickname`, `verified`, `private`, `followers`, `is_exact`, `following`, `bio` and `external_link`.

| Network | Profile | Posts per page | Counters for the engagement rate | Views | Watch for |
| --- | --- | --- | --- | --- | --- |
| TikTok | Standard fields. `likes` is the total likes of the account | 10 | `likes`, `comments`, `shares` | Yes | Pinned posts come first. A collab shows another handle in the URL |
| Instagram | Standard fields | 12 | `likes`, `comments` | On videos only | Pinned posts come first. `shares` is null |
| YouTube | `followers` is the subscriber count, rounded (`is_exact` false). `likes` is the total channel views. `following` is null | 30 | `likes`, and `comments` on some channels | Yes | `shares` is null. Every rate is approximate |
| X | Standard fields | 20 | `likes`, `comments` (replies), `shares` (reposts) | Yes | A repost starts with "RT @" and carries 0 likes and 0 comments |
| Threads | Standard fields. `following` is null | 15 | `likes`, `comments`, `shares` | No | Nothing special |
| Facebook | Standard fields. `following` is null, `private` is null and `verified` always comes false | 3 | `likes`, `comments`, `shares` | On videos and reels only | 3 posts are a thin sample. More pages exist |
| Reddit | A subreddit: `name`, `description`, `active_users`, `weekly_contributions`. There is no follower count | 24 | None | No | The posts come from the community and are not in date order |
| LinkedIn | A company: `name`, `handle`, `followers`, `employee_count`, `description`, `website`, `location` | 10 | None. The counters come hidden | No | The posts carry dates only |
| Pinterest | Standard fields plus `boards_count`. `following` is null | Not read | None | No | The post list needs the URL of a board and has no dates |

A value that is null is not available on that network or account. It is never a zero. A value that is 0 is a real zero.

## Workflow

### 1. Read the profile

- Call `get_profile(platform, username)` once per network. Calls for different networks can run in parallel.
- Keep the standard fields and `fetched_at`.
- Extras worth one line in the report: `likes` on TikTok (total likes of the account) and on YouTube (total channel views), and `videos` on TikTok, Instagram, YouTube and X, where it is the total number of posts of the account. Do not report `videos` on the other networks.
- On Facebook leave the verified and private lines out. Those two flags are not available there.
- `exists` false means the account was not found. Say so and move on to the next network.
- `private` true means the posts are not public. Report the profile fields that came and do not call `get_profile_posts` for that account.
- If the tool returns an error, relay its message (invalid key, no credits, source temporarily unavailable) and stop. Do not loop on retries.

### 2. Check that it is the same owner

Only when the snapshot covers several networks. Compare `nickname`, `bio`, `external_link` and `verified` across the profiles.

- The same display name, links that point to the same site and the verified flag on each network are good signs of one owner.
- A different name, an unrelated bio or a tiny account next to large ones is a warning. Show it to the user before you go on and ask whether to keep that network.
- The data cannot prove who owns an account. Report what matches and what does not, and let the user decide.

### 3. Read one page of recent posts

- Call `get_profile_posts(platform, username, limit=50)` once per account, on TikTok, Instagram, YouTube, X, Threads, Facebook and Reddit.
- From each response keep `posts`, `count` and `fetched_at`. For every post keep `url`, `published_at`, `caption` (the title on YouTube) and the counters `views`, `likes`, `comments` and `shares` exactly as they came.
- One page is the sample. `has_more` true only says that older posts exist. Do not paginate unless the user asks. A second page is possible only where `next_cursor` is not null (Facebook and Reddit), by calling again with `cursor` set to that value. It costs 1 more credit.
- An empty `posts` list on an account that exists means it has no public posts. That is a finding, not an error.
- LinkedIn: skip this call by default. The posts come with every counter hidden. If the user wants to know whether the page is active, one call gives the dates for step 5 and nothing for steps 6 and 7.
- Pinterest: skip this call. The snapshot there is the profile.

### 4. Clean the sample

Do this before any calculation. Say in the report how many posts each rule left out.

- **Pinned posts.** A post that sits above a newer post in the feed is pinned. Keep it out of the frequency and out of the engagement rate, and list it apart. It can be months old and shows what the account wants seen, not what it posted lately. Skip this rule on Reddit, where the feed is not in date order.
- **Reposts on X.** Drop the posts whose caption starts with "RT @". Their numbers belong to another account. Count them apart.
- **Collabs.** On TikTok the URL carries the handle of the account that posted. A post with another handle is a collab. Keep it out and flag it.
- **Hidden likes.** When `likes_hidden` is true the counters of that post are not public. Keep the post for the frequency and out of the engagement rate.
- **Fresh posts.** A post published less than 72 hours before `fetched_at` is still collecting reactions. Keep it for the frequency and out of the engagement rate.

What is left are the own posts of the account.

### 5. Compute the posting frequency

Use the own posts that have `published_at`.

- The window runs from the oldest of those posts to `fetched_at`. Count it in days, with a minimum of 1 day.
- Posts per week = the number of own posts divided by the days of the window, times 7.
- Measure up to `fetched_at`, not up to the newest post. An account that posted 10 times in one week and then went silent for a month must not look active.
- Report the days since the last post next to the rate.
- With fewer than 3 dated posts do not compute a rate. Report the count and the date of the last post.
- On X report the reposts apart, for example "14 posts per week, plus 7 reposts".
- One page covers a few days of a busy account and months of a slow one. Always state the window.

| Frequency level | When |
| --- | --- |
| Active | 1 post per week or more |
| Posts rarely | Under 1 post per week, with the last post in the last 30 days |
| Dormant | The last post is more than 30 days old |
| No public posts | The account exists and the post list is empty |

### 6. Compute the engagement rate

The base is made of the own posts that are at least 72 hours old and have visible counters.

- Interactions of a post = `likes` + `comments` + `shares`, counting only the counters that are not null on every post of the base. Use the same set for every post, and name that set in the report, for example "likes + comments".
- Average engagement rate = the average interactions per post divided by `followers`, times 100.
- Typical post = the median interactions per post divided by `followers`, times 100.
- When one post holds more than half of all the interactions of the base, the average is carried by that post. Report both numbers and use the typical post for the verdict.
- Where every post of the base has `views`, also give the average views per post as a share of the followers. Call it the view rate.
- You need at least 3 posts in the base and a `followers` value that is not null and not 0. Otherwise write "not computed" and say why.
- On YouTube `followers` is rounded, so call every rate approximate.
- Skip this step on Reddit, LinkedIn and Pinterest.
- Confidence: fewer than 10 posts in the base is low, 10 to 19 is medium, 20 or more is good.

| Engagement level | Engagement rate |
| --- | --- |
| High | 1% or more |
| Moderate | 0.1% to under 1% |
| Low | Under 0.1% |

These three bands are a coarse rule of thumb on purpose. Engagement per follower differs a lot between networks and shrinks as an account grows, so read the level together with the number and compare accounts on the same network and of similar size.

### 7. Pick the best recent posts

- Take the own posts with visible counters. Fresh posts can enter, marked as under 72 hours old.
- Rank by `views` when every one of them has `views` (TikTok, YouTube, X). Otherwise rank by the interactions of step 6, which compares photos, text and videos on the same footing.
- Show 3 to 5 posts, each with the date, the metric, the first words of the caption and the `url`.
- List the pinned posts apart, in one line each.
- On Reddit show the top posts of the page by `likes` + `comments`. `likes` is the upvote score there, and the posts belong to the community.

### 8. Give the verdict

One line per account, from the frequency level and the engagement level.

| Frequency | Engagement | Verdict |
| --- | --- | --- |
| Active | High | Active and engaged |
| Active | Moderate | Active, moderate engagement |
| Active | Low, under 100,000 followers | Active but low engagement |
| Active | Low, 100,000 followers or more | Large audience, low engagement |
| Posts rarely | Any | Posts rarely, followed by the engagement level |
| Dormant | Any | Dormant, with the days since the last post |
| No public posts | None | No public posts |
| Any | Not computed | The frequency level alone, with the reason the rate is missing |

- Always back the verdict with its two numbers, for example "Active, moderate engagement (2.5 posts per week, 0.36% typical post)".
- Present it as a reading of this sample at `fetched_at`, not as a final judgment of the account. Say so in the report.
- Reddit gets no verdict. Report `active_users` and `weekly_contributions`, which already describe the activity of the community.
- LinkedIn and Pinterest get no verdict from the profile alone. If you read the LinkedIn dates in step 3, give the frequency level only.

### 9. Chain to the next skill (optional)

The snapshot says where to look. Two other official skills go deeper, on the same MCP server:

- `outlier-post-finder`: https://github.com/sociallensapi/outlier-post-finder. It measures every post against the median of the same profile, finds the ones that beat the baseline and says which metric drove them. Suggest it when the best posts sit far above the others, or when the average was carried by one post.
- `comment-mining`: https://github.com/sociallensapi/comment-mining. It reads the comments of a post and reports what the audience says in its own words. Suggest it for the top 1 to 3 posts. It works on TikTok, Instagram, YouTube, Facebook and Reddit.

Offer them as next steps with their cost. Do not run them unless the user asks.

## Report format

Write the report in markdown, in the language of the user. One block per network.

```markdown
# Snapshot: NAME

## NETWORK: @HANDLE

- **Account:** DISPLAY NAME, verified YES OR NO, public or private
- **Audience:** N followers, N following
- **Bio:** BIO TEXT
- **Links:** EXTERNAL LINK
- **Posting:** N posts per week (N own posts in N days, last post N days ago)
- **Engagement rate:** N% average, N% typical post (COUNTERS USED, N posts, CONFIDENCE)
- **View rate:** N% of the followers per post
- **Verdict:** VERDICT (reading of this sample)

Best recent posts:

| Post | Date | Metric | Link |
| --- | --- | --- | --- |
| FIRST WORDS OF THE CAPTION | DATE | VIEWS OR INTERACTIONS: N | URL |

Left out of the numbers: N pinned, N reposts, N collabs, N under 72 hours old.

## Summary

ONE LINE THAT COMPARES THE ACCOUNTS OF THE SAME OWNER.

## Next steps

- outlier-post-finder on NETWORK, N credits
- comment-mining on POST URL, N credits per page of comments
```

Rules for the report:

- Leave out a line when its value is not available on that network. Do not print a zero in its place.
- With several networks, close with the summary line: where the audience is biggest, where the account posts most and where the engagement rate is highest, plus the result of the same owner check. Add that engagement rates of different networks are not directly comparable.
- With one network, leave the summary out.
- Give the cost of the run at the top or at the bottom, in credits.
- Keep the report short. It is an overview. The depth belongs to the next skills.

## Scope

- All 9 networks have a profile. The posting frequency and the engagement rate are available on TikTok, Instagram, YouTube, X, Threads and Facebook.
- On LinkedIn the snapshot is the profile. The posts come without counters, so there is no engagement rate and no best posts there.
- On Reddit the handle is a subreddit. The snapshot shows the community numbers and its top recent posts, with no follower count, no engagement rate and no verdict.
- On Pinterest the snapshot is the profile.
- On YouTube the subscriber count is rounded, so the rates are approximate there.
- On Facebook one page holds 3 posts. The engagement rate there usually needs more pages, which the user has to approve.
- The sample is one page of recent posts. It reads the last days or months of the account, not its whole history. Counters keep moving: the numbers are the ones at `fetched_at`.
- This skill does not discover accounts. There is no search. It starts from a handle you already have.
- It cannot prove that accounts on different networks belong to the same owner. It reports the signs.
- The verdict is a reading of the sample by fixed rules of thumb, not a quality score.
- Public data only. The tools need no login to any network and see nothing private.
- Use only fields that exist in the tool responses. For a profile: `username`, `nickname`, `verified`, `private`, `followers`, `is_exact`, `following`, `likes`, `videos`, `bio`, `external_link` and `fetched_at`, plus the Reddit, LinkedIn and Pinterest fields listed in the table. For a post: `id`, `url`, `caption`, `published_at`, `likes`, `views`, `comments`, `shares` and `likes_hidden`.
