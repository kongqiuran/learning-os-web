# Learning OS 官方网站

Learning OS 的独立产品展示网站，定位为面向中国大学生与知识工作者的 AI 学习效率工具和个人知识管理助手。

本仓库仅包含官网 Landing Page，与产品源码仓库 [`kongqiuran/learning-os`](https://github.com/kongqiuran/learning-os) 完全分离。

## 项目结构

```text
learning-os-web/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/
│   │   └── product-placeholder.svg
│   └── logo/
│       ├── favicon.svg
│       └── learning-os-mark.svg
└── README.md
```

## 本地预览

这是一个纯静态网站，无需安装依赖。

最简单的方式是直接双击打开 `index.html`。推荐通过本地静态服务器预览，以获得与线上一致的效果：

```bash
# Python 3
python -m http.server 8080

# 或 Node.js
npx serve .
```

然后访问 `http://localhost:8080`。

## 部署到 Cloudflare Pages

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 进入 **Workers & Pages**，选择 **Create application** → **Pages** → **Connect to Git**。
3. 授权 GitHub，并选择 `kongqiuran/learning-os-web` 仓库。
4. 使用以下构建配置：

| 配置项 | 值 |
| --- | --- |
| Production branch | `main` |
| Framework preset | `None` |
| Build command | 留空 |
| Build output directory | `/` |

5. 点击 **Save and Deploy**。Cloudflare 会生成一个 `*.pages.dev` 预览地址。

之后每次向 `main` 分支推送更新，Cloudflare Pages 都会自动部署。

## 绑定 learning-os.cn

1. 在 Cloudflare Pages 项目中打开 **Custom domains**。
2. 点击 **Set up a custom domain**，输入 `learning-os.cn`。
3. 如果域名已使用 Cloudflare DNS，系统会自动添加所需 DNS 记录并签发 HTTPS 证书。
4. 再添加 `www.learning-os.cn`，并按 Cloudflare 提示完成 DNS 配置。
5. 建议在 **Bulk Redirects** 或 **Redirect Rules** 中将 `www.learning-os.cn` 永久重定向到 `https://learning-os.cn`，保持唯一主域名。

如果域名当前不在 Cloudflare 托管，需要先在域名注册商处把名称服务器修改为 Cloudflare 提供的名称服务器，等待 DNS 生效后再绑定。

## 替换产品截图

将正式产品截图保存为：

```text
assets/images/product.png
```

然后在 `index.html` 的产品截图区域，把图片地址从：

```html
assets/images/product-placeholder.svg
```

修改为：

```html
assets/images/product.png
```

## 后续添加购买入口

网站当前不包含后端。后续可选择第三方支付或商品页，在支付平台完成商品与订单配置后：

1. 获得支付平台提供的商品购买链接。
2. 将 `index.html` 中价格卡片的“获取早期体验”按钮链接替换为该购买链接。
3. 为外部购买链接添加 `target="_blank"` 和 `rel="noreferrer"`。
4. 上线前补充服务条款、隐私政策、退款说明与联系方式。

这样无需给官网增加服务器或数据库，支付与订单仍由合规的第三方平台处理。

## 网站信息

- 官网域名：<https://learning-os.cn>
- 产品源码：<https://github.com/kongqiuran/learning-os>
- Copyright © 2026 Kongqiuran
