# 🎞️ 暗房回信 · Folio (v2.0)

> **把选片当作创作，让反馈慢半拍发生。**  
> 一款面向认真拍照与修图者的选片手记与异步盲评工作台。抛弃废片堆砌与即时信息流噪音，用纯前端轻量化架构 + 云端暗房短链接，记录挑片理由、光影思路与克制的同好盲评。

![Architecture](https://img.shields.io/badge/Architecture-Single--File_HTML-2C2A27)
![Backend](https://img.shields.io/badge/Cloud_Sync-Supabase-3ECF8E?logo=supabase&logoColor=white)
![Version](https://img.shields.io/badge/Version-v2.0.0-C88A36)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ 核心特性

- **🔗 干净短链接云端暗房（`?roll=xxxxxx`）**：接入轻量云端同步引擎，点击「分享暗房链接」即可生成受邀盲评短链接发给任意平台同好，对方点开即看、无需导入长文本口令。
- **🎞️ 主动显影揭晓机制（慢半拍反馈）**：同好在只读展台完成盲评并寄出回信后，作品主页保持静默；拍摄者随时点击顶部 **「🎞️ 显影已收到的回信」** 一键揭晓所有新增打分与罗盘位移。
- **🧭 审美视差四象限罗盘**：支持「盲评模式」隐藏拍摄者自评分（`1.0★ ~ 5.0★`），揭晓瞬间对比「拍摄者自评」与「同好均分」，自动划分双高共识、意外惊喜、自我偏爱与练手草稿四象限。
- **💊 画框外清晰短胶囊 + 点击气泡**：零遮挡呈现完整画面，照片正下方提纯展示「📷 机身」「⚙️ 光学参数」「📍 城市/机位」大字号触控胶囊，点击任意胶囊原地展开深色气泡查看完整参数与脱敏地理信息。
- **🔒 三档机位地理隐私 & 原生 EXIF 解析**：内置原生二进制 JPEG EXIF 解析器，默认自动剥离原图精确 GPS 经纬度仅保留城市级标签，支持完全隐藏或仅对密友公开手写机位。

---

## 🚀 快速开始

### 1. 直接在线体验（GitHub Pages）
打开仓库绑定的 GitHub Pages 网址即可在手机或电脑浏览器直接使用：
- 点击左上角 **「+ 挑片入库」** 挑选 1～4 张精选成片（手机端建议从「文件」选取原图以保留完整 EXIF）。
- 填写挑片手记并拖动滑块给出自评满意分，入库后内置演示样片与空示例文件夹自动隐藏。
- 点击 **「🔗 分享暗房链接」** 生成 `?roll=xxxxxx` 短链接分享给同好，收到回信后点击 **「🎞️ 显影已收到的回信」** 揭晓盲评。

### 2. 自托管部署（免费云端暗房配置）
1. 在 [Supabase](https://supabase.com) 创建免费项目，建立 `folio_rolls` 与 `folio_replies` 两张数据表并开启公开读写策略。
2. 在 `index.html` 顶部的 `SUPABASE_URL` 与 `SUPABASE_ANON_KEY` 填入你的项目地址与 Publishable Key。
3. 上传 `index.html` 至 GitHub 仓库并开启 **Settings → Pages** 即可拥有个人专属云端暗房。

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源发布。

---

*Co-crafted with Gemini ✨*
