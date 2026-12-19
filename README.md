# ZJUT AI 宣传部 · 素材与版式页

一句话：**做推文，素材和版式都从协会公开仓库拿。** 页面上两组「复制提示词」，交给 AI 去仓库里找。

## 文件

```
index.html    素材 + 版式入口，单页，零依赖，双击即看
wechat.html   公众号黑白版式的手机宽度预览（示例稿：2026.11 潮启营招募）
```

## 页面上有什么

| 区块 | 内容 |
| :--- | :--- |
| 素材 | 标题「做推文，素材从这个仓库拿。」+ 提示词（`id="prompt"`）+ 复制按钮 + 打开仓库 |
| 公众号版式 | 标题「排版，用这套黑白报版。」+ 提示词（`id="stylePrompt"`）+ 复制按钮 + 看版式预览（`/wechat.html`）+ 打开模板 |
| 弹窗 | 想改这个站（改站提示词自带流程） |

规范本身**不抄到页面上**，只在仓库里维护一份（根目录 `README.md` + `guidelines.md`，公众号版式在 `wechat/README.md` + `wechat/template.html`）。页面写得越少，越不会过期。

## 放出去

已上线：**https://brand.zjutai.cn**（Cloudflare Pages，项目 `zjut-brand-site`，连 GitHub 仓库自动构建，不占服务器）

发布方式已经改成 Git 驱动，**不再手动 wrangler 上传**：

| 动作 | 结果 |
| :--- | :--- |
| 推送到 `main`（或合并 PR） | 自动构建上线，约 1 分钟 |
| 推一个分支 / 开 PR | Cloudflare 自动生成预览地址，并评论在这个 PR 里 |

仓库：`git@github.com:Ljh15224052032/zjutai-workbench.git`
`main` 开了分支保护：必须走 PR + 1 个 approve，不能直接推。

坑：用 API 绑自定义域时，**Cloudflare 不会自动建 DNS**，要手动加 CNAME `brand → zjut-brand-site.pages.dev`（开代理），否则一直卡 pending；同一个域要从旧项目解绑后才能绑到新项目。

**不要部署到 `8.217.72.150`**：个人博客机，不对外给宣传部用。

## 版式预览的维护

`wechat.html` 是 `zjutai-brand/wechat/example.html` 的镜像，只多了一行顶部「返回素材页 / 版式预览」提示。
仓库里的模板更新后，重新拷一份并替换标题、在 `<body>` 后插入那行提示即可。