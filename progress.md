# CAONAT Landing — progress

## Status（2026-12-02）
- **Live**: https://www.caonat.vip （香港 ECS nginx + Let’s Encrypt）
- **官网 ECS**：`i-j6c9ad3tdqv8nwe7wltl` / `47.238.76.36` / 区域 `cn-hongkong` / webroot `/var/www/caonat`
- **采集 ECS（杭州）**：`i-bp1fh39fq2qo2le4n1e5` / `118.178.99.35` — 也有旧 `/var/www/caonat` 副本，**DNS 不指向它**
- **TikTok Ads 回调**：`/oauth/tiktok/callback/` 已上线
- **美客多 GS 回调**：`/oauth/meli/callback/` **已上线**（2026-12-02）；OAuth 已换 token，采集见 `hanlu-odps-sync`
- **本机**：`/Users/golong/Projects/caonat-landing`
- **凭据**：`~/.cursor/local/hanlu-tiktok-ads.env`、`~/.cursor/local/hanlu-meli-global.env`

## 验证
```bash
curl -sk https://www.caonat.vip/oauth/tiktok/callback/ | head
curl -sk https://www.caonat.vip/oauth/meli/callback/ | head
curl -sk 'https://www.caonat.vip/?auth_code=TEST&state=x' | rg location.replace
```
