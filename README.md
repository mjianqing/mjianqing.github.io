# 见青 · 个人主页与博客

> 春暖花开日，漫山遍野时。

[见青](https://github.com/mjianqing) 的个人站点，托管在 GitHub Pages：

- **个人主页：[https://mjianqing.github.io/](https://mjianqing.github.io/)** — 个人介绍与精选项目
- **技术博客：[https://mjianqing.github.io/blog/](https://mjianqing.github.io/blog/)** — Hexo + NexT 生成的静态博客

## 目录结构

```text
.
├── index.html          # 个人主页
├── assets/             # 主页静态资源
├── blog/               # Hexo 构建产物（由 jqblog 仓库同步）
├── 2024/ 2025/ ...     # 旧博客地址的跳转页
└── .nojekyll           # 关闭 GitHub Pages 的 Jekyll 处理
```

根目录下除 `index.html` 外的旧博客页面均为跳转页，会将旧链接带到 `/blog/` 下对应的新地址。

## 本地预览

本仓库是纯静态站点，无需构建：

```bash
python3 -m http.server 8000
# 个人主页：http://localhost:8000/
# 博客：    http://localhost:8000/blog/
```

## 更新方式

博客源码单独维护在 Hexo 仓库 [mjianqing/jqblog](https://github.com/mjianqing/jqblog)。在源码仓库执行：

```bash
npm run publish-site
```

会将构建产物同步到本仓库的 `blog/` 目录，检查后提交并推送 `master` 分支即可，GitHub Pages 会自动部署。个人主页直接修改根目录的 `index.html`。

## 许可

主页与文章内容版权归作者所有，转载请注明出处。