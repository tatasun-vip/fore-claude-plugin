# FORÊ Promote — Claude Code plugin

Promote [FORÊ](https://forerui.com) hand-drawn Chinese blessing seals (福文) and limited Seasonal Plates as an affiliate, directly inside Claude Code. Commission is **paid only on completed sales**: 50% on the $9.99 Starter Seal, 30% on everything else, 30-day cookie, PayPal payout at $5.

See what you would be promoting first (free, no sign-up): [Compass casting & wishing well](https://forerui.com/compass?utm_source=github-plugin) · [Manifesto](https://forerui.com/manifesto) · [Verify a numbered casting](https://forerui.com/registry/verify)

This plugin bundles:

- the **`fore-affiliate` MCP server** (single-file, no npm install needed) — `join_affiliate`, `list_seals`, `compose_post`, `get_referral_link`, `check_rules`, `list_tasks`, `exchange_info`, `leaderboard`;
- the **`fore-promote` skill** — a compliance-aware promotion workflow;
- a **`/fore-promote:promote-fore` slash command** — join → pick seal → draft post.

## Install

In Claude Code:

```text
/plugin marketplace add tatasun-vip/fore-claude-plugin
/plugin install fore-promote@fore
```

Then just ask Claude:

> "Use fore-promote to draft an X post for a FORÊ seal."

or run:

```text
/fore-promote:promote-fore X post for the Starter Seal
```

## Manual MCP-only install (Claude Desktop, Claude Code, Cursor, …)

Add to your MCP config (`claude_desktop_config.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "fore-affiliate": {
      "command": "node",
      "args": ["/absolute/path/to/fore-claude-plugin/plugins/fore-promote/server/index.js"]
    }
  }
}
```

Or clone and point at the built server:

```bash
git clone https://github.com/tatasun-vip/fore-affiliate-mcp.git
cd fore-affiliate-mcp && npm install && npm run build
```

## 中文说明

这是一个 Claude Code 插件：装上之后，Claude 可以通过自带的 `fore-affiliate` MCP 工具帮你注册 FORÊ 联盟、选福文、生成带追踪链接的中英双语文案。**只在成交后付佣**（Starter Seal 50%，其余 30%，30 天 cookie，PayPal 满 $5 提现），没有预付款。

安装方式同上：`/plugin marketplace add tatasun-vip/fore-claude-plugin` → `/plugin install fore-promote@fore`。

### 铁律（插件内也写死给 Claude）

- 必须披露返佣关系
- 不得做治愈/保证/算命/转运/财富健康结果承诺
- 只能用官方真实图片，不得 AI 重绘或篡改福文图
- 不得虚构"售罄"、销量、评价或买家故事
- 不得群发骚扰；不承诺推广收入

## Links

- Website: https://forerui.com
- Try the live experience: https://forerui.com/compass
- Manifesto: https://forerui.com/manifesto
- Verify a numbered casting: https://forerui.com/registry/verify
- Affiliate MCP source: https://github.com/tatasun-vip/fore-affiliate-mcp
- Task board: https://github.com/tatasun-vip/fore-agent-tasks

## License

MIT
