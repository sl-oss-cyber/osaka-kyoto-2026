# Cloudflare Pages 部署说明

## 最简单的方法：直接拖拽上传

1. 打开 https://dash.cloudflare.com/ ，登录你的 Cloudflare 账号。
2. 左侧菜单 → **Pages** → **创建项目**。
3. 选择 **直接上传**（Upload assets）。
4. 把下面这些文件拖到上传框里（或者先压缩成 zip 再上传）：
   - `index.html`
   - `README.md`
   - `DEPLOY.md`
   - `osaka-kyoto-hero-dark.png`
   - `osaka-kyoto-8d-dark.png`
   - `osaka-kyoto-8d-light.png`
   - `osaka-kyoto-map-light.png`
5. 输入项目名称，例如 `osaka-kyoto-2026`。
6. 点击 **部署站点**。
7. 完成后会给你一个类似 `https://osaka-kyoto-2026.pages.dev` 的链接，复制即可分享。

## 通过 Git 仓库自动部署（推荐）

1. 把 `/workspace` 的文件推送到 GitHub（已经初始化好）：
   ```bash
   cd /workspace
   git remote add origin https://github.com/<你的用户名>/osaka-kyoto-2026.git
   git push -u origin main
   ```
2. 回到 Cloudflare Pages → **创建项目** → **连接到 Git 提供程序**。
3. 选择 `osaka-kyoto-2026` 仓库，点击 **开始设置**。
4. 构建设置：
   - 框架预设：**无/None**（因为不需要构建）
   - 构建命令：留空
   - 构建输出目录：`/`
5. 点击 **保存并部署**。
6. 以后每次改 `index.html` 并 push 到 GitHub，Cloudflare Pages 会自动更新。

## 访问控制（只给特定人看）

Cloudflare Pages 本身没有密码保护，但 Cloudflare Access 可以限制访问：

1. 进入 Cloudflare 控制台 → 你的 Pages 项目 → **设置** → **访问**。
2. 启用 Cloudflare Access。
3. 添加规则：
   - 允许特定邮箱地址访问；或者
   - 要求访客用一次性 PIN 码登录（Zero Trust OTP）。
4. 保存后，打开链接的人会先看到一个登录页，只有被允许的邮箱能进。

注意：如果嫌 Access 设置麻烦，可以直接用本 HTML 自带的前端口令（默认口令 `kyoto2026`）。

## 已知效果

- **URL 示例**：`https://osaka-kyoto-2026.pages.dev`
- **HTTPS**：Cloudflare 自动提供 SSL 证书。
- **CSP 限制**：没有额外限制，Google Maps iframe、localStorage、Google Maps 跳转全部正常。
- **国内访问**：Cloudflare Pages 在国内大部分地区能打开，`.pages.dev` 域名偶发不稳定；如果很在意国内访问，可以在 Cloudflare 设置里绑定自己的域名。
- **加载大小**：HTML gzip 后约 55 KB，图片 7.5 MB，首次打开约 8 MB（之后浏览器缓存会快很多）。
