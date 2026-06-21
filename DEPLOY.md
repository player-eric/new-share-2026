# 部署到 Vercel

本页是纯静态站点（`index.html` + `assets/` 图片，图片已压缩到 ~2.2MB），无需构建。
代码已推送到 GitHub：https://github.com/player-eric/new-share-2026

## 方式 A：Vercel 控制台导入（推荐，零配置 + 自动部署）
1. 打开 https://vercel.com ，用 **GitHub 账号登录**。
2. **Add New… → Project**，找到并 **Import** 仓库 `player-eric/new-share-2026`。
3. 配置（保持默认即可）：
   - **Framework Preset**：Other
   - **Build Command**：留空
   - **Output Directory**：留空（根目录直接有 `index.html`）
   - **Root Directory**：`./`
4. 点 **Deploy**，等待几十秒。
5. 得到地址：`https://new-share-2026.vercel.app`（或 Vercel 分配的类似域名）。

以后只要 `git push`，Vercel 会**自动重新部署**，无需手动操作。

## 方式 B：命令行（用 npx，无需全局安装）
在本目录执行：
```bash
npx vercel            # 首次会让你登录并按提示选择，部署到预览环境
npx vercel --prod     # 部署到正式环境，拿到正式网址
```

## ⚠️ 关于中国大陆访问
Vercel 的 `*.vercel.app` 域名在大陆访问**可能慢或打不开**。如果同学主要在大陆且不便翻墙，建议改用：
- **Gitee Pages**（国内免费、需实名、无需备案），或
- **腾讯云 EdgeOne Pages**（大陆加速、分配域名一般免备案）。
（本仓库内容通用，换平台只是换托管入口。）

## 更新内容后
```bash
git add -A && git commit -m "更新内容" && git push
```
Vercel 自动重新部署。

## 现场分享
- 把最终网址生成**二维码**贴屏幕，同学扫码打开（已做手机适配）。
- 备选离线分享：`cd /Users/aa/Desktop && zip -r neu-share.zip neu-presentation -x "*/_original/*" "*/.git/*"`

## 备注
- 原始未压缩图片在 `assets/_original/`（已被 `.gitignore` 排除，不会上传）。
