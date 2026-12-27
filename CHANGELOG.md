# Changelog

All notable changes to the Chainstack MCP server are documented here. Subscribe to this repo (Watch → Releases) to get notified.

## 2026-12-27

**Support for the 2026-07-28 MCP protocol, and `contact_chainstack` removed**

- The server now works with clients that use the 2026-07-28 version of the MCP protocol, which has no sessions. Clients on earlier versions keep working, and you don't need to change your setup.
- `contact_chainstack` is removed. Your agent now gives you the right link and offers to draft the message for you:
  - Support: https://support.chainstack.com/hc/en-us/requests/new
  - Sales and custom requests: https://chainstack.com/contact/
  - Feature requests: https://ideas.chainstack.com, or [an issue in this repo](https://github.com/chainstacklabs/mcp-server/issues/new) for the MCP server
- If you installed the skill, update it: earlier versions still tell your agent to call the removed tool (skill v1.9).

## 2026-12-02

**Readable region names, and Trader Nodes retired**

- Node regions now have names. `list_nodes` and `get_node` return `region_name` alongside `region`, and `get_deployment_options` names the Global regions: `global1` is "Worldwide — Chainstack Global Network", `global2` is "Worldwide — Chainstack Partner Network".
- Trader Nodes retired on December 1, 2026 and are no longer offered as a deploy target. `node_tier` still reports "Trader" for nodes you already have (skill v1.8).

## 2026-10-26

**Dedicated Nodes labeled correctly, deploys go to Global Nodes**

- `node_tier` now reports "Dedicated" for Dedicated Nodes. Previously it came from the node's provider alone, so Dedicated Nodes showed as "Trader" or "Global". This applies to:
  - `get_node`
  - `list_nodes`
  - `update_node`
- The server instructions, the `create_node` description and the `chainstack` skill now tell agents to deploy Global Nodes (`node_tier` "Global" in `get_deployment_options`). They no longer recommend Trader Nodes, and existing Trader Nodes still show as "Trader".
- `create_node` no longer asks your agent to confirm a region first, since Global Nodes are load-balanced across regions.
- The skill's deploy example now uses the `network` value the API returns, `ethereum-mainnet`, instead of "Mainnet" (skill v1.7).

## 2026-10-23

**Tool titles and explicit annotation hints**

- Every tool now has a human-readable title, such as "Create node" or "Search Chainstack docs". Clients that display titles, such as VS Code, show it instead of the raw tool name.
- Every tool now sets all four MCP annotation hints explicitly: `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint`. `idempotentHint` is new: `true` for reads, updates and deletes, and `false` for creates, `contact_chainstack` and `request_testnet_funds`.
- Tools that only return Chainstack-authored content (`get_deployment_options`, `search_docs`, `get_doc_page`, `get_platform_status`, `get_chainstack_pricing`) are now closed-world (`openWorldHint: false`). VS Code no longer asks you to review their results before your agent sees them.
- Tools that return project, node or organization data, and every tool that changes something, stay open-world, so clients keep their review and approval prompts for them.
- No change to tool names, inputs or outputs.

## 2026-10-12

**Complete project lists, region names, clearer faucet responses**

- `list_projects` now returns every project in organizations with more than 100. Previously the second page repeated the first, so the first 100 projects came back twice and the rest were missing.
- `get_deployment_options` adds `region_name`, the city for each region code (`lon2` → London), so your agent can match a location without guessing codes. Trader cloud IDs are no longer hardcoded in the server instructions or the skill; they come from `get_deployment_options`.
- `request_testnet_funds` adds a `note` to a successful response: the funds were sent, the transaction can take a minute to confirm, and calling again for the same network will be refused. Agents were calling again before the balance updated and hitting the cooldown.
- The faucet cooldown is now described correctly: one top-up per network every 24 hours, refused if the same organization or the same address already got funds on that network. Other networks have separate cooldowns.
- The `chainstack` skill is updated to match (skill v1.6.1).

## 2026-10-11

**Node access rules: limit who can call your nodes**

- Five new tools manage a node's [access rules](https://docs.chainstack.com/docs/access-rules), which restrict who can call the node's endpoints by client IP address or by the browser's `Origin` header:
  - `list_node_access_rules` — list a node's rules, with a note on what they currently enforce
  - `create_node_access_rule` — add an `ip` or `origin` rule, and optionally activate it in the same call; if an identical rule exists, it's returned instead of a duplicate
  - `update_node_access_rule` — change a rule's value, or activate or deactivate it
  - `delete_node_access_rule` — delete a rule
  - `set_node_access_rules_status` — activate or deactivate every rule on a node at once
