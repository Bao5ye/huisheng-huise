# 绘声绘色 v0.6.1 · Node.js 部署说明

六类创作身份与儿童手绘入口均已接入。服务器同时提供首页和魔法画框。[English](../DEPLOYMENT.en.md)

| | Windows 本地版 | 网页版 |
|---|---|---|
| 适合场景 | 馆员电脑、活动现场一体机 | 读者用手机或平板扫码使用、多台设备共用 |
| 密钥 | 用户在页面里填写，加密存在本机 | 管理员写在服务器环境变量里，读者看不到 |
| 访问控制 | 只有本机能访问 | 可设访问码，按 IP 限流 |

> 注意：网页版需要一个能运行程序的服务器（例如腾讯云**云托管**）。纯静态托管无法隐藏密钥，不能用来部署网页版。

## 一、腾讯云云托管（推荐）

1. 把本文件夹整体上传（或推送到代码仓库），云托管会自动识别 `Dockerfile`。
2. 服务端口填 `8080`。
3. 在“环境变量”里填写：

| 变量 | 是否必填 | 说明 |
|---|---|---|
| `DEEPSEEK_API_KEY` | 必填 | DeepSeek 密钥，在 platform.deepseek.com 创建 |
| `ARK_API_KEY` | 推荐 | 火山方舟 API Key，用 Seedream 画图（默认 5.0 Flash，页面设置里可改选 5.5 或其他编号），默认手绘模式还需单独开通方舟视觉模型 |
| `MINIMAX_API_KEY` | 可选 | MiniMax 按量付费密钥；与 `ARK_API_KEY` 至少填一个 |
| `TENCENT_SECRET_ID` / `TENCENT_SECRET_KEY` | 可选 | 腾讯云语音合成，用于朗读，请使用专用子账号 |
| `DEEPSEEK_WRITE_MODEL` | 可选 | 写故事用的模型，默认 `deepseek-v4-pro` |
| `ACCESS_CODE` | 建议填 | 访问码。读者打开网页需先输入，防止陌生人消耗额度 |
| `RATE_LIMIT_PER_HOUR` | 可选 | 每个 IP 每小时最多请求次数，默认 600（一本 8 页绘本约 20 次） |
| `DEEPSEEK_MODEL` | 可选 | 默认文字模型，默认 `deepseek-v4-flash` |

4. 部署完成后访问分配的域名即可。健康检查路径：`/healthz`。

## 二、任意一台装有 Node.js 18+ 的服务器

在运行环境中安全设置上表所需变量，然后进入 node-server 目录执行 `node server.js`。默认端口为 8080，可用 PORT 更改。不要把真实密钥写进代码、命令历史或镜像。

## 三、升级与验收

1. 保留原有环境变量，更新整个 node-server 目录并重启服务。容器部署须重建镜像。请在域名根路径提供服务，同时转发 /api/、/config.js、/index.html 和 /huakuang.html。
2. 检查 /healthz 和 /api/status。后者应返回 version 0.6.1。text、ark、tts 表示已配置，实际权限请另行测试。
3. 在首页输入访问码，打开幼儿园教师和小学低年级教师。再从首页进入手绘模式，点击“设置”中的“逐个测试”。使用已授权且不含个人信息的样画测试插图和朗读。调用可能计费。
4. 识图与生图分别使用 /api/ark/chat/completions 和 /api/ark/images/generations，保留原 /api/seedream/images/generations。自定义方舟接口可用 ARK_CHAT_URL 和 ARK_URL。ARK_CHAT_MODELS、DEEPSEEK_MODELS 为逗号分隔的可选模型列表，覆盖时请保留实际使用的模型。
5. 使用 HTTPS，配置访问码和用量限制。反向代理应覆盖外部提供的 X-Forwarded-For。缺少腾讯云语音凭据时使用设备朗读。
