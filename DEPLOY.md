# GitHub Pages 部署说明

## 方案 A：直接在 GitHub 网页创建仓库并上传（最简单）

1. 在 GitHub 新建一个公开仓库，例如 `osaka-kyoto-2026`。
2. 点击 **Add file → Upload files**，把下面这些文件拖到上传区：
   - `index.html`
   - `README.md`
   - `osaka-kyoto-8d-dark.png`
   - `osaka-kyoto-8d-light.png`
   - `osaka-kyoto-hero-dark.png`
   - `osaka-kyoto-map-light.png`
3. 点击 **Commit changes**。
4. 进入 **Settings → Pages → Build and deployment**。
5. Source 选择 **Deploy from a branch**，Branch 选 `main` / `(root)`，保存。
6. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/osaka-kyoto-2026/`。

## 方案 B：命令行推送

```bash
git remote add origin https://github.com/<你的用户名>/osaka-kyoto-2026.git
git push -u origin main
```

然后同样去 Settings → Pages 启用。

## 方案 C：自动发布 GitHub Actions

仓库里添加 `.github/workflows/pages.yml`：

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v4
```

推送到 main 后会自动部署。

## 已知效果

- **URL 示例**：`https://shirleyu.github.io/osaka-kyoto-2026/`
- **HTTPS**：GitHub Pages 自动提供 SSL 证书。
- **CSP 限制**：GitHub Pages 默认没有额外 Content-Security-Policy，所有功能（localStorage、Google Maps iframe、Google Maps 跳转）都能正常工作。
- **加载速度**：HTML gzip 后约 53 KB，两张大地图各约 3.7 MB，首次打开约 4 MB；GitHub Pages 国内访问可能需要 2–5 秒首屏，海外秒开。
- **自定义域名**：可在仓库 Settings → Pages → Custom domain 绑定自己的域名（需 DNS 加 CNAME）。
