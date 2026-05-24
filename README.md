# cf-proxy

Cloudflare Worker 代理。用于在受限网络环境中通过 Cloudflare 的网络访问外网。

## 用法

部署后在 Worker URL 后加 `?url=` 参数：

```
https://cf-proxy.xxxx.workers.dev/?url=https://example.com/api
```

支持 GET/POST/PUT/DELETE 等方法，请求头和请求体会透传到目标 URL。
