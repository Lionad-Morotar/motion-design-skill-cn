<p align="center">
  <img
    src="https://lottie.host/cdb5e749-f393-4333-ad23-8200f121e8d3/Z4sIS9xKDC.svg?v=1"
    alt="dotLottie 动画"
    width="550"
  />
</p>


# 运动设计 Skill

适用于 AI 智能体的通用运动设计原则。哲学优先，实现无关。

教导智能体像运动导演一样思考——在编写任何动画代码之前，先选择正确的时间节奏、缓动曲线、编排方式和情感意图。适用于任何动画系统（CSS、Framer Motion、GSAP、Lottie、Spring 等）。

## 安装

```bash
npx skills add LottieFiles/motion-design-skill
```

支持 [40+ 智能体](https://skills.sh)，包括 Claude Code、Cursor、Codex、GitHub Copilot 等。

## 包含内容

**核心** (`SKILL.md`) — 快速参考，包含 8 步检查清单、运动个性原型、持续时间/缓动曲线表、属性选择指南、常见模式和质量规则。

**哲学** (`director/`) — 深入探讨三大支柱、迪士尼 12 原则（适配 UI）、情感到运动的映射、编排、叙事结构和上下文适配。

**模式** (`patterns/`) — 即用的配方，涵盖入场/退场动画、状态反馈（成功、错误、加载、悬停）、环境/持续运动，以及多元素编排。

**参考** (`reference/`) — 时间和缓动曲线查询表、属性选择指南、质量检查清单，以及常见动画问题的故障排查。

## 激活时机

当你正在处理以下内容时，本 skill 会激活：

- UI 动画（按钮、卡片、模态框、页面过渡）
- 微交互和反馈动画
- 加载、成功或错误状态
- 滚动触发或基于进度的动画
- 建立品牌运动识别
- 多元素编排和序列化

## 示例提示词

```
为这些卡片组件添加一个俏皮的入场动画
```

```
为这个表单提交按钮创建加载 → 成功 → 错误的状态过渡
```

```
编排这个仪表板的入场序列——先主图表，然后统计卡片，再侧边栏
```

```
审查我的动画代码并基于运动设计原则提出改进建议
```

## Skill 结构

```
skills/motion-design/
├── SKILL.md                          # 主 skill 说明（< 500 行）
├── director/
│   ├── core-philosophy.md            # 三大支柱深入探讨
│   ├── decision-framework.md         # 完整决策流程
│   ├── disney-principles.md          # 12 原则，适配 UI
│   ├── motion-personality.md         # 4 种原型 + 品牌识别
│   ├── emotion-mapping.md            # 情感 → 运动转换
│   ├── choreography.md              # 多元素协调
│   ├── narrative-structure.md        # 微观故事框架
│   └── context-adaptation.md         # 平台、无障碍、性能
├── patterns/
│   ├── entrance-exit.md              # 入场/退场配方
│   ├── state-feedback.md             # 成功、错误、加载、悬停
│   ├── ambient-continuous.md         # 循环、呼吸、视差
│   └── multi-element.md             # 交错 + 编排配方
└── reference/
    ├── timing-easing-tables.md       # 持续时间 + 缓动查询
    ├── property-selection.md         # 属性通信指南
    ├── quality-checklist.md          # 评估标准
    └── troubleshooting.md           # 动画异味 + 修复
```

## 许可证

MIT
