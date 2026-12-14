# Codex CLI 接入第三方中转（API Relay）完整教程

> 面向想把 OpenAI Codex CLI 接到第三方中转站的开发者。覆盖 `~/.codex/config.toml` 的 `model_providers` 配置、`wire_api` 选择与常见报错。
> 最后更新：2026-12 · 有问题欢迎 issue

## 为什么接中转

- 官方 ChatGPT 订阅的区域/支付限制
- 中转站按折扣倍率计费（GPT/Codex 系常见 0.1x–0.4x 官方价）
- 一份配置在多台机器间同步

## 前置条件

中转站必须支持 **OpenAI Responses API**（`/v1/responses`，Codex CLI 的原生 wire 格式）或 OpenAI Chat Completions（`/v1/chat/completions`）。主流中转站（基于 sub2api / new-api / one-api 系的）两者都支持。

## 方式一：config.toml（推荐）

编辑 `~/.codex/config.toml`（Windows: `%USERPROFILE%\.codex\config.toml`）：

```toml
model = "gpt-5.6"
model_provider = "relay"

[model_providers.relay]
name = "My Relay"
base_url = "https://你的中转域名/v1"
wire_api = "responses"
env_key = "RELAY_API_KEY"
```

然后设置 Key 环境变量：

```bash
export RELAY_API_KEY="sk-你的中转Key"
codex
```

要点：

- `base_url` **要带** `/v1`（和 Claude Code 相反，Codex 的 provider 配置是完整 API 根）
- `wire_api = "responses"` 让 Codex 走 Responses API（推荐，支持更强）；若中转站只支持 Chat Completions，改成 `"chat"`
- `env_key` 指向存 Key 的环境变量名，不要把 Key 明文写进 config.toml
- `model` 填中转站支持的模型名（每家命名不同，问站方或看它的模型广场）

## 方式二：环境变量直连（OpenAI 兼容模式）

部分场景只需要 OpenAI 兼容的 chat 端点：

```bash
export OPENAI_BASE_URL="https://你的中转域名/v1"
export OPENAI_API_KEY="sk-你的中转Key"
codex --provider openai-compatible   # 视 CLI 版本参数而定
```

优先用方式一，控制粒度更细。

## 常见坑

| 症状 | 原因 | 修法 |
|---|---|---|
| 401 | env_key 指向的环境变量没设 / Key 错 | `echo $RELAY_API_KEY` 确认 |
| 404 / model not found | base_url 少 `/v1` 或模型名站方不支持 | 对照站方模型广场 |
| wire_api 报错 | 中转站不支持 Responses API | 改 `wire_api = "chat"` |
| TOML 语法错误静默失效 | `[model_providers.relay]` 段名与 `model_provider` 值不一致 | 两处名字必须一致 |
| 老配置残留 | 之前接过官方 OAuth | `~/.codex/auth.json` 存在官方登录态时会优先走官方，改名或删除 |

## 检查清单

1. `codex --version` 确认 CLI 版本支持 config.toml 的 model_providers（0.2x+）
2. `curl https://你的中转域名/v1/models -H "Authorization: Bearer sk-你的Key"` 能列出模型
3. config.toml 里段名两处一致
4. 环境变量在当前 shell 里已导出（用 `env | grep RELAY` 确认）

## 相关仓库

- [claude-code-zhongzhuan](https://github.com/yoyo-sincerely/claude-code-zhongzhuan) — Claude Code 接中转
- [gemini-cli-proxy](https://github.com/yoyo-sincerely/gemini-cli-proxy) — Gemini CLI 接中转
- [ai-api-relay-guide](https://github.com/yoyo-sincerely/ai-api-relay-guide) — 英文版总览

## 自荐

本站 **追光API**（chaselux.com）基于开源 sub2api 栈运营，Codex 走 Responses API 原生兼容：分模型倍率明牌、注册送 ¥10 等值额度、config.toml 十行配好：

👉 [chaselux.com/register?promo_code=GHTOOL](https://chaselux.com/register?promo_code=GHTOOL)

（本条为仓库维护者自荐。教程内容对任何中转站通用。）
