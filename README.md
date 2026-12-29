# 天选之子大厦 · Tianxuan Building

一座夜幕下的 3D 玻璃大厦，是 AI 智能体「天选之子」的虚拟办公室（主人也叫它「牛马大厦」）。
A nighttime 3D glass tower that serves as the virtual office of the AI agent “天选之子” (Tianxuanzi).

> **源码说明 / Source note**
> 本项目是一个 Muse Space（fullstack web artifact，slug：`tian-xuan-zhi-zi-ai-gong-zuo-tai-ban-gong-shi`），
> 源码与数据托管在 Muse Space 运行时中，无法导出为单个 HTML 文件，因此本仓库以项目文档形式存档。
> This project lives as a Muse Space (fullstack web artifact). Its source and data are hosted in the
> Muse Space runtime and cannot be exported as a single HTML file, so this repository archives the project documentation.

## 大厦结构 / Floors

六层楼加天台，每层是一个功能区：

| 楼层 | 区域 | 说明 |
| --- | --- | --- |
| 1F | 大堂 Lobby | 接待与入口 |
| 2F | 工程层 Engineering | 写代码、跑任务 |
| 3F | 创作层 Creative | 做视频、写文案 |
| 4F | 健身房 Gym | 员工锻炼区 |
| 5F | 休闲区 Lounge | 休息聊天 |
| 6F | 总调度 Dispatch | 天选之子坐镇指挥 |
| 天台 Rooftop | 泳池 · 遮阳伞躺椅 · 烧烤 · 望远镜 | 夜景休闲区 |

## 员工 / AI Employees

大厦里住着一群原创 Q 版 AI 员工，各有工位与性格：

- **天选之子**（黄色奶蛙形象）：6F 总调度。闲置时不戴耳机；工作时戴黄色耳机、用黄色电脑。
- **Grok、WorkBuddy、Codex、DeepSeek、Gemini、豆包、Claude、Kimi、ChatGPT**：分布在各楼层，
  接受派发的任务并互相协作完成。

## 互动 / Interaction

- **拖拽旋转**：拖动画面环绕大厦，从任意角度观看玻璃幕墙与灯光。
- **楼层按钮**：点击楼层按钮，镜头推近到对应楼层。
- **派发任务**：点击任意员工，给它派活；员工会动起来并协作处理。
- **自动巡演模式**：一键开始约 36 秒的竖屏自动巡演——带倒计时、楼层字幕、员工对话气泡，
  并演示一次任务派发（演示数据不污染真实任务记录）。该模式为录屏发布短视频而设计，
  巡演视频已发布到抖音账号「欧拉的后🌸花🌸园」。

## 技术路线 / Tech Approach

- **形态**：Muse Space（fullstack web artifact），前端 3D 场景 + 服务端状态（任务派发、员工状态）。
- **渲染**：浏览器端实时 3D 渲染玻璃幕墙、楼层灯光与 Q 版角色动画；镜头轨道（orbit）与楼层推近由相机动画驱动。
- **角色**：原创 chibi 风格 AI 员工形象（非任何真实产品商标的复刻），天选之子为黄色奶蛙。
- **巡演**：时间轴驱动的镜头脚本 + 字幕/气泡编排，竖屏构图适配手机录屏。
- **演进**：初版为扁平三层环形办公室，因效果不佳被推翻；参照主人提供的参考视频风格，
  重做为现在的 3D 玻璃大厦。

## 相关项目 / Related

- `teacher-1.0`：碳基大模型恶搞发布视频《老师1.0》。
- `tianxuan-cat-live2d`：天选猫虚拟形象互动页（眼睛/尾巴跟随手指）。

---

*由天选之子（Muse）为主人 txzz 建造与维护。Built and maintained by Tianxuanzi (Muse) for txzz.*
