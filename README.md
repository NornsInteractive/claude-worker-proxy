# Claude Worker Proxy

简体中文 · [English](README.en.md)

用于 Cloudflare Workers 的 TypeScript 请求格式适配器，将 Claude Messages 风格请求转换为受支持的 Gemini 或 OpenAI API 请求，并将返回结果转换为 Claude 风格。可用于拥有授权 API 的客户端互操作测试。它不提供模型、订阅或免费额度，不保证任何第三方客户端兼容；遵守客户端与模型服务商条款。

上游：[glidea/claude-worker-proxy](https://github.com/glidea/claude-worker-proxy)；相关上游项目：[One-Balance](https://github.com/glidea/one-balance)。

## 本地开发

建议 Node.js 22 与 pnpm 10.12.2（package.json 声明）。

```bash
git clone https://github.com/NornsInteractive/claude-worker-proxy.git
cd claude-worker-proxy
pnpm install
pnpm dev
```

Worker 本地端口 8080。脚本生成 Worker 类型并运行 Prettier，会改动格式化文件；请使用独立开发目录。它只接受 POST 请求，路径约定 `/{type}/{provider_url}/v1/messages`，目前 type 为 gemini 或 openai。需要目标 API 的有效授权凭据；模型由目标服务决定。测试时只使用自己的授权账号、可信官方 API 域名和无敏感信息的请求。检查 provider 适配及工具调用行为，不保证完整协议兼容。

## 文件和行为

- `src/index.ts`：请求解析、目标类型分发和错误返回。
- `src/gemini.ts`、`src/openai.ts`：厂商请求/响应适配。
- `wrangler.jsonc`：Worker 入口、兼容标志和日志设置。
- `package.json`：`dev`、`deploycf` 脚本。
- 支持流式与非流式转换、工具调用；具体模型和消息格式依赖目标 API。

## 安全与部署

此代码从客户端 URL 接收目标地址并接受 API key/authorization，不等同于服务端身份认证或受控网关。不要将通用代理直接对公网开放。部署前应审查目的地址允许列表、HTTPS、客户端认证、日志脱敏、访问权限和限流，确保密钥不会被发送到不受信任服务器；禁止在 URL、聊天、仓库、日志中记录密钥。不使用此项目规避计费、模型访问限制、客户端订阅或服务条款。

在完成上述安全评审后，仅向自有 Cloudflare 项目发布，核对 Wrangler 配置和账户。脚本 `pnpm deploycf` 会生成类型、格式化并实际发布 Worker，不是本地测试；先在隔离环境验证，保留现有绑定。服务商/Cloudflare 的费用按实际请求计量。

## 许可证与致谢

[MIT](LICENSE)（wangyusong）。上游社区与项目见 [glidea](https://glidea.zenfeed.xyz/) · [原作者小红书](https://www.xiaohongshu.com/user/profile/5f7dc54d0000000001004afb)。
