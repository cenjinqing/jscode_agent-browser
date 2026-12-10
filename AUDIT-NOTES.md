# 备份备注（agent-browser）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 榜单来源：https://weixin.qq.com/sph/AMBX0ZNXsh（微信视频号「AI早咖啡」· Skill 安装榜 2026-12-10）

## 对应榜单条目

第 02 项 agent-browser（大厂官方 · 2.5 万/天 · 累计 200 万）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/vercel-labs/agent-browser |
| 备份仓库 | https://github.com/cenjinqing/jscode_agent-browser |
| 关系 | fork，默认分支 main |
| 许可证 | Apache-2.0 |
| 星标 | 56,031（2026-12-10 查询） |
| 体积 | 42.9 MB |
| 语言 | Rust |
| 分支 / tag 页数 | 上游 8 / 2，备份 8 / 2（每页 100 条） |

## 用途

让 AI 打开网页、点按钮、填表单。给 agent 用的浏览器自动化 CLI。

## 审计结论

`package.json` 有 `postinstall: node scripts/postinstall.js`，已读源码：它的作用是从**本仓库自己的 GitHub Releases**（`vercel-labs/agent-browser`）下载对应平台的原生二进制，先写入临时文件、完整收到 200 响应后才改名落位；使用标准 https，无关闭证书校验、无第三方上报。npm/pnpm/bun 默认拦截安装脚本时，由 `bin/agent-browser.js` 首次运行时完成同样的链接。**未发现后门**。

## 风险与注意事项

仓库 42.9 MB（Rust + 多平台二进制），**未做全量静态扫描**，仅核对了安装钩子源码与 CI（ci.yml / release.yml）。安装时会访问 GitHub Releases 下载二进制，离线环境需自行准备。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/vercel-labs/agent-browser.git
git fetch upstream && git merge upstream/main
```
