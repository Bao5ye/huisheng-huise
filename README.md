# 绘声绘色 · Huisheng Huise

**儿童 AI 绘本工坊 · AI Picture-Book Workshop for Children**

[中文](#中文说明) · [English](#english)

---

## 中文说明

面向公共图书馆儿童阅读推广的多智能体 AI 绘本生成应用。“绘”是 AI 绘制的插画，“声”是真人感的故事朗读。它为不同读者提供分层分众的界面，也能以较低成本用于图书馆的亲子阅读活动。

**v0.6.1 · 制作人　江苏大学苏文成**

[在线体验](https://bao5ye.github.io/huisheng-huise/) · [腾讯云部署](static/README.txt) · [Node.js 部署](node-server/README.md)

### Windows 11 本地版

[下载项目源码](https://github.com/Bao5ye/huisheng-huise/archive/refs/heads/main.zip)后完整解压，打开 `windows/` 文件夹，双击 `Start.bat` 免安装运行。首次使用请在“设置”中配置密钥。详见[本地版说明](windows/README.txt)。

新版为首页和角色选择页加入了动物插画，保留了大字和高对比度模式。首页有两个创作入口。

- **按身份创作**。选择下方六种身份之一。教师可以填写班级或年级、带读方式、共读主题与教学目标，生成逐页课堂互动提示和读后活动方案。
- **孩子的画变绘本**。面向 4–8 岁儿童。取得监护人同意后，拍摄或选择孩子的画，听孩子讲述，再将原画和孩子的话编成绘本。生成时会向所选模型服务商发送必要的内容，请先遮挡个人信息。

### 六类创作者

| 角色 | 界面特点 |
|---|---|
| 图书馆员 | 专业模式，可细调年龄分级、主题、画风、色调、镜头与人物一致性 |
| 幼儿园教师 | 适合小班、中班、大班和混龄班，侧重看图指认、模仿和集体回应 |
| 小学低年级教师 | 适合一、二年级，侧重图文预测、复述和同伴交流 |
| 父母 | 简洁向导，几步生成亲子共读绘本 |
| 爷爷奶奶 | 大字、高对比、语音提示与慢速朗读的适老设计 |
| 孩子 | 图画按钮加语音，不识字也能用 |

### 创作流程

选择身份 → 需求采集 → 故事策划梗概 → 完整故事（由使用者确认）→ 角色设定与分镜插画 → 阅读、朗读与导读问题

### 智能体与模型

- **文字**：DeepSeek，负责策划、写作、文学编辑、审校、分镜导演和共读导读
- **插画**：火山方舟 Seedream（5.0 Flash / 5.5 / 4.0）或 MiniMax。先生成角色三视图，再以三视图和第 1 页作为参考图，保持各页人物一致
- **朗读**：腾讯云超自然大模型 2.0 音色，提供讲故事、童声、方言等多种音色；没有后台服务时，退回设备自带语音

### 三种部署方式

| 目录 | 说明 |
|---|---|
| `windows/` | Windows 11 本地版。双击 `Install.bat` 安装，密钥经 Windows DPAPI 加密保存在本机 |
| `static/` | 腾讯云静态网站托管版。`static-site/` 上传到静态托管，`cloud-function/thf-proxy/` 部署为云函数代理 |
| `node-server/` | Node.js 服务端版（可用 Docker），通过环境变量配置密钥 |

v0.6.1 的 Windows、腾讯云静态托管和 Node.js 版均提供六类身份和手绘入口。GitHub Pages 是浏览器直连体验页，不提供共享密钥。更新服务器时请同时更新两份 HTML 和代理程序。

### 第一次创作

1. **先配置服务。** Windows 在“设置”填写密钥，机构版由管理员配置环境变量，读者按提示输入访问码。直连版需自备密钥，并受浏览器跨域访问限制。公共电脑不要记住密钥。
2. **按身份创作。** 用 DeepSeek 写故事，选择火山方舟 Seedream 或 MiniMax 画插图。选择身份、年龄与兴趣，确认梗概和正文，试画一页后生成全书。
3. **孩子的画变绘本。** 默认需要 DeepSeek 和火山方舟两把密钥。分别开通方舟视觉模型与 Seedream，进入魔法画框的设置点“逐个测试”。该测试不生成插图，仍需确认生图权限。选择 5.5 时请核对当前页面的画师设置。
4. **有声共读。** Windows 或服务器可配置腾讯云 SecretId 与 SecretKey。没有云语音时使用设备自带朗读。第三方模型可能收费。

公共文化机构可免费用于非商业阅读推广，展示时请注明“制作人：江苏大学苏文成”。

### 密钥安全

仓库中不包含任何 API 密钥。请在本地版的“设置”里填写密钥，或将其配置为服务器、云函数的环境变量。腾讯云 SecretKey 每次请求都要用来签名，切勿放进网页。

### 授权协议

本项目采用 **[PolyForm Noncommercial License 1.0.0](LICENSE.md)**。这是源码可见的非商业许可，不属于 OSI 认定的开源协议。

- ✅ 个人学习、研究、测试、兴趣项目等非商业用途
- ✅ 公益组织、教育机构、公共研究机构、公共图书馆、政府机构使用，不论经费来源
- ✅ 在非商业用途内修改和再分发，须保留 `LICENSE.md` 与 `NOTICE` 中的声明
- ❌ 任何商业用途，包括出售本软件、用于收费产品或服务、以营利为目的的运营

如需商业授权，请通过 GitHub 与版权人 [Bao5ye](https://github.com/Bao5ye) 联系。

生成的文字与插图由人工智能完成，用于阅读推广前请由馆员、教师或家长审阅。

---

## English

A multi-agent AI picture-book generator built for children's reading promotion in public libraries. *Huisheng Huise* (绘声绘色, "vivid in picture and sound") pairs AI-drawn illustrations with natural-sounding narration. It offers interfaces tailored to different readers and is designed for low-cost use in library family-reading programs.

**v0.6.1 · Created by Wencheng Su, Jiangsu University**

[Try online](https://bao5ye.github.io/huisheng-huise/) · [Deployment guide](DEPLOYMENT.en.md)

### Windows 11 app

[Download the project](https://github.com/Bao5ye/huisheng-huise/archive/refs/heads/main.zip), extract the entire archive, open `windows/` and double-click `Start.bat` to run without installing. Configure your API keys in Settings. See the [Windows instructions](windows/README.txt) in Chinese.

The illustrated home screen offers two ways to start. Large text and high contrast remain available.

- **Create by role**. Choose one of six roles. Teachers can specify the class, reading format, theme and learning objective to get page-by-page prompts and follow-up activities.
- **Turn a child's drawing into a book**. With guardian consent, children aged 4–8 can tell a story about their own drawing. Remove personal details before submitting any material to the selected AI providers.

### Six creator roles

| Role | Interface |
|---|---|
| Librarians | Professional mode with fine control over age level, theme, art style, palette, camera framing and character consistency |
| Kindergarten teachers | Picture spotting, imitation and group responses for preschool and mixed-age groups |
| Early elementary teachers | Prediction, retelling and peer discussion for grades 1 and 2 |
| Parents | A simple guided flow that produces a book for shared reading in a few steps |
| Grandparents | Senior-friendly design: large type, high contrast, voice prompts and slower narration |
| Children | Picture buttons and voice, usable before a child can read |

### Workflow

Choose a role → describe what you want → story outline → full story (confirmed by the user) → character sheet and illustrated pages → reading, narration and discussion questions

### Agents and models

- **Text**: DeepSeek, for planning, writing, literary editing, review, page direction and reading guides
- **Illustration**: Volcano Engine Seedream (5.0 Flash / 5.5 / 4.0) or MiniMax. A character turnaround sheet is drawn first, then the sheet and page 1 serve as references so characters stay consistent across pages
- **Narration**: Tencent Cloud natural-voice 2.0 TTS with storytelling, child and dialect voices; falls back to the device's built-in voice when no backend is available

### Three ways to deploy

| Folder | Description |
|---|---|
| `windows/` | Windows 11 local app. Double-click `Install.bat`; API keys are encrypted with Windows DPAPI and stored on the machine |
| `static/` | Tencent Cloud static website hosting. Upload `static-site/` to static hosting and deploy `cloud-function/thf-proxy/` as the proxy function |
| `node-server/` | Node.js server (Docker supported); keys are set as environment variables |

Windows, static hosting and Node.js v0.6.1 support both entry points and all six roles. GitHub Pages connects directly from your browser and supplies no shared keys. Update both HTML files and the proxy together.

### First book

1. **Connect services.** Enter keys in Windows Settings. For hosted use, an administrator supplies environment variables and readers enter an access code if required. Direct browser access depends on provider CORS support. Never save keys on shared devices.
2. **Create by role.** Use DeepSeek for writing and Ark Seedream or MiniMax for illustrations. Pick an age and interests, review the outline and text, then preview one illustration before creating the rest.
3. **Start from a drawing.** The default workflow uses DeepSeek and Ark keys. Enable vision and Seedream separately. The per-role tests in Magic Frame do not generate an illustration. Check the illustrator settings when selecting Seedream 5.5.
4. **Read aloud.** Set Tencent Cloud SecretId and SecretKey on Windows or the backend, or use device speech. Third-party usage charges may apply.

Public cultural institutions may use the software free of charge for noncommercial reading programs. Please credit Wencheng Su, Jiangsu University.

### Key security

This repository contains no API keys. Enter keys in the local app's Settings, or set them as server or cloud-function environment variables. The Tencent Cloud SecretKey signs every request and must never be placed in a web page.

### License

Licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE.md)**, a source-available noncommercial license (not an OSI-approved open-source license).

- ✅ Personal study, research, testing, hobby projects and other noncommercial purposes
- ✅ Use by charitable organizations, educational institutions, public research organizations, public libraries and government institutions, regardless of funding source
- ✅ Modification and redistribution for noncommercial purposes, keeping the notices in `LICENSE.md` and `NOTICE`
- ❌ Any commercial use, including selling the software, using it in paid products or services, or for-profit operation

For commercial licensing, please contact the copyright holder, [Bao5ye](https://github.com/Bao5ye), via GitHub.

Text and illustrations are AI-generated; please have a librarian, teacher or parent review them before use with children.

---

Copyright (c) 2026 [Bao5ye](https://github.com/Bao5ye)
