# AcFan 净版 —— 真 App（WKWebView 壳 + 内置广告拦截）

这个目录是一个完整、可编译的 iOS 工程：不是 Web Clip 书签，是真正的 App。
打开即 `/community` 帖子页，广告请求在 WebKit 网络层被 `WKContentRuleList` 掐断，
**不依赖 Cloudflare、不依赖电脑常开、不依赖任何代理**；因为直连原站 https，
登录态天然正常（不需要 Worker 那套 Set-Cookie 改写）。

## 工程结构

```
acfan-ios/
├── project.yml                      ← xcodegen 工程定义（一条命令生成 .xcodeproj）
├── .github/workflows/build-ipa.yml  ← GitHub Actions 云端打包（免费 macOS）
└── AcFanNoAd/
    ├── App.swift                    ← 全部逻辑：WKWebView + 规则编译 + 首页重定向
    ├── blockerlist.json             ← WebKit 内容拦截规则（5 条）
    └── Assets.xcassets/             ← App 图标（取自原 mobileconfig，已放大到 1024）
```

## 拦截规则（`blockerlist.json`）

| # | 类型 | 目标 | 效果 |
|---|---|---|---|
| 0 | block | `/api/(all/)?ad/` | 广告位池 `/api/all/ad/place/list`、站点广告、点击上报全部请求失败，前端 `useRequest` 走 onError，不渲染任何广告位 |
| 1 | block | `/api/web-ad-sdk/` | SSP 广告 SDK 配置拿不到，`fetch` 抛错进 catch，SDK 初始化失败 |
| 2 | block | `/ad/rental/` | 租赁广告位 |
| 3 | block | `/ssp/` | SSP 其他路径 |
| 4 | css-display-none | `.ad,.banner,.searchAd,.remote-widget-slot,.play-start-cover,[class*='AdBanner'],[class*='advert'],iframe[src*='/ad/']`（仅 `*5z34o8cy.work`） | 兜底隐藏残余广告容器 |

首页逻辑在 `App.swift` 的 `decidePolicyFor`：站内跳到 `/`、`/home`、`/startpage`、
`/index.html` 一律原地改载 `/community`。

**站点换域名时**：改 `App.swift` 顶部 `siteBase` / `siteHostSuffix` 和 `blockerlist.json`
第 4 条的 `if-domain`。

## 怎么变成 ipa（Windows 也能出，走 GitHub 云端）

iOS 的 arm64 Mach-O 只能用 Xcode（macOS）编。本机是 Windows，产不出 ipa 二进制，
所以配好了 GitHub Actions：**公开仓库的 macOS runner 免费**，push 上去自动出包。

1. 在 GitHub 建一个**公开**空仓库（如 `acfan-noad-ios`）；
2. 把本目录推上去：

   ```
   cd D:\dsh\acfan-mod\acfan-ios
   git remote add origin https://github.com/<你的用户名>/acfan-noad-ios.git
   git push -u origin master
   ```

3. push 后 Actions 自动开跑（约排队 2–5 分钟 + 构建 3–6 分钟）；
   进入仓库 **Actions** 页 → 点最新一次 `build-ipa` → 页面底部 **Artifacts** 下载
   `AcFanNoAd-unsigned-ipa.zip`，解压得到 **AcFanNoAd-unsigned.ipa**。

不想开公开仓库也行：私有仓库每月有 2000 免费分钟额度，够用一年。

## 装上手机的三条现实路径（关键区别：ipa 未签名）

Actions 出的是**未签名** ipa，iOS 不允许直接点开安装。按你的处境选：

| 路径 | 前提 | 成本 | 有效期 |
|---|---|---|---|
| **TrollStore** | iOS 14.0 – 16.6.1（少数 16.7 beta / 17.0 beta 早期版本，以 github.com/opa334/TrollStore 的 README 为准） | 0 元 | 永久 |
| **Sideloadly / AltStore** | Windows + USB 线 + 免费 Apple ID | 0 元 | **7 天**，到期连电脑重签 |
| **有 Mac + 付费开发者账号** | $99/年 | 99 美元/年 | 1 年 |

- **TrollStore** 利用 CoreTrust 豁免漏洞免签安装，装上永久有效，是唯一
  "免费 + 永久 + 不再碰电脑"的组合——但被 iOS 版本硬性卡死，先查你手机版本；
- Sideloadly 在 Windows 上用你自己的 Apple ID 给 ipa 免费签名，装上能用 7 天，
  到期插电脑点一下重新签（免费 Apple ID 每台设备最多 3 个自签 App）；
- 有 Mac 的人最顺：把仓库 clone 到 Mac 上 `xcodegen && xcodebuild archive` 自己出包，
  或直接 Xcode 打开真机 Run（免费 Apple ID 同样 7 天限）。

## 验证状态

- `blockerlist.json` 通过 JSON 解析校验（5 条规则）；
- 拦截路径与前端降级分支的判断来自此前对 8.2MB 主包的静态分析
  （`useFetchAdList` 期望裸数组、失败不渲染；SSP 配置失败走 catch）；
- **未验证**：`App.swift` 尚未经 Xcode 编译（本机无 iOS SDK），Actions 首跑如有
  编译错误，把日志发我即可修；`WKContentRuleList` 对 fetch/XHR 的 block 行为按
  WebKit 内容拦截器规范编写（Safari 拦截器同样机制），未在真机实测；
- ipa 图标取自原 mobileconfig 内嵌 PNG（337×337 → 1024×1024 放大）。

## 与其他方案的对比

| | 本 App | CF Worker | 代理 App Rewrite |
|---|---|---|---|
| 依赖 | 无（规则内置） | CF 账号 + 域名可访问 | 付费代理 App |
| 登录态 | 原生正常 | 需 Cookie 改写兜底 | 原生正常 |
| 分发门槛 | 签名（见上表） | 无 | 无 |
| 站点改版 | 规则要跟着改 | Worker 要跟着改 | 规则要跟着改 |

一句话：能过签名这关（TrollStore 或 Mac），这个 App 是体验最好的；过不了，
退回 CF Worker 方案（见 `..\phone-only\README.md` 路线 B）。
