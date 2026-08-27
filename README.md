# official2.sligenai.cn

Chorify AI 官网的独立静态部署仓库。

## 文件

- `index.html`：可直接部署的自包含页面，图片资源已内嵌，不需要额外安装依赖。

## 服务器

- 部署目录：`/home/donxu/webServer`
- 域名：`official2.sligenai.cn`

## 更新流程

1. 更新并提交 `index.html`。
2. 推送到远程 Git 仓库。
3. 登录服务器，在 `/home/donxu/webServer` 执行 `git pull --ff-only`。

