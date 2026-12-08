# Well Music — Official Site

Well Music 官方网站源码（纯静态，零依赖）。

- `index.html` — 单页官网（展示 + 安装包下载）
- `assets/` — 图标等静态资源
- `download/` — 安装包（IPA）下载目录
- `.nojekyll` — 关闭 Jekyll 处理，加快 GitHub Pages 构建

## 本地预览

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署说明

- 当前托管：GitHub Pages（main 分支根目录）
- 迁移到自有服务器：把整个仓库文件拷到 Web 根目录即可，页面全部使用相对路径，无需改任何链接
- 更换域名：无硬编码域名，绑定新域名即可
