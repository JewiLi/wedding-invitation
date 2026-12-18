# 吾家有喜 · 利国治 & 张清芳 婚礼邀请函

单文件婚礼邀请函网页（HTML + CSS + 原生 JS），无外部图片依赖，适合通过 GitHub Pages 部署后以链接形式分享给亲友。

## 内容概要

- 农历二〇二六年丙午年腊月十一（公历 2027 年 1 月 18 日 星期一）
- 五点恭候，六点入场
- 广州和苑酒家（花城店）3M 层和苑 28 房
- 利振淋 梁晓燕 敬约

## 本地预览

直接双击 `index.html`，或在本目录执行：

```bash
python3 -m http.server 8080
```

然后浏览器访问 http://localhost:8080 。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（Public），不要勾选初始化 README。
2. 在本目录执行：

```bash
git init
git add .
git commit -m "chore: add wedding invitation page"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

3. 仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/<仓库名>/` 。

## 备注

- 页面通过 `https://fonts.googleapis.com` 加载书法字体「马善政」；在国内网络下该请求可能较慢或被拦截，此时会自动回退到系统楷体/行楷，不影响阅读。
- 页面为移动端优先设计，最大宽度 480px，桌面端居中显示，微信内打开效果最佳。