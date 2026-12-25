<p align="center">
  <img src="icon.png" width="96" alt="AlmondChatTranslated">
</p>

<h1 align="center">AlmondChatTranslated · 杏仁秒译</h1>
<p align="center">复古掌上词典风格 · 多接口极速 FFXIV 实时聊天与招募板翻译插件</p>

## 关于

**AlmondChatTranslated** 基于 [kelvin124124/ChatTranslated](https://github.com/kelvin124124/ChatTranslated)（AGPL-3.0）重构与持续开发，移除了原版冗余且易失效的多后端与在线语言检测端口，专为 **DeepSeek API** 深度精简与性能优化。

## 核心特性

- **多接口极速直连 + 晚高峰主备自动兜底**：内置 **DeepSeek、阿里云百炼 (Qwen)、智谱 BigModel (GLM-4-Flash 免费)、火山引擎方舟、硅基流动、腾讯混元、Google Gemini、本地 Ollama (0ms 离线)** 与自定义 OpenAI 兼容接口一键预设（切换自动记住各家 Key）；支持 **主备双线路 + 慢请求竞速秒切 (Hedged Failover)**，主接口卡排队超过设定秒数或报错时自动并发调用备用接口，配合 SSE 流式传输大幅消除晚高峰超时。
- **零网络开销本地语言识别**：基于 Unicode 字符集、简繁日特征词与游戏术语库在本地 0ms 完成语言预检，精准跳过中文对话、纯坐标链接、单字符标记与攻略代号（`MT`、`H1`、`D1`、`o/` 等）。
- **真正隐藏原文 + 保留游戏链接**：开启「仅显示译文（隐藏原文）」时直接拦截原始外语消息并输出 `[译]` 译文，自动保留可点击的物品、地图坐标与招募链接；遇到无需翻译或网络超时自动安全回退显示原文。
- **高可靠并发与熔断保护**：支持请求合并去重、LRU 翻译缓存原子落盘、严格总超时控制、连续故障自动熔断与连接池自愈，主线程安全派发聊天输出。
- **中文发话秒翻（免 `/tr` 直发 + 指令双模式）**：内置中→日/英 FF14 玩家术语表与 0ms 高频社交短语直出，支持**免 `/tr` 在指定频道直接打中文自动翻译发送**（默认仅对小队/团队/说话/喊话/呼喊生效，不干扰中文部队/通讯贝，句首加 `!` 可随时发中文原文）；同时支持 `/tr`、`/trp`、`/trs`、`/tra`、`/trsh`、`/trfc`、`/trr` 指定频道发话，支持直发模式与 `/ok` 预览确认模式。
- **复古卡西欧掌上电子词典界面（双主题 + 像素字体 + 14 种语言含沉浸式脚本）**：纯 `ImDrawList` 矢量绘制 2000 年代掌上词典外壳、STN 点阵液晶屏与 FF14 频道 LED 实体按键排，支持 **珍珠银（日间 STN）** / **暗夜背光（夜间 EL）** 双主题与严格 `ImRaii` 样式隔离；内置 Fusion Pixel 像素字体与 14 种界面语言（含文言文及艾欧泽亚文、东方文字、古代文字、诺弗兰特文字 4 种沉浸式脚本）。

## 安装与快速开始

1. 在聊天框输入 `/xlsettings` 打开卫月设置，在 **自定义插件仓库** 中添加：

   `https://raw.githubusercontent.com/hyirax/AlmondPlugins/main/pluginmaster.json`

2. 在 `/xlplugins` 中搜索 **AlmondChatTranslated** 安装并启用。
3. 输入 `/act` 打开主面板，在 **DeepSeek** 页面填入 `sk-` 开头的 API Key，点击 **测试连接并查余额** 即可开始使用。

## 常用指令

| 指令 | 说明 |
| :--- | :--- |
| `/act`（或 `/pchat`） | 打开实时翻译与主面板 |
| `/act config` | 直接打开 DeepSeek 接口配置页 |
| `/act on` / `/act off` | 开启 / 暂停实时翻译 |
| `/act integration` | 切换是否将译文输出到游戏聊天框 |
| `/tr <中文>` | 按 FF14 术语翻译为外语（支持 `/tr /p 内容` 指定频道、`/tr auto` 开关免指令直译、`/tr mode` 切换直发/预览、`/tr cancel` 取消） |
| `!中文原文` | 开启免 `/tr` 直译后，在句首加 `!` 或 `！` 跳过翻译直接发送原文 |
| `/trp` `/trs` `/tra` `/trsh` `/trfc` `/trr` | 分别翻译并发送到小队 / 说话 / 团队 / 喊话 / 部队 / 回复私聊 |
| `/ok`（或 `/trok`） | 在预览确认模式下确认并发送当前预览译文 |

## 许可协议

遵循原项目 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE.md)。
