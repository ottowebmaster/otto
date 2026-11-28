# Submissions Julius clicks

Do not submit a store form until the legal pages are fixed and the production OAuth allowlist from webby PR 681 is live. Reviewers will bounce a listing that points at a terms page with `[Effective Date]` still in it.

Checked https://ottowebmaster.com/legal/privacy-policy and https://ottowebmaster.com/legal/terms on 28 Nov 2026. Both still show `[Effective Date]`. Terms still has a `[confirm: …]` billing sentence. Privacy still has `[confirm: covered by this policy]`.

No webby pull request was opened in this packaging pass. PR [#681](https://github.com/IslaIntel/webby/pull/681) is already merged to `staging` (28 Nov 2026). It is not on production until a staging to main promotion.

## Org name

The GitHub org is [ottowebmaster](https://github.com/ottowebmaster). Renaming it to `otto` is not possible: https://github.com/otto is an existing user account. The hub repo is named `otto` instead.

## OAuth callbacks

Already allowed on staging by PR 681, so no new allowlist PR:

- Cursor, Grok Bot, Claude, ChatGPT, Gemini CLI loopback (`/oauth/callback`), and Google Connected Apps prefixes.
- Grok Build's documented loopback `http://127.0.0.1:8080/callback` (any port on `http://127.0.0.1/callback` or `localhost` is already accepted).
- Codex's default `http://127.0.0.1/callback` (port-agnostic, path exactly `/callback`).

Not added, because the docs do not give one exact URI and a guessed prefix would widen Dynamic Client Registration:

- VS Code's guide says to allow `http://127.0.0.1:33418` and `https://vscode.dev/redirect`. The first has no path. Our loopback rule requires `/callback`, so a bare port 33418 is refused. `https://vscode.dev/redirect` is also the install-link host (`/redirect/mcp/install`), not only an OAuth callback. Capture one real registration from VS Code before allowlisting a path.
- Codex appends a callback id (`http://127.0.0.1/callback/<id>`) when the server does not advertise issuer identification. That id is derived from the MCP URL. It is not a fixed official URI. Confirm Otto's metadata advertises `authorization_response_iss_parameter_supported` before treating this as a gap. If it does, Codex can use the stable `/callback` that is already allowed.

## Ready / not ready

| Surface | Official URL | Ready? |
|---|---|---|
| Cursor + Grok Bot listing | https://cursor.com/marketplace/publish and https://x.ai/bot/marketplace/submit-a-plugin | Repo ready. Not ready to submit until production OAuth is live and legal pages are fixed. Terms: https://cursor.com/marketplace-publisher-terms. Docs: https://cursor.com/docs/reference/plugins. Category: Marketing. Point the form at `https://github.com/ottowebmaster/cursor-plugin` or this hub, as the form asks. |
| Claude connector | https://claude.com/docs/connectors/building/submission then https://claude.ai/directory/manage | Not ready. Needs production, legal pages, and tool annotations (`title`, `readOnlyHint`, `destructiveHint`) on every MCP tool. Escalations: mcp-review@anthropic.com. |
| Claude plugin bundle | https://claude.com/docs/plugins/submit | Repo ready to validate (`claude plugin validate .` in this repo). Not ready to go live until the repo is public (it is) and legal pages are fixed. Marketplace name is `otto`, not `otto-content-skills`. |
| ChatGPT / OpenAI directory | https://developers.openai.com/plugins/deploy/submission and https://platform.openai.com/plugins | Not ready. Needs IslaIntel business verification, `api.apps.write`, a plugin ZIP (MCP and skills together on the first upload), and reviewer access typed into the dashboard, not this repo. Allowlist already includes `https://platform.openai.com/apps-manage/oauth` in PR 681. |
| Gemini CLI gallery | https://geminicli.com/docs/extensions/releasing/ | Repo ready once this pass tags `v0.1.0` and sets the topic `gemini-cli-extension` on `ottowebmaster/gemini-cli-extension`. No form. Crawler is daily. Install: `gemini extensions install https://github.com/ottowebmaster/gemini-cli-extension`. |
| Google Connected Apps | https://developers.google.com/connected-apps/mcp and interest form https://connected.google.com/console/help/?apply | Not ready. After access: category (cannot change later), MCP connection, 512×512 icon (`assets/logo-512.png` is a scale-up of the 192 icon; prefer the real art if design has a 512 master), description under 30 words, at least 3 capabilities, at least 3 example prompts, terms, privacy, MCP URL. Domain verification file at `https://otto.islaintel.com/.well-known/google-connected-apps` waits for Julius's token. Do not invent a token. Consumer paste fallback: https://support.google.com/gemini/answer/17209137. |
| Grok Build catalog | https://github.com/xai-org/plugin-marketplace | Not submitted. Fork, add one remote entry, pin the full 40-char SHA of tag `v0.1.0` on `ottowebmaster/grok-plugin` (`git ls-remote https://github.com/ottowebmaster/grok-plugin.git refs/tags/v0.1.0`), regenerate `plugin-index.json`, run their validators. Do not vendor a fork of the catalog under our org. Example shape: `source.source` = `url`, `source.url` = `https://github.com/ottowebmaster/grok-plugin.git`, `source.sha` = `83a2f88c22293a8a428bb4943bf275c62d3fbc04` (the `v0.1.0` commit). `keywords` and `domains` must be brand-scoped (`otto`, `ottowebmaster.com`), not generic words like `api`. |
| Official MCP Registry | schema https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json | Manifests are in this repo. Not published. `com.ottowebmaster/mcp` needs DNS / domain auth for ottowebmaster.com. `io.github.ottowebmaster/mcp` publishes from `.github/workflows/publish-mcp-registry.yml` (`workflow_dispatch`) after the org authorizes GitHub OIDC. Do not run it until then. |
| Glama | https://glama.ai | Optional. `glama.json` lists maintainer `JuliusRWash`. Not submitted. |
| VS Code install | badge in the Copilot repo | Ready as an install link. A VSIX is not required. OAuth from Copilot may fail until the VS Code redirect above is captured and allowlisted. |
| Workspace Marketplace connectors | https://workspace.google.com/marketplace/category/connectors | Later. Not a submission this round. |

## DevOps still open

- Promote staging to production so PR 681's redirect allowlist is what the listings call. Listings must use `https://otto.islaintel.com/api/mcp`, not staging.
- Fix the legal placeholders before any store form.
- After Julius has the Google verification token, serve it at `https://otto.islaintel.com/.well-known/google-connected-apps` with HTTP 200 and no redirect.
- Publish the MCP Registry names as above.
- Optional later: `mcp.ottowebmaster.com` in front of the same gateway, then update every manifest. Not required for the first listings.
- No new domain is required for the repos themselves.

## Reviewer access

IslaIntel provisions a test org. Tell the reviewer to use OAuth, sign in, pick that org, approve as an admin, and call `otto_health` or another read-only tool. Do not put a password, a client secret, or an `otto_mcp_` token in the repo or in a ZIP.
