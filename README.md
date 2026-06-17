# 法律监管资讯网页发布说明

这个目录是可直接发布的静态网站。

入口文件：

- `index.html`

发布方式任选一种：

1. Netlify：登录 Netlify，选择 Add new site -> Deploy manually，把整个 `public` 文件夹拖进去。
2. Vercel：创建新项目，上传或连接包含 `public/index.html` 的仓库。
3. GitHub Pages：把 `public/index.html` 放到仓库根目录或 `docs/` 目录，然后开启 Pages。
4. 公司服务器：把 `public/index.html` 上传到静态网站目录，例如 Nginx/Apache 的 web root。

当前网页是纯前端静态页面，不需要数据库或后台服务。
