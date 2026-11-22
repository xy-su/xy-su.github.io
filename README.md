# Xinyu Su — Academic Homepage

保留原有蓝色、白底、左侧个人信息区，内容按独立页面组织：

- About：简介、研究兴趣、近期动态、教育与工作经历。
- Publications：按年份排列的完整论文列表。
- Research：研究方向、相关论文及项目链接。
- Service：会议 PC、期刊审稿和 Session Chair。

网站继续使用 GitHub Pages + Jekyll。详细更新和发布方法见 [中文维护说明](MAINTENANCE.md)。

## 文件位置

| 内容 | 文件 |
| --- | --- |
| 首页与 News | `index.md` |
| 论文 | `publications.md` |
| 研究方向 | `research.md` |
| 学术服务 | `service.md` |
| 既有项目详情 | `projects.md` |
| 导航栏目 | `_data/navigation.yml` |
| 姓名、单位、邮箱、社交链接 | `_config.yml` |
| 照片、论文 | `assets/profile.jpg`、`assets/papers/` |
| 公共布局 | `_layouts/default.html` |
| 全站样式 | `assets/site.css` |

旧的 `assets/style.css` 和 `_includes/sidebar.html` 保留，但新布局没有引用它们。修改外观请编辑上表中的公共布局和全站样式。
