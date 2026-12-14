# Clash-Rules

本仓库维护 TZH 的 Clash/Mihomo 配置，通过 GitHub Actions 发布到 TZH 独立 Cloudflare 账号中的 `profiles4tzh` Worker。

| 路径 | 用途 |
| --- | --- |
| `Clash/Config/Profiles4TZH.yaml` | 带占位符的 TZH 配置模板 |
| `.github/workflows/deploy-clash-tzh.yml` | 校验配置并将模板发布到 Cloudflare KV |

## 发布

修改 `Clash/Config/Profiles4TZH.yaml` 后推送到 `main`，或在 GitHub Actions 中手动运行 **Deploy TZH Clash config**。发布写入 `profiles4tzh` Worker 的 `PROFILE_KV` 绑定中名为 `profile.template.yaml` 的键。已有订阅链接继续使用同一个 Worker 和订阅路径。

`tzh-production` 环境只允许 `main` 发布。账号 ID 和 KV 命名空间 ID 分别保存在 `TZH_CLOUDFLARE_ACCOUNT_ID` 与 `TZH_KV_NAMESPACE_ID` 环境变量里。CI 使用 `TZH_CLOUDFLARE_API_TOKEN` 环境 Secret。两条机场地址和订阅令牌由 Worker 在运行时读取，模板只保留对应的占位符。
