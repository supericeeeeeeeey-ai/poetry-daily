# Poetry Daily / 今日诗笺

一个本地优先的每日诗词 Electron 应用，支持按意象、作者、标题和诗句检索，也可通过兼容 OpenAI Chat Completions 的接口生成一首更贴合关键词的推荐。

## 功能

- 内置诗词库与多关键词检索
- 每日文案、随机换诗和收藏状态
- 可选 AI 推荐，API Key 只保存在浏览器本地
- Electron 桌面版，可离线使用本地检索

## 运行

```powershell
npm ci
npm start
```

## AI 配置

在应用右上角打开设置，填写接口地址、模型名称和 API Key。API Key 只写入当前设备的 `localStorage`，不会进入仓库。不要在源码或构建产物中硬编码真实密钥。

如果接口服务需要自定义域名或模型名称，请按服务商文档填写。未配置 AI 时，本地检索功能仍可正常使用。

## 构建

```powershell
npm run build
```

## 技术栈

Electron、HTML、CSS、JavaScript。
