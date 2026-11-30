# social-profile-snapshot

Agent skill that gives a quick, already interpreted snapshot of one account: audience, real posting frequency, engagement rate, best recent posts and a one line verdict.

Official skill of SocialLens (sociallens.dev). Get a free API key (250 free reads, no credit card): https://sociallens.dev/register

It runs on top of the official MCP server: https://github.com/sociallensapi/sociallens-mcp

## What it does

Give your AI agent a handle, or the handles of one person or brand on several networks. The skill tells the agent how to:

- read the profile with the `get_profile` tool: followers, following, bio, link, verified and private flags
- read one page of recent posts with `get_profile_posts`
- compute the real posting frequency, in posts per week, from the dates of the posts
- compute the engagement rate: the average interactions per post divided by the followers
- pick the 3 to 5 best recent posts, with their links
- close each account with a verdict such as "active and engaged", "large audience, low engagement" or "dormant"
- check the signs that the accounts on different networks belong to the same owner

You get the numbers already read, not a list of raw counters.

Networks: TikTok, Instagram, YouTube, X, Threads and Facebook with the full snapshot. Reddit, LinkedIn and Pinterest with the profile (see Scope).

## Example

Real run on the public NASA accounts on November 30, 2026. 4 networks, 8 credits. Every rule of the skill is applied.

| Network | Followers | Posting | Engagement rate | Verdict |
| --- | --- | --- | --- | --- |
| TikTok | 2,262,520 | 2.5 posts per week, last post 9 days ago | 1.18% average, 0.36% typical post | Active, moderate engagement |
| Instagram | 104,249,861 | 6.1 posts per week, last post today | 0.37% average, 0.18% typical post | Active, moderate engagement |
| YouTube | about 15,100,000 | 1.1 videos per week, last video 6 days ago | about 0.05% | Large audience, low engagement |
| X | 92,050,874 | 14.0 posts per week, plus 7 reposts | 0.009% average, 0.006% typical post | Large audience, low engagement |

How the rules shaped those numbers:

- TikTok: 1 pinned post and 1 collab posted by another account were left out, which leaves 8 own posts in 22 days. One video ("Special delivery: the Moon.", Nov 7, 1,096,719 views) holds 63% of the interactions, so the verdict uses the typical post, not the average. The average video is seen by 13% of the followers. Low confidence (8 posts).
- Instagram: 3 pinned posts were left out and 2 posts under 72 hours old stayed out of the rate. The rate uses likes + comments over 7 posts. One post holds 57% of the interactions, so the verdict uses the typical post. Low confidence.
- YouTube: 30 videos in 193 days. This channel sends no comment counts, so the rate uses likes only, and the subscriber count is rounded, so it is approximate. Good confidence (30 videos).
- X: 7 reposts were left out of the 20 posts on the page, and 3 posts under 72 hours old stayed out of the rate. Medium confidence (10 posts).

Summary line of that run: same display name and verified flag on the 4 networks, and every profile links to nasa.gov. The biggest audience is on Instagram, the account posts most on X and the highest engagement rate is on TikTok. Rates of different networks are not directly comparable.

Each verdict is a reading of that sample by fixed rules of thumb, not a quality score.

## Install

1. Install and connect the MCP server. The steps for Claude Code, Cursor and other clients are in its README: https://github.com/sociallensapi/sociallens-mcp
2. Copy this folder into the skills folder of your agent. The folder must be named `social-profile-snapshot` and hold the `SKILL.md` file.

| Agent | All your projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/social-profile-snapshot/` | `.claude/skills/social-profile-snapshot/` |
| Cursor | `~/.cursor/skills/social-profile-snapshot/` | `.cursor/skills/social-profile-snapshot/` |
| Codex | `~/.agents/skills/social-profile-snapshot/` | `.agents/skills/social-profile-snapshot/` |

Any other agent that reads `SKILL.md` files works the same way: put the folder where that agent looks for skills.

The API key stays in the config of the MCP server, in the `SOCIALLENS_API_KEY` environment variable. This skill holds no key and makes no HTTP call.

## Use

Ask your agent in plain language:

- "Give me a snapshot of nasa on TikTok."
- "What has HANDLE been posting lately on Instagram, and is it worth following up?"
- "Audit this brand on TikTok, Instagram, YouTube and X. The handle is the same on all four."

## What you get

A short markdown report with one block per network:

- the account: display name, verified and private flags, followers, following, bio and link
- **Posting**: posts per week, the window it was measured on and the days since the last post
- **Engagement rate**: the average and the typical post, with the counters that went into it
- **Verdict**: one line, backed by its two numbers
- **Best recent posts**: 3 to 5 links with their metric
- with several networks, a summary line that compares the accounts of the same owner

## Cost

- About 2 credits per network: 1 for the profile and 1 for the page of posts.
- LinkedIn, Pinterest and private profiles take 1 credit.
- The agent tells you the cost before it runs and reads one page per account unless you ask for more.
- A new account starts with 250 free reads.

## Scope

- The full snapshot works on TikTok, Instagram, YouTube, X, Threads and Facebook.
- LinkedIn: the profile only. The posts come without counters.
- Reddit: the handle is a subreddit. You get the community numbers and its top recent posts, with no engagement rate and no verdict.
- Pinterest: the profile only.
- YouTube publishes rounded subscriber counts, so the rates are approximate there.
- Facebook returns 3 posts per page, so the engagement rate there usually needs more pages.
- The skill does not discover accounts. There is no search: it starts from a handle you already have.
- It cannot prove that two accounts belong to the same owner. It reports the signs.
- Public data only. No login to any social network.

## Works with the other skills

The snapshot is the starting point. Two other official skills go deeper on the same MCP server:

- outlier-post-finder, to find the posts that beat the account's own baseline and what drove them: https://github.com/sociallensapi/outlier-post-finder
- comment-mining, to read what the audience says under the best posts: https://github.com/sociallensapi/comment-mining

## Links

- MCP server: https://github.com/sociallensapi/sociallens-mcp
- Setup guide for the MCP server: https://sociallens.dev/blog/social-media-mcp-server-ai-agent-data

Full guide: https://sociallens.dev/blog/social-media-profile-analysis-ai-agent
- More guides: https://sociallens.dev/blog

## License

MIT. See the LICENSE file.
