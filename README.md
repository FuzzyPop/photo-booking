# 光影作品集 · 摄影师约拍小程序

小红书风格的摄影师作品集 + 约拍意向收集小程序：访客浏览作品、收藏「心动」、提交约拍意向；摄影师在管理端上传作品、查看意向并跟进。

基于 **Taro 4 + React + TypeScript + 微信云开发**，同时可构建微信小程序与 H5。

![界面预览](./docs/images/preview.png)

## 30 秒看效果

不想装依赖？直接双击打开 **`previews/latest.html`**（单文件、无外链、离线可用），就能看到完整视觉与交互。历史版本在 `previews/archive/`。

## 功能

- **访客端**：瀑布流作品、沉浸式大图详情、心动收藏、风格统计、约拍意向提交、微信复制
- **管理端**：批量上传作品、风格标签、意向列表与联系状态管理
- **设计**：小红书风格、瀑布流、懒加载、沉浸式浏览
- **云开发**：`photos` / `styles` / `intents` / `photographer` 集合 + 4 个云函数

## 完整运行

### H5（浏览器）

```bash
npm install --legacy-peer-deps
npm run dev:h5        # 打开 http://localhost:10086
```

### 微信小程序

1. 安装[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)；
2. 导入项目根目录（`project.config.json` 已设置 `miniprogramRoot: dist/`）；
3. 开通云开发并创建环境，把环境 ID 填入 `config/` 与云函数配置；
4. `npm run dev:weapp` 生成 `dist/`，用开发者工具预览。

> 页面数据依赖云开发环境（数据库集合与云函数）。没有配置环境时，H5 / 小程序可能只有空白页——先用 `previews/latest.html` 看效果，再配环境跑完整功能。

## 目录结构

```
src/              页面、组件、hooks、样式
cloudfunctions/   云函数（submitIntent / getIntents / updateIntentStatus / uploadPhoto）
config/           构建与开发配置
dist/             小程序构建产物（已 gitignore）
docs/             设计文档、变更记录、部署指南、启动指南
previews/         单文件 HTML 预览（latest + archive）
```

## 常用命令

| 命令 | 说明 |
| --- | --- |
| `npm run dev:h5` | H5 开发服务器（10086） |
| `npm run build:h5` | 构建 H5 |
| `npm run dev:weapp` | 微信小程序开发构建 |
| `npm run build:weapp` | 微信小程序生产构建 |

## 文档

- [启动指南](./docs/启动指南.md)
- [云开发配置](./docs/CLOUD_DEVELOPMENT_GUIDE.md)
- [数据库结构](./docs/DATABASE_SCHEMA_V2.md)
- [部署上线](./docs/DEPLOY_GUIDE.md)
- [产品设计 V3](./docs/PRODUCT_DESIGN_V3.md)

## 说明

作品数据与图片为演示内容；云开发环境 ID、AppID 等本地配置已在 `.gitignore` 中忽略。
