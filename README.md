# dsh-chime-scheduler

DeepSeek Harness plugin for [Chime Scheduler](https://schedule.getchime.co/?utm_source=dsh_market&utm_medium=directory&utm_campaign=scheduler_listings), the free social media scheduler. Write, schedule, publish, edit and delete posts on LinkedIn, X, Facebook Pages, Instagram, TikTok, Threads, YouTube, Pinterest, Google Business Profile, Bluesky, Mastodon, WordPress, Ghost, Hashnode, Dev.to, Slack, Discord, Telegram, Nostr and Lemmy from the agent, with images and video.

Free forever on every network except X (5 cents a post, because X charges apps for every post). No channel limit, no API key. For 5 channels, Buffer costs $30 a month, Postiz $29 and Sprout Social $99 (list prices for 1 user, billed monthly, checked 11 Dec 2026).

It registers Chime Scheduler's hosted MCP server (`https://schedule.getchime.co/mcp`, Streamable HTTP, OAuth with dynamic client registration) with DeepSeek Harness's MCP manager and adds a **Chime Scheduler account** section to the Plugins page. You connect from the Plugins page and sign in in your browser; the first time you post to a network, the agent gives you a link to connect it.

## Install

```sh
dsh plugin --profile web add "github:wednesday-solutions/dsh-chime-scheduler"
```

Restart `dsh web`, open **Plugins → Chime Scheduler**, click **Connect Chime Scheduler** and sign in. Authorization completes in a browser on the computer running DSH.

## Use

Ask in plain words, for example:

- "Write a post about our launch and schedule it for Tuesday at 9am on LinkedIn and X."
- "Turn this into a thread on X and Bluesky."
- "What's scheduled this week?"
- "Move Thursday's post to Friday morning."

The agent confirms the exact local time before scheduling, and asks before it publishes or deletes a live post. Tools appear as `mcp__chime_scheduler__*`.

## Configure

Override on the `chime-scheduler` row of your profile's `cordis.patch.yml`:

| Field | Default | Meaning |
|---|---|---|
| `url` | `https://schedule.getchime.co/mcp` | MCP endpoint |
| `toolLoading` | `on-demand` | `eager` sends every tool to each agent |

## Links

- Chime Scheduler docs and other AI apps: https://github.com/wednesday-solutions/chime-scheduler
- Help: https://schedule.getchime.co/help
- Privacy: https://schedule.getchime.co/privacy
- Support: support@getchime.co

Made by [Wednesday](https://www.wednesday.is).
