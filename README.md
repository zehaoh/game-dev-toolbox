# GameDev Toolbox

中文游戏开发工具与资源导航网站，使用纯静态 HTML/CSS/JavaScript 构建，可直接部署到 GitHub Pages。

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 发布到 GitHub Pages

1. 打开仓库 Settings → Pages。
2. Build and deployment 选择 **Deploy from a branch**。
3. Branch 选择 `main`，目录选择 `/(root)`，保存。
4. 等待 GitHub Pages 构建完成。

网站地址： https://zehaoh.github.io/game-dev-toolbox/

## 更新工具

当前工具数据放在 `index.html` 的 `tools` 数组中。每项包含名称、分类、简介、网址和标签。编辑数组即可更新导航。

## 功能

- 中文响应式界面
- 按分类筛选
- 名称、用途、标签全文搜索
- 免费 / 付费 / 开源 / 在线类型过滤
- 名称排序
- 本机收藏（localStorage）
