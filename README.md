# GitHub Pages 入门

GitHub Pages 会把仓库里的静态网页发布为网站。这个个人站采用纯 HTML 和 CSS，主页位于 `/`，`sgs` 分区位于 `/sgs/`。

## 1. 找到要改的文件

| 文件 | 用途 |
| --- | --- |
| `index.html` | 个人首页 |
| `sgs/index.html` | `sgs` 分区首页 |
| `assets/site.css` | 两页共用的样式 |
| `.nojekyll` | 让 GitHub Pages 直接发布静态文件 |
| `README.md` | 这份仓库使用说明 |

## 2. 在 GitHub 网页上修改内容

1. 打开[站点仓库](https://github.com/Spherical-Dog/spherical-dog.github.io)的 **Code** 页面。
2. 点击 `sgs/index.html`，再点铅笔图标进入编辑。可以把第一段改成一条你想公开的笔记。
3. 点 **Commit changes**，填写提交说明并提交到 `main`。GitHub 会重新发布站点。
4. 打开 **Actions** 查看最新的 Pages 部署，部署成功后刷新 [`/sgs/`](https://spherical-dog.github.io/sgs/)。发布可能需要最多约 10 分钟。

## 3. 新增一篇页面

1. 在仓库的 **Code** 页面点击 **Add file → Create new file**。
2. 文件名填 `sgs/notes/index.html`。复制 `sgs/index.html` 作为起点，改页面标题与正文。
3. 新文件比 `sgs/index.html` 多一层目录。共享样式路径写成 `../../assets/site.css`，首页链接写成 `../../`，`sgs` 栏目链接写成 `../`。把文章页导航里原有的 `aria-current="page"` 移除。
4. 提交后，在 `sgs/index.html` 里加一个入口 `<a href="notes/">笔记</a>`。新页面的地址是 `/sgs/notes/`。用同一个目录结构也能添加其他分区。

## 4. 在 Mac 上预览（可选）

在终端运行以下命令。执行 `git clone` 前，先切换到你准备存放项目的目录。

```sh
git clone https://github.com/Spherical-Dog/spherical-dog.github.io.git
cd spherical-dog.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

浏览器打开 `http://127.0.0.1:8000/` 或 `http://127.0.0.1:8000/sgs/`。保存本地文件后刷新预览，按 `Ctrl+C` 停止服务器。本地更改需要提交并推送到 GitHub 才会上线。

## 5. 发布设置与排错

- 在新账号上复用这个站点时，创建同名规则为 `<用户名>.github.io` 的公开仓库，把站点文件放在 `main` 的根目录，然后到 **Settings → Pages** 选择 **Deploy from a branch → main → /(root) → Save**。
- 页面返回 404 时，先看 **Actions** 的部署状态，再确认 **Settings → Pages** 的发布分支和目录。如果首页能打开而 `/sgs/` 打不开，检查文件名是否为小写的 `sgs/index.html`。
- 网站与公开仓库可被任何访客访问。只提交你愿意公开的文件。

[GitHub Pages 官方快速入门](https://docs.github.com/zh/pages/quickstart) · [发布源设置](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
