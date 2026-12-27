# Claude Worker Proxy

[简体中文](README.md) · English

A TypeScript request-format adapter for Cloudflare Workers. It translates Claude Messages-style requests into supported Gemini or OpenAI API requests and converts responses back. Intended for interoperability tests with authorized API access. It provides no models, subscriptions or free quota and does not guarantee compatibility with any third-party client. Follow client and provider terms.

Upstream: [glidea/claude-worker-proxy](https://github.com/glidea/claude-worker-proxy); related upstream project: [One-Balance](https://github.com/glidea/one-balance).

## Local development

Use Node.js 22 and pnpm 10.12.2 (as declared in package.json).

```bash
git clone https://github.com/NornsInteractive/claude-worker-proxy.git
cd claude-worker-proxy
pnpm install
pnpm dev
```

The local Worker uses port 8080. The script generates Worker types and runs Prettier, which can modify formatting; work in an isolated development directory. Only POST is accepted, with the route convention `/{type}/{provider_url}/v1/messages`, where type is gemini or openai. A valid authorized credential for the destination API is required, and available models depend on that provider. Test only with your own authorized account, trusted official API destinations and nonsensitive requests. Check provider conversion and tool-call behavior rather than assuming full protocol compatibility.

## Files and behavior

- `src/index.ts`: parses requests, dispatches provider types, returns errors.
- `src/gemini.ts`, `src/openai.ts`: provider request/response adapters.
- `wrangler.jsonc`: Worker entry point, compatibility flags and logging settings.
- `package.json`: `dev` and `deploycf` scripts.
- Streaming/nonstreaming conversion and tool calls are supported; behavior depends on destination model and message format.

## Security and deployment

The code accepts a destination URL and API key/authorization from clients. This is not equivalent to server-side authentication or a controlled gateway. Do not expose a general-purpose proxy directly to the public internet. Review destination allowlisting, HTTPS, client authentication, redacted logs, access controls and rate limits before hosting; ensure credentials cannot be sent to untrusted servers. Never log or put keys in URLs, messages or the repository. Do not use the project to circumvent billing, model access controls, client subscriptions or service terms.

After security review, publish only to your own Cloudflare project after checking configuration and account. `pnpm deploycf` generates types, formats files and actually deploys the Worker; it is not a local test. Validate in isolation and preserve existing bindings. Provider and Cloudflare charges depend on actual requests.

## License and credits

[MIT](LICENSE) (wangyusong). Upstream community and other projects: [glidea](https://glidea.zenfeed.xyz/) · [original author's Xiaohongshu](https://www.xiaohongshu.com/user/profile/5f7dc54d0000000001004afb).
