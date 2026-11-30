# 2026-11-30 — GA4 合入 + Pages 子路径 manifest 修复

## 合入

- 合并 [#1](https://github.com/chaxus/leaf/pull/1)：`index.html` 加上 GA4 `G-0MPS5WH1C0`。
- merge SHA：见本次 push 到 `main` 的 merge commit。

## 部署卡点

推到 `main` 后 GitHub Pages 工作流在 `verify-dist` 挂掉：

```
FAIL  index.html: /manifest.webmanifest 不在 base /leaf/ 之下
```

原因：`manifest.webmanifest` 由 `offlineSupport` 插件在构建时生成，不在 `public/`，
Vite 不会像 `favicon.svg` 那样给绝对路径加 `LEAF_BASE`。子路径部署（`/leaf/`）下
硬编码 `/manifest.webmanifest` 既错路径，也被校验拦住。这是既有问题，不是 GA4 引入的；
历史 Pages 部署同样因此失败。

## 修复

在 `renderI18n` 预渲染里把 manifest 的 `href` 写成 `${BASE}manifest.webmanifest`，
与 canonical / favicon 一样跟部署目标走。

## Cloudflare

`deploy-cloudflare.yml` 在缺少 `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` 时
唯一 job 被 skip，整次 workflow 记为 failure；本次无法从 Actions 更新
`leaf.chaxus.com`。
