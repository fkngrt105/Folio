# 🎞️ 暗房回信 · Folio (v3.2)

> **把选片当作创作，让反馈慢半拍发生。**  
> 一款面向认真拍照与修图者的选片手记与异步盲评工作台。抛弃废片堆砌与即时信息流噪音，用纯前端轻量化架构 + 云端暗房短链接与公共画廊，记录挑片理由、光影思路与克制的同好盲评。

![Architecture](https://img.shields.io/badge/Architecture-Single--File_HTML-2C2A27)
![Backend](https://img.shields.io/badge/Cloud_Sync-Supabase-3ECF8E?logo=supabase&logoColor=white)
![Version](https://img.shields.io/badge/Version-v3.2-C88A36)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## ✨ 核心特性

- **🧭 审美视差四象限罗盘（聚光聚焦 & 坐标跃迁）**：默认展示拍摄者自评落点；点击任意作品进入**聚焦态**（其余虚化半透明），轻点切换即可在**「作者自评位」与「大众均分位」**之间平滑跃迁对比视差，清晰洞察审美落差。
- **🖼️ 美术馆双列画廊墙（30 日轮换展）**：去蜡烛化纯净展墙陈列，以左右双列错落画框展示公开作品；路人先纯粹看图盲评打分，投出直觉分后才揭晓拍摄者手记、机身参数与全网观众均分对比。
- **🔗 干净短链接云端暗房（`?roll=xxxxxx`）**：一键冲印受邀盲评短链接发给好友（30 天有效，支持多人复用独立打分），同好盲评寄出后留存双向足迹，拍摄者随时点击 **「🎞️ 显影已收到的回信」** 慢半拍主动揭晓。
- **🫧 极简留白界面 & 双语视觉校准**：将长段说明收进按需展开的 `ⓘ` 信息气泡，支持 URL Hash 路由记忆（刷新稳稳停留在当前 Tab），内置原生二进制 JPEG EXIF 解析与中英文（ZH / EN）自适应排版。

---

## 🚀 快速开始

### 1. 在线体验（GitHub Pages）
打开仓库绑定的 GitHub Pages 网址即可在手机或电脑浏览器直接使用：
- 点击右下角 **「+ 挑片」** 上传精选成片，轻点预设起手胶囊填写拍摄者手记并拖动滑块给出自评满意分。
- 在 **「暗房」** 罗盘点击单张作品聚焦对比自评与大众均分；在 **「画廊」** 一键投递作品参与 30 日公共展。
- 切换至 **「回信」** 冲印 `?roll=xxxxxx` 短链接分享给好友，收到回信后点击显影揭晓盲评。

### 2. 自托管部署（免费云端暗房配置）
1. 在 [Supabase](https://supabase.com) 创建免费项目，建立 `folio_rolls`、`folio_replies` 与 `folio_public` 三张数据表并开启公开读写策略。
2. 在 `index.html` 顶部的 `SUPABASE_URL` 与 `SUPABASE_ANON_KEY` 填入你的项目地址与 Publishable Key。
3. 上传 `index.html` 至 GitHub 仓库并开启 **Settings → Pages** 即可拥有个人专属云端暗房与公共画廊。

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源发布。

---

*Co-crafted with Gemini ✨*
