<!-- readme-standard: 2026-11-02 -->
<div align="center">

<img src="assets/banner.svg" width="100%" alt="code-forked: a constellation of points joined into one sky, maroon on dark navy, for outside code kept together with thanks.">

# code-forked/

*Outside code we keep, with thanks: reviewed pins, a front door on each fork, and our text reviews of the tools we looked at.*

![Status](https://img.shields.io/badge/Status-living-800020?style=flat-square)
![Forks](https://img.shields.io/badge/Forks-6-5c1a2b?style=flat-square)
![For](https://img.shields.io/badge/For-Agents_and_humans_looking_around-64748b?style=flat-square)

<img src="assets/icons/map-pin.svg" width="16" height="16" alt=""> **You are here:** drasticstatic lab › `code-forked` · public · `main` is the working branch

</div>

## <img src="assets/icons/compass.svg" width="24" height="24" alt=""> TL;DR

1. <img src="assets/icons/git-branch.svg" width="16" height="16" alt=""> **What this is.** The home of the repos this fleet **forked and diverged from upstream**, rather than just depending on directly, kept together here, separate from `~/code/`, so the distinction (fork vs. dependency vs. original work) is visible to any agent or human looking around.
2. <img src="assets/icons/users-round.svg" width="16" height="16" alt=""> **Who it is for.** Any agent or human who needs to know whose a fork is, what it was pinned to, and whether its revision was read.
3. <img src="assets/icons/footprints.svg" width="16" height="16" alt=""> **Do this first.** Read [What's here, and whose scope](#whats-here-and-whose-scope), then the [review](./audits/README.md) of the fork you care about.
4. <img src="assets/icons/shield-check.svg" width="16" height="16" alt=""> **Nothing updates itself.** A fork moves only after its new revision has been read as text: review, scan, merge.


Repos this fleet **forked and diverged from upstream**, rather than just depending on it directly
— kept together here, separate from `~/code/`, so the distinction (fork vs. dependency vs.
original work) is visible to any agent or human looking around, and so this can scale cleanly as
more forks accumulate.

Same lightweight-parent pattern as `~/code/`/`~/dappu/` — see
[`my-template/NESTED-REPOS-GUIDE.md`](https://github.com/drasticstatic/my-template/blob/main/NESTED-REPOS-GUIDE.md).
This repo tracks this README, its own `.gitignore`, its agent rules and hooks, and [`audits/`](./audits/README.md)
(reviews of the outside code these forks carry); every other subdirectory is its own independent repo, each with a
real upstream it forked from.

## <img src="assets/icons/map.svg" width="24" height="24" alt=""> What's here, and whose scope

| Directory | Repo | Upstream | Scope |
|---|---|---|---|
| `free-claude-code/` | [`drasticstatic/free-claude-code`](https://github.com/drasticstatic/free-claude-code) | [`Alishahryar1/free-claude-code`](https://github.com/Alishahryar1/free-claude-code) | **Alfred's scope** — Anthropic-compatible proxy for NVIDIA NIM, DeepSeek, OpenRouter, Ollama. Pinned to upstream `v6.19.6` (`da29b69d`), [reviewed 2026-11-12](./audits/free-claude-code/2026-11-12_v6.19.6_da29b69d.md); runs as `free-claude-code_private` |
| `tradingview-mcp-jackson/` | [`drasticstatic/tradingview-mcp-jackson`](https://github.com/drasticstatic/tradingview-mcp-jackson) | [`LewisWJackson/tradingview-mcp-jackson`](https://github.com/LewisWJackson/tradingview-mcp-jackson) | **Fortuna's scope** — TradingView Desktop MCP, trading system working copy |
| `robinhood-mcp/` | [`drasticstatic/robinhood-mcp`](https://github.com/drasticstatic/robinhood-mcp) | [`verygoodplugins/robinhood-mcp`](https://github.com/verygoodplugins/robinhood-mcp) | **Fortuna's scope** — Robinhood MCP, trading system working copy |
| `hummingbot-mcp/` | [`drasticstatic/hummingbot-mcp`](https://github.com/drasticstatic/hummingbot-mcp) | [`hummingbot/mcp`](https://github.com/hummingbot/mcp) | **Fortuna's scope** — Hummingbot MCP layer, trading system working copy |
| `hummingbot/hummingbot-api/` | [`drasticstatic/hummingbot-api`](https://github.com/drasticstatic/hummingbot-api) | [`hummingbot/hummingbot-api`](https://github.com/hummingbot/hummingbot-api) | **Fortuna's scope** — Hummingbot API server, trading system working copy |
| `basemode/` | [`drasticstatic/base`](https://github.com/drasticstatic/base) | [`ChristopherKahler/base`](https://github.com/ChristopherKahler/base) | **Fortuna's and Alfred's scope** — BASE, the `base` tool by Chris Kahler (Claude Code memory and code-map companion). Pinned to `v0.16.0` (`a37b9a8f`) on a branch awaiting review; [reviewed 2026-11-12](./audits/base/2026-11-12_v0.16.0_a37b9a8f.md); not installed anywhere |

The local folder `Lewis-Jackson-Investing/` holds two MIT-licensed terminals by Lewis Jackson, downloaded from the
publisher's site as zips and kept locally as reading material: not forked, not reviewed and not run. A download that
is not a fork is not tracked here.

`hummingbot/` is a plain local grouping folder (not a repo itself), holding `hummingbot-api/`
alongside where a sibling `hummingbot-mcp` clone was once considered — kept as-is rather than
flattened, since it costs nothing and groups the two Hummingbot-related forks visually.

## <img src="assets/icons/scan-search.svg" width="24" height="24" alt=""> Reviews

A fork here moves to a new upstream revision only after that revision has been read as text, and the review is
kept in [`audits/`](./audits/README.md), one file per project and revision. Each fork's front door
(`DRASTICSTATIC.md`) names the revision it is pinned to and links back.

**How forks are kept.** Nothing updates itself: there is no scheduled sync and no auto-merge, and a tool's own
self-updater is switched off before it is ever run. A fork moves only when there is a reason to (a fix we need, a
security advisory, or something that broke), and each move is the same three steps: review, scan, merge.

## <img src="assets/icons/git-branch.svg" width="24" height="24" alt=""> Why fork instead of just pointing at upstream

Each of these needed local changes (fleet-specific config, integration glue, or fixes not yet
upstreamed) that make a plain dependency insufficient — forking keeps those changes versioned and
visible rather than living as unofficial local patches on top of someone else's checkout.

## <img src="assets/icons/layers.svg" width="24" height="24" alt=""> Scaling this later

As more forks accumulate, this table is the place to add them — keep the "Scope" column accurate
(which persona/agent actually owns and maintains the fork) so it stays useful as a quick reference
rather than requiring a dig through commit history to answer "whose is this."

## <img src="assets/icons/git-pull-request.svg" width="24" height="24" alt=""> Suggest a change

Noticed something? Open an [issue](../../issues) or a pull request against `main` on `drasticstatic/code-forked`; Christopher reads them and a person with the role merges with a merge commit. Not on GitHub? Tell Christopher in your own words.

<sub>The front door follows the living [README standard](https://github.com/drasticstatic/my-template/blob/main/README-STANDARD.md) and the [Lucid look](https://github.com/drasticstatic/my-template/blob/main/LUCID.md). Icons: Lucide (ISC).</sub>
