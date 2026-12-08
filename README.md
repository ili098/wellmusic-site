# Well Music 官网

第三方网易云音乐客户端 Well Music 的产品展示页。纯静态站点，零构建、零依赖、零追踪。

## 在线预览

托管在 GitHub Pages 后可直接访问：`https://<你的用户名>.github.io/<仓库名>/`

## 本地预览

任选一种：

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

然后打开 `http://localhost:8080`。

> 直接双击 `index.html` 也能看，但视频的 `poster` 与滚动动画在 `file://` 下行为可能不一致，建议起本地服务器。

## 目录结构

```
.
├── index.html              # 单页站点（HTML + CSS + JS 全在一个文件）
├── images/
│   ├── icon-64.png         # favicon / 导航图标
│   ├── icon-180.png        # iOS 主屏图标
│   ├── player-red.png      # 首屏主视觉
│   └── screens/            # 应用截图（7 张，1179×2556）
├── video/                  # 实机录屏（7 段 mp4 + poster 封面）
├── 404.html
├── .nojekyll               # 关闭 Jekyll，避免下划线文件被忽略
└── .gitignore
```

## 部署到 GitHub Pages

```bash
# 1. 在 GitHub 上新建一个仓库，例如 wellmusic-site

# 2. 本地初始化并推送
git init
git add .
git commit -m "init: Well Music 官网"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main

# 3. 开启 Pages
#    仓库 Settings → Pages → Source 选 "Deploy from a branch"
#    Branch 选 main，目录选 / (root)，保存
#    等 1-2 分钟即可访问
```

如果要绑定自定义域名，在 `Settings → Pages → Custom domain` 填入域名，并在域名服务商处添加 CNAME 解析指向 `<你的用户名>.github.io`。

## 需要替换的占位内容

上线前请检查：

| 位置 | 当前值 | 说明 |
|---|---|---|
| 页脚隐私说明弹层 | 无占位 | 内容已写好 |
| 首屏「支持」按钮 | `href="#sponsor"` | 页面上暂无 sponsor 区块，建议改为爱发电等赞助链接 |

## 技术说明

- **无框架**：纯 HTML / CSS / 原生 JS，单文件交付
- **字体**：系统字体栈（SF Pro / PingFang SC），不加载 Web Font
- **响应式**：≥820px 桌面双栏，≤820px 收为单栏
- **动效**：应用截图区使用 sticky + 滚动进度驱动横向长卷
- **无障碍**：支持 `prefers-reduced-motion`，所有图片有 `alt`，弹层支持 Esc 关闭

## 免责声明

本项目为第三方客户端的展示页面，与 Apple Music、网易云音乐、QQ 音乐、酷狗音乐及其关联公司均不存在隶属、合作或授权关系。详见页面底部免责声明。

## 许可

页面代码可自由使用；页面中出现的应用截图、录屏、名称与商标权利归各自权利人所有。
