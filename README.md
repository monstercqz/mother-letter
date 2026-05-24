# 一封给刘妍君女士的信

这是一个完全静态的生日与考试祝福页面，入口文件是 `index.html`。  
它不依赖服务器、不依赖外部字体或图片，适合部署到长期可访问的静态托管平台。

## 本地打开

直接双击 `index.html` 就可以在浏览器里预览。

## 生成微信可打开的长期链接

推荐用 GitHub Pages，链接稳定且免费：

1. 新建一个 GitHub 仓库，例如 `mother-letter`。
2. 上传本文件夹里的 `index.html` 和 `README.md`。
3. 在仓库页面进入 `Settings`。
4. 找到 `Pages`。
5. `Source` 选择 `Deploy from a branch`。
6. `Branch` 选择 `main`，目录选择 `/root`。
7. 保存后等待 1 到 3 分钟。
8. GitHub 会生成一个类似这样的链接：

```text
https://你的用户名.github.io/mother-letter/
```

这个链接可以直接发到微信里，手机和电脑都能打开。

## 备用发布方式

如果不想用 GitHub Pages，也可以用 Cloudflare Pages 或 Netlify：

- Cloudflare Pages：创建项目后上传这个文件夹，入口保持 `index.html`。
- Netlify Drop：把整个 `mother-letter` 文件夹拖进去，会自动生成链接。

## 修改内容

想改文字时，打开 `index.html`，搜索对应中文句子后直接修改即可。
