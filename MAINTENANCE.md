# 个人主页维护说明

## 1. 应用这次改动

本次交付为本地源码修改，没有推送 GitHub，也没有更新线上网站。

`homepage-update.zip` 只包含新增和修改的文件，不包含照片和论文 PDF。解压后将包内文件和文件夹合并覆盖到原仓库根目录；保留原仓库的其他文件，特别是 `assets/profile.jpg` 和 `assets/papers/`。不要把 ZIP 本身上传，也不要多套一层目录。

### 使用 GitHub 网页上传

1. 打开 `https://github.com/xy-su/xy-su.github.io`，选择 `main` 分支。
2. 点击 **Add file → Upload files**，拖入解压后的文件和文件夹。确保 `_layouts/default.html`、`_data/navigation.yml`、`assets/site.css` 等仍保持对应目录路径。
3. 提交信息可填写 `Organize homepage into separate sections`，点击 **Commit changes**。
4. 查看 **Actions** 中 GitHub Pages 构建任务，成功后打开 `https://xy-su.github.io/`。如仍显示旧页面，强制刷新。
5. 如尚未启用 Pages，在 **Settings → Pages** 选择 **Deploy from a branch**，分支 `main`，目录 `/(root)`；已经正常部署则保持原设置。

### 使用 Git 更新

在你已有的完整仓库中执行以下命令。先拉取最新代码，再将更新包合并进去：

```sh
git checkout main
git pull --ff-only
# 此时将更新包内的文件合并覆盖到仓库根目录
git status
git diff
git add README.md MAINTENANCE.md Gemfile .gitignore _config.yml _layouts/default.html _data/navigation.yml assets/site.css index.md publications.md publications-legacy.html research.md service.md projects.md
git commit -m "Organize homepage into separate sections"
git push origin main
```

当前交付目录是从 GitHub 文件接口获取的源码副本，不含原仓库的 Git 历史，请不要直接在这个副本目录中运行上述推送命令。

## 2. 日常更新

最简单的方式是在 GitHub 打开对应 Markdown 文件，点击编辑按钮，改好后提交。正文使用 Markdown，不需要改 HTML 或 CSS。

- 首页介绍、新闻、经历：修改 `index.md`。新动态加在 `Recent News` 列表最上面。
- 论文：修改 `publications.md`；PDF 上传到 `assets/papers/`。
- 研究方向及代表项目：修改 `research.md`；原有项目详情在 `projects.md`。
- PC、审稿及主持：修改 `service.md`。
- 姓名、个人信息、邮箱、GitHub、Scholar：修改 `_config.yml`。
- 照片：替换 `assets/profile.jpg`，同名即可。

保留每个 Markdown 文件最上面的两行 `---` 和它们之间的配置。`nav` 决定导航高亮；`permalink` 决定网址，不建议随意修改。

### 添加新闻

```markdown
- **Nov 2026** — 在这里填写你的新动态。
```

### 添加论文

下面只是格式示例，请替换成真实的标题、作者、文件名和代码地址：

```markdown
## 2027

- **Venue’27** — *[Paper title]({{ "/assets/papers/your-paper.pdf" | relative_url }})*  
  **Xinyu Su**, Coauthor A, Coauthor B  
  [Paper]({{ "/assets/papers/your-paper.pdf" | relative_url }}) | [Code](https://github.com/your-account/your-repository)
```

同一年已有标题时，只添加论文条目，不重复添加年份。不要把 PDF 链接写成 `assets/papers/...`，独立子页面中这种相对路径会指向错误位置；请沿用示例中的 `relative_url` 写法。文件名大小写需完全一致。

### 添加导航栏目

新建例如 `awards.md`：

```yaml
---
layout: default
title: Awards
nav: awards
permalink: /awards/
---
```

在配置之后用 Markdown 写正文，然后在 `_data/navigation.yml` 增加：

```yaml
- title: Awards
  url: /awards/
  key: awards
```

## 3. 本地预览（可选）

需要可用的 Ruby 和 Bundler。在完整仓库目录运行：

```sh
bundle install
bundle exec jekyll serve
```

浏览器打开 `http://127.0.0.1:4000`。修改 `_config.yml` 后需重新启动。没有本地 Ruby 环境也可以直接通过 GitHub 编辑并等待 Pages 构建。

## 4. 上线检查

- About、Publications、Research、Service 都能打开，当前页导航正确高亮。
- 四篇论文的 Paper 和 Code 链接都正确。
- 手机宽度下导航可换行，页面没有横向滚动。
- `_config.yml` 中的 `url` 保持为 `https://xy-su.github.io`，个人主页的 `baseurl` 留空。

原有 `cv.md` 与 CV 文件继续保留，本次不在导航中增加 CV；请先确认简历文件是真实、完整的 PDF 再对外链接。
