# Cuelet — 把任意图片，反推成可复用的提示词

> 右键网页上任意图片，用 AI 视觉模型一键反推出可直接用于 **Midjourney / Stable Diffusion / Flux** 的提示词。
> EN / 中 / 日 / JSON 四种输出 · 整页批量 · 本地历史 · 可存入 Eagle · 纯本地。

**👉 展示页（GitHub Pages）：** https://yiteppp-glitch.github.io/cuelet/
**👉 下载安装包：** [cuelet-v1.5.1.zip](cuelet-v1.5.1.zip)

---

## 安装（Chrome / Edge）

1. 下载并解压 `cuelet-v1.5.1.zip`，会得到一个名为 `cuelet` 的文件夹。
2. 打开 `chrome://extensions`（Edge 为 `edge://extensions`），右上角开启 **开发者模式**。
3. 点 **加载已解压的扩展程序 / Load unpacked**，选择刚解压出的 `cuelet` 文件夹。
4. 工具栏出现 Cuelet 图标即安装成功。开箱即用（已内置网关与 Key）。

## 用法

- **右键单图**：任意网页图片上右键 →「Cuelet：生成提示词」，右下角弹卡片自动分析；或快捷键 `⌘⇧S` / `Ctrl+Shift+S` 选取单图。
- **整页批量**：工具栏图标 →「扫描本页图片」，或右键「Cuelet：批量扫描本页图片」（`⌘⇧Y` / `Ctrl+Shift+Y`），勾选后批量反推、一次导出。
- **四种输出**：卡片里切 `EN / 中 / 日 / JSON`，点复制；或一键发送到你的绘图工具。
- **本地历史**：缩略图 + 提示词留底，可切语言、复制、导出 JSON/CSV。
- **存入 Eagle**（可选）：把图与提示词归档进 Eagle 参考库（备注 + 标签 + 来源页）。

## 设置

点工具栏 Cuelet 图标 → ⚙ 设置：支持 OpenAI / Gemini（OpenAI 兼容）/ OpenRouter / 自定义网关，填入支持图片输入的多模态模型的 Base URL、Key、模型名，点「测试连接」即可。默认模型 `gemini-3.5-flash`。

## 隐私

设置与历史只存在你的浏览器（`chrome.storage.local`）；图片只发往你配置的模型接口，没有中间服务器。Eagle 存图走本机 `localhost:41595`，数据不出本机。

---

> 个人项目。安装包已内置可用的 API Key，仅供试用；如长期使用请在设置页换成你自己的 Key。自带 Key 公开分发，风险自负。

Manifest V3 · 纯本地 · 自带 Key · v1.5.1
