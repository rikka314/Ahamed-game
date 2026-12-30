![AhaMed Doctor Game · 标准病人问诊演练](.github/readme/banner.svg)

**从一句「今天哪里不舒服？」开始。** AhaMed 从 30 个虚构病例中随机分配一位标准病人。你可以自由追问，在同一个输入框里说出最终诊断，再看总分和六项分数。选择「再来一局」即可接诊下一位病人。

[本地运行](#本地运行) · [对话工作台](game/README.md) · [模型说明](model/README.md) · [共享契约](share/README.md) · [版本限制](#版本限制)

> 仅供模拟问诊与教学练习。模型回复可能包含事实错误，请勿用于真实诊疗。

## 本地运行

从仓库根目录进入 [game/](game/)，启动独立的 Next.js 应用。

```bash
cd game
npm install
npm run dev
```

打开 [localhost:3020](http://localhost:3020/)。实际问诊需要服务端配置可用的模型服务和密钥。配置缺失或服务失败时，系统会提示错误。配置要求与测试命令见[游戏层说明](game/README.md)。

| 入口 | 可以做什么 |
| --- | --- |
| [标准病人工作台](game/app/page.tsx) | 从随机分诊开始问诊，明确表达最终诊断后自动评分。刷新页面可恢复会话。 |
| [二维诊所预览](http://localhost:3020/world-preview) | 用键盘或触摸移动，靠近病人触发互动。场景使用占位素材。 |

## 开发结构

- [game/](game/) 使用 Next.js 16、React 19 和 TypeScript。服务端负责接入模型，浏览器接收允许展示的字段。Phaser 4 负责二维预览、碰撞和输入。仓库根目录的 Next.js 15 应用保留作早期集成原型。
- [model/](model/) 负责病例、患者模拟、检查、评分和评测，使用 SQLite 持久化会话。未披露的病例事实、标准答案及评分规则保留在服务端。
- [share/](share/) 定义双方共用的数据结构、JSON Schema、状态机和契约测试。详见[共享层设计](docx/baseknowledge/共享层基本内容.md)。

## 版本限制

当前对话版使用 r9 病例清单。E5 r3 候选版本的技术检查通过，但对话审核记录了事实错误，部分来源与许可评估尚未运行，整体结论为 `reported_with_failures`。详见[项目现状](AI_CONTEXT.md)。

正式 Tiled 地图、像素素材、IndexedDB 存档与诊所经营仍在规划中。二维场景的选型和实现顺序见[技术栈](docx/baseknowledge/技术栈.md)。
