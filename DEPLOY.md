# 部署到 Gitee Pages（大陆可访问）

本页是纯静态站点（`index.html` + `assets/` 图片），图片已压缩（13MB → ~2.2MB）。
按以下步骤发布到 Gitee Pages，国内访问快、免费、**无需备案**（需实名认证）。

> 提示：下面以 `!` 开头的命令，可直接在 Claude Code 输入框里输入运行（去掉 `!` 也能在终端跑）。

## 1. 注册并实名
1. 打开 https://gitee.com 注册账号。
2. 完成**实名认证**（设置 → 实名认证）。Gitee Pages 必须实名才能用。

## 2. 新建仓库
- 在 Gitee 新建一个**公开（Public）**仓库，仓库名例如 `neu-share`（不要勾选用 README 初始化也行）。

## 3. 推送代码
在本目录 `/Users/aa/Desktop/neu-presentation/` 执行（把 `<用户名>` 换成你的 Gitee 用户名）：

```bash
git remote add origin https://gitee.com/<用户名>/neu-share.git
git push -u origin master
```

> 本地仓库已初始化并完成首次提交，直接关联远程推送即可。
> 推送时若提示登录，输入 Gitee 用户名 + 密码（或私人令牌）。

## 4. 开启 Gitee Pages
1. 进入仓库页 → 顶部 **服务** → **Gitee Pages**。
2. 部署分支选 `master`，部署目录选 `/`（根目录）。
3. 点 **启动**。等待几分钟（Gitee 可能做合规审核）。

## 5. 访问地址
```
https://<用户名>.gitee.io/neu-share
```
- 免费版是 **HTTP**（非 HTTPS）。本页全部为本地资源，无混合内容问题，正常访问。
- ⚠️ **每次更新代码后**：重新 `git push`，再回到 Gitee Pages 页面点 **更新** 才会重新部署。

## 6. 现场分享
- 把上面的网址生成**二维码**贴在 PPT / 屏幕上，同学扫码即可打开（页面已做手机适配）。
- 备选：本页本就是离线站点，可把整个目录打包 zip 发群里，断网也能本地打开：
  ```bash
  cd /Users/aa/Desktop && zip -r neu-share.zip neu-presentation -x "*/_original/*" "*/.git/*"
  ```

## 备注
- 原始未压缩图片备份在 `assets/_original/`（已被 `.gitignore` 排除，不会上传）。
- 如需更换 Gitee 之外的方案：腾讯云 EdgeOne Pages（大陆加速、分配域名免备案）也可；国内 OSS/COS 最稳但自定义域名需 ICP 备案。
