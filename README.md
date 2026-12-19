# ad-xiaoxin

广告牌前端（方案 A：X OAuth + Vercel 回调）

## 文件
- `index.html` — 首页
- `callback.html` — OAuth 回调 `/callback`

## 部署前
1. 在 `index.html` 填写 `TWITTER_CLIENT_ID`
2. X 开发者后台 Callback 设为 `https://ad-xiaoxin.vercel.app/callback`
3. GAS 部署 `Code-oauth-api.gs` 并配置脚本属性

## Vercel
Import 本仓库即可；纯静态，无需 Build。