- Access rules work on Global Nodes and need a paid plan; the Developer plan can't create them. New rules start deactivated and do nothing until activated.
- When IP and origin rules are both active, a request must pass both: an allowed IP **and** an allowed `Origin`. An active origin rule blocks every request without an `Origin` header (servers, scripts, `curl`), even from an allowed IP.
- An IP rule takes one IPv4 or IPv6 address; CIDR ranges aren't supported. An origin rule takes a host name such as `app.example.com` or `*.example.com`, without a scheme or path.
- Server instructions and every tool description now fit within Claude Code's 2,048-character limit, so Claude Code shows them in full.
- Validation errors from the Chainstack API now name the rejected field and the reason. Values you submitted appear as `<value>` in the error text, so they aren't recorded in the server's error tracking.
- The `chainstack` skill adds a "Restrict node access" workflow (skill v1.6).

## 2026-10-06

**Dependency refresh, 30-minute idle sessions, more memory headroom**

- Dependencies re-locked on the FastMCP 3.x line: FastMCP 3.4.8, MCP Python SDK 1.30.0, Starlette 1.7.0, plus updated transitive packages (PyJWT, cryptography, AnyIO, python-multipart, Authlib, pydantic-settings, idna, urllib3). This resolves every open dependency security advisory for the server.
- Idle MCP sessions are now closed after 30 minutes of inactivity (the MCP SDK default). A client that resumes a stale session receives `404` and should re-initialize; Claude Code, Cursor, Codex and other spec-compliant clients do this automatically.
- Server memory limits raised to reduce restarts under heavy traffic.
- No new tools, no change to how you call existing ones.

## 2026-07-27

**Testnet faucet: Robinhood Chain testnet added, Scroll Sepolia removed**

- `request_testnet_funds` now supports **Robinhood Chain testnet** — request with `network="robinhood"` (tops up to 1 ETH). Common aliases resolve automatically: `robinhood-chain`, `robinhood-testnet`, `robinhood-chain-testnet` → `robinhood`.
- **Scroll Sepolia** (`scroll-sepolia-testnet`) is retired from the faucet, so it's no longer a supported network — the tool returns a clean error listing the current networks.
- Still 12 supported testnets; this is a 1-for-1 swap.

## 2026-07-23

**Testnet faucet: supported networks advertised, aliases accepted**

- `request_testnet_funds` now publishes its supported testnets as a schema `enum`, so your agent picks a valid network id up front instead of guessing — testnet requests land on the first try instead of failing on a wrong-network name.
- Common near-miss spellings are accepted and normalized to the canonical id (`ethereum-sepolia` → `sepolia`, `base-sepolia` → `base`, `solana-devnet` → `solana`, underscores → hyphens), so a slightly-off name still delivers the funds.
- Supported testnets: `sepolia`, `hoodi`, `base`, `amoy`, `bnb-testnet`, `zksync-testnet`, `scroll-sepolia-testnet`, `hyperevm`, `plasma`, `monad`, `ton`, `solana` (Solana devnet).
- No new tool, and no change to how you call it.

## 2026-07-06

**Alchemy migration: usage read via the Alchemy CLI**

