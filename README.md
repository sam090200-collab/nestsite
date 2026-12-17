# NestSite

**Renovation progress on jobsite photos, inside Jira.** Draw a box on a site photo and it becomes a Jira work zone with a crew, progress, dates and materials. Zones change colour as work moves, NestSite warns you before a zone falls behind, and everyone – site manager, crews and the home owner – works from the same Jira data.

Built on Atlassian Forge for **Codegeist 2026**.

## What it does

- **Photo progress map** – zones drawn on real jobsite photos, synced 1:1 with Jira work items and their status.
- **Early warning** – an *At risk* forecast from each zone's progress pace, knock-on delays between dependent zones, and the estimated cost of each delay.
- **Today's briefing** – what is behind, why, and what to order today.
- **Site Foreman (Rovo agent)** – 14 Rovo actions plus a reusable `site-standup` skill: ask what is late, update several zones in one sentence, send instructions to a crew or questions to the owner.
- **Atlassian MCP** – the same tools are exposed through the `rovo:mcp` module, so Claude and other MCP clients can use NestSite through `https://mcp.atlassian.com/forge/<appId>`.
- **Owner and crew links** – private, revocable links that need no Atlassian account. Owners read a plain-language update and answer questions; crews see only their own zones, report progress and upload photos. Both can copy their page into any AI assistant and paste its reply code back. Every write lands in Jira as comments, attachments and activity.

## Skill for your own agent

[`skills/site-standup/SKILL.md`](skills/site-standup/SKILL.md) is an open-source skill that any agent can load to run a jobsite stand-up with NestSite's MCP tools. Add it to your agent's skills folder and connect the NestSite MCP tools.

## Install

Use the installation link on the Codegeist submission page, then open any Jira project → **NestSite** tab → **Demo tools → Load demo**.

To use the MCP tools, a site admin turns them on at admin.atlassian.com → Apps → Sites → your site → Connected apps → NestSite → Tools.

## Privacy

NestSite runs entirely on Atlassian Forge; data stays in your Jira site and the app's Forge storage. See the [Privacy Policy](docs/PRIVACY.md) and [Terms of Service](docs/TERMS.md).

## License

[MIT](LICENSE)
