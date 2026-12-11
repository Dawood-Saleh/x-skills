# x-skills

[العربية](README.md)

x-fxembed is an AI agent skill that reads X (formerly Twitter) through the free FxEmbed API and builds links that preview properly in Discord and Telegram. Read-only, no login, no API key.

It is written in the open `SKILL.md` format ([Agent Skills](https://agentskills.io)), so it works with any tool that supports that format, including Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf and Goose. You can also run its script directly with Python, no agent needed.

## What it does

- Read a single post from its link, including quotes, replies, polls and community notes.
- Unroll a full thread and fetch its replies.
- Pull direct links to the photos, videos and GIFs in any post.
- Show any account's profile and its recent posts, media and articles.
- Search posts and accounts, and list trends.
- Translate a post into another language.
- Build fixed links (fxtwitter.com, fixupx.com) that embed fully in Discord and Telegram, including Telegram Instant View.
- RSS and Atom feeds for any X or Bluesky account.

## Install

### Any agent (easiest)

With the [skills](https://github.com/vercel-labs/skills) CLI, which detects the agents you have installed and puts the skill in the right folder for each (needs Node.js):

```bash
npx skills add EngDawood/x-skills          # in your project
npx skills add EngDawood/x-skills -g       # for all projects
npx skills add EngDawood/x-skills -a codex # for one agent
```

### Claude Code plugin

```
/plugin marketplace add EngDawood/x-skills
/plugin install dawood-skills@dawood-skills
```

### Manually

Copy `skills/x-fxembed` into your tool's skills folder:

| Tool | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` |

### No agent

`skills/x-fxembed/scripts/fx.py` runs on its own with Python 3 and the standard library only (commands below).

## Usage

Once installed, send your agent an x.com or twitter.com link and ask, for example:

- "What does this post say?"
- "Unroll this thread"
- "Give me the video links from this post"
- "Make this link embed properly in Discord"

Or run the bundled script directly:

```bash
S=skills/x-fxembed/scripts/fx.py
python3 -I $S status https://x.com/jack/status/20     # one post
python3 -I $S thread 20                               # post plus its thread
python3 -I $S conversation 20 --ranking recency       # thread plus replies
python3 -I $S links https://x.com/user/status/123     # media links only
python3 -I $S profile @jack --about                   # profile
python3 -I $S statuses id:12 --count 20               # recent posts
python3 -I $S search "from:jack cloudflare" --feed top
python3 -I $S trends --count 10
```

Other commands: `media`, `followers`, `following`, `articles`, `reposts`, `quotes`, `search-users`, `typeahead`. Add `--lang es` to translate, and pass the previous response's `cursor.bottom` as `--cursor` for the next page.

## Embed links for Discord and Telegram

Change only the domain:

| Goal | Rewrite |
|---|---|
| twitter.com link | `fxtwitter.com` |
| x.com link | `fixupx.com` |
| Direct image or video file | `d.` prefix |
| Translate the post | append `/en`, `/ar`, ... |
| Text only | `t.` prefix |
| Telegram Instant View | `i.` prefix |

Example: `https://x.com/u/status/1` becomes `https://d.fixupx.com/u/status/1/photo/2`.

The full table is in [SKILL.md](skills/x-fxembed/SKILL.md).

## RSS feeds

```
https://fxtwitter.com/{handle}/feed.xml        # RSS
https://fxtwitter.com/{handle}/feed.atom.xml   # Atom
https://fxtwitter.com/{handle}/media.xml       # media only
```

## Limits

- Read-only: it cannot post, like or DM, and cannot see protected accounts.
- Search is unreliable upstream and can return empty even when matches exist.
- The service is community run and not affiliated with X Corp, so it can break when X changes things. Status: [status.fxtwitter.com](https://status.fxtwitter.com/).
- Rate limit: 1000 requests per minute per IP.

## Repository layout

```
.claude-plugin/          plugin and marketplace manifests
skills/x-fxembed/
  SKILL.md               skill instructions
  references/api.md      API endpoints and fields
  scripts/fx.py          read-only command-line helper
```

## Credits

Built on [FxEmbed](https://github.com/FxEmbed/FxEmbed) and its docs at [docs.fxembed.com](https://docs.fxembed.com).