- Migrating from Alchemy now reads your usage programmatically through the [Alchemy CLI](https://www.alchemy.com/docs/alchemy-cli) (`alchemy --json usage summary`). It returns your 30-day spend and compute-unit volume, which feeds the Chainstack savings estimate.
- The `chainstack` skill's "Migrate from another provider" workflow updated to use it (skill v1.4). No new tool.

## 2026-06-02

**Migrate to Chainstack from another RPC provider**

- Ask your agent to move a project to Chainstack from another RPC provider — QuickNode, Alchemy, or any other — and it now runs the full migration: it fetches the `migrate-to-chainstack-with-ai` runbook, scans your project for non-Chainstack endpoints, estimates your equivalent Chainstack cost and savings, and repoints your endpoints after you approve.
- Savings are computed from the live `get_chainstack_pricing` snapshot (which already carries the QuickNode/Alchemy → Request Unit conversion multipliers) — no hardcoded pricing.
- QuickNode usage is read automatically via its Admin API (`/v0/usage/rpc`); Alchemy or any other provider without a usage API is read from a dashboard screenshot or the numbers you provide.
- The `chainstack` skill adds a "Migrate from another provider" workflow (skill v1.3).
- No new tool — this reuses the existing docs, pricing, and deployment tools.

## 2026-05-28

**Typed output schemas for every tool**

- Every Chainstack MCP tool now publishes a typed [`outputSchema`](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#output-schema) describing the fields it returns — e.g. `Project` declares `id`, `name`, `description`, `networks` (int), `created_at`, `creator`; `Node` carries typed `https_endpoint`, `wss_endpoint`, `api_namespaces`, `cloud`, `blockchain`. Agents consuming MCP structured output can extract data without guessing at field names.
- List-returning tools (`list_projects`, `list_nodes`, `get_deployment_options`, `search_docs`) now emit `structuredContent` alongside the existing text content — additive change. Clients that ignored it before keep working unchanged.
- No behavior change to existing tool calls. All 18 tools verified end-to-end against the live Chainstack API.

## 2026-05-22

**Google Antigravity 2.0 support**

- All three Google Antigravity surfaces — **Antigravity CLI** (the new `agy` terminal tool), **Antigravity** (the standalone desktop app), and **Antigravity IDE** — are now explicitly listed as supported on the [discovery page at mcp.chainstack.com](https://mcp.chainstack.com/) — in the skill install table, the install example, and the MCP registration block. All three share the same `~/.gemini/antigravity/mcp_config.json` config file and the same `~/.agents/skills/chainstack/` skill directory.
- Gemini CLI users — heads up: Google [announced](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) at I/O 2026 that Gemini CLI is being retired on 2026-06-18 in favor of Antigravity CLI. Both are already supported with separate setup blocks on the discovery page; the migration is mostly seamless because they share the same MCP config path.

## 2026-05-12

**Safer tool execution + accurate server identity**

- Every Chainstack MCP tool now advertises standard [MCP tool annotations](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) (`readOnlyHint`, `destructiveHint`, `openWorldHint`). Compatible clients (ChatGPT, Claude Code, Cursor, Windsurf) use these to skip confirmation prompts on read-only calls (docs search, status, pricing) and require explicit user approval on writes and deletes (creating/updating/deleting projects and nodes, sending contact messages, requesting testnet funds).
- `serverInfo.version` on the MCP `initialize` handshake now reports the actual Chainstack release version (e.g. `1.8.1`) instead of the underlying FastMCP library version. Surfaces in Claude Code, Codex, Cursor, Windsurf, Gemini CLI, GitHub Copilot, Antigravity, Claude.ai, and ChatGPT — wherever the connected MCP server's identity is shown.

## 2026-04-27

**Pi coding agent support + clearer tool description**

- [Pi](https://pi.dev/) coding agent users can now install the Chainstack skill: `curl -o ~/.agents/skills/chainstack/SKILL.md https://mcp.chainstack.com/skill`. All MCP server tools work via Pi's bash and the public HTTP endpoint.
- Pi uses the Skill route only — Pi [rejects MCP servers by design](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/). The discovery page at `mcp.chainstack.com` now flags this so Pi users skip the wrong setup path.
- Discovery page description now mentions pricing and testnet funds. Agents reading `mcp.chainstack.com` see the full tool surface: deploy and manage blockchain nodes, search protocol docs and RPC references, check platform status, get pricing, request testnet funds, and reach Chainstack's team.

## 2026-04-20

**New tool: `get_chainstack_pricing`**

- Ask your agent anything about Chainstack pricing and get an answer grounded in live data — no guessing, no stale quotes.
- Covers plan tiers (Developer through Enterprise + Pay As You Go), the feature matrix, add-on pricing (Unlimited Node, Yellowstone gRPC, Warp transactions), and the full per-chain dedicated-node catalog (~87 user-orderable SKUs with regions, hardware flavors, hourly and monthly USD prices).
- Regions come with a slug → city legend (`sgp1` → Singapore, `fra1` → Frankfurt, etc.).
- No API key required. Every call fetches fresh from the public pricing sources — the server holds zero hardcoded pricing data, so changes on chainstack.com show up immediately.
- Example prompts: *"I expect 50M RU/month and need archive data — which plan fits?"*, *"How much is a dedicated Ethereum archive node in London?"*, *"Pro + Unlimited Node 250 RPS + 1000 Warp transactions — total monthly?"*

## 2026-04-18

**New tool: `request_testnet_funds`**

- Top up testnet addresses with gas for EVM, Solana, or TON development — directly from your agent.
- 12 networks: Ethereum Sepolia, Ethereum Hoodi, Base Sepolia, Polygon Amoy, BNB testnet, zkSync Sepolia, Scroll Sepolia, HyperEVM testnet, Plasma testnet, Monad testnet, TON testnet, Solana devnet.
- The faucet tops an address **up to the per-network cap** — it doesn't send a fixed amount. If the address is already at the cap, the call fails.
- API key required. Rate-limiting is tracked per organization (24h cooldown).
- On cooldown, the error includes `nextFaucetAvailable` (ISO 8601) so agents can tell you exactly when to retry.

## 2026-04-15

**New tool: `contact_chainstack`**

- Reach out to Chainstack directly from your agent for anything — sales, support, or general questions.
- No API key required. Agent asks for confirmation before sending; PII is redacted from server logs.

## 2026-04-09

**Chainstack MCP server is live at `mcp.chainstack.com`**

- 15 tools: search_docs, get_doc_page, get_platform_status, get_organization, get_deployment_options, list_projects, create_project, get_project, update_project, delete_project, list_nodes, get_node, create_node, update_node, delete_node
- Public tools (no auth): docs search, doc page fetch, platform status
- Authenticated tools (API key): node and project management
- Agent-readable discovery page at `/` — type `get mcp.chainstack.com` into any agent to get started
- Two integration paths: skill install (lean context) or MCP registration (tools always in context)
- Configs for Claude Code, Codex, Cursor, Windsurf, Gemini CLI, GitHub Copilot, Antigravity, Claude.ai, ChatGPT
- Skill file at `/skill` for on-demand usage without MCP registration
- Streamable HTTP transport
