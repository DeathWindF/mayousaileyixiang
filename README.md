# 《妈又塞了一箱》官方网站（TapTap REP 官网品牌挂件部署包）

参考已过审的《手稳不稳》官网（`https://deathwindf.github.io/shouwenbuwen/`）同款架构制作，适配手机端与桌面端，已内置全部 v1.6.1 手绘新素材、`8+` 适龄提示与 5 处【TapTap 下载 / 即点即玩】品牌入口。

## 3 步上线并领取 TapTap REP 奖励

1. **在 TapTap REP 生成监测链接**
   - 打开 `https://rep.taptap.cn/479713/1112590/upload-resource/create?resource-type=TYPE_OFFICIAL_BRAND`
   - 场景选：`移动端 → 官网品牌挂件`
   - 资源名称填：`《妈又塞了一箱》官方网站品牌挂件`
   - 监测链接类型选：`游戏详情页` → 点击生成，复制得到的 `https://tap.cn/xxxxxxxx` 短链。

2. **替换监测链接并推送到 GitHub Pages**
   - 打开 `index.html`，将第 16 行的 `const TAPTAP_TRACKING_URL = "https://www.taptap.cn/app/1112590";` 替换为你刚复制的 `https://tap.cn/xxxxxxxx`（同时建议同步替换 HTML 中所有 `href="https://www.taptap.cn/app/1112590"` 以便静态抓取也能直接看到短链）。
   - 在 GitHub 账号 `deathwindf` 下新建公开仓库 `mayousaileyixiang`，将本包内 `index.html` 与 `assets/` 推送到 `main` 分支根目录，并在仓库 `Settings → Pages` 开启 `Deploy from a branch (main / root)`。
   - 等待 1~2 分钟确认 `https://deathwindf.github.io/mayousaileyixiang/` 可正常访问且点击按钮能跳转到你的 `tap.cn` 监测链接。

3. **回填官网地址并提交审核**
   - 回到 TapTap REP 第 4 步「填写官网地址」，选择 `游戏官网`，填入 `https://deathwindf.github.io/mayousaileyixiang/` 后提交即可等待审核领取接入奖励（¥500~¥1,000）及转化奖励。
