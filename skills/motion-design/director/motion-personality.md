# 动画个性（Motion Personality）

## 四种原型

### 活泼（Playful）

| 参数 | 取值 |
|-----------|-------|
| Duration | 150-300ms |
| Easing | ease-out-back / 弹性弹簧 |
| Overshoot | 10-20% |
| Paths | 弧线与曲线，绝不直线 |
| Squash-stretch | 是，在撞击时 |

特征：弹跳落定、按压时挤压拉伸、旋转摇摆、明亮色彩闪现、错落的交错时间。
适用：儿童应用、休闲游戏、社交媒体、庆祝场景、引导页、创意工具。

### 高端 / 奢华（Premium / Luxury）

| 参数 | 取值 |
|-----------|-------|
| Duration | 350-600ms |
| Easing | cubic-bezier(0.4, 0, 0.2, 1) |
| Overshoot | 0% |
| Paths | 平滑曲线，微妙的视差 |
| Squash-stretch | 从不 |

特征：缓慢淡入、微妙的缩放（98%→100%）、充足的停顿、最少属性（透明度+一个）、极致平滑。
适用：时尚、金融、奢侈品牌、高端 SaaS、作品集、编辑类。

### 商务 / 专业（Corporate / Professional）

| 参数 | 取值 |
|-----------|-------|
| Duration | 200-400ms |
| Easing | cubic-bezier(0.2, 0, 0, 1) |
| Overshoot | 0-3% |
| Paths |  mostly 直线，小弧线用于强调 |
| Squash-stretch | 否 |

特征：一致的时长、清晰的状态过渡、功能性动画、可预测的模式、统一的交错。
适用：企业、仪表盘、商业工具、后台管理、医疗健康、银行。

### 活力 / 动感（Energetic / Dynamic）

| 参数 | 取值 |
|-----------|-------|
| Duration | 100-250ms |
| Easing | ease-out-expo / 弹性 |
| Overshoot | 15-30% |
| Paths | 戏剧性的弧线、大位移、对角线 |
| Squash-stretch | 是，夸张 |

特征：大幅缩放变化（50-150%）、快速色彩过渡、粒子爆发、加速交错、大胆的边缘入场。
适用：游戏、体育、音乐、活动、营销、健身应用。

## 关键词匹配

| 关键词 | 原型 |
|----------|-----------|
| fun, whimsical, bouncy, cute, friendly | 活泼（Playful） |
| elegant, minimal, luxury, sophisticated | 高端（Premium） |
| clean, professional, business, dashboard | 商务（Corporate） |
| dynamic, energetic, bold, exciting | 活力（Energetic） |
| （未指定）+ UI | 商务（默认） |
| （未指定）+ illustration | 活泼（默认） |

## 品牌动画识别

为可识别的动画定义三个常量：

### 1. 标志性缓动（80% 的动画）
活泼：ease-out-back | 高端：(0.4,0,0.2,1) | 商务：(0.2,0,0,1) | 活力：ease-out-expo

### 2. 时长色板

| 层级 | 活泼 | 高端 | 商务 | 活力 |
|------|---------|---------|-----------|-----------|
| 快速 | 150ms | 350ms | 200ms | 100ms |
| 标准 | 250ms | 500ms | 300ms | 180ms |
| 缓慢 | 400ms | 800ms | 450ms | 300ms |

### 3. 入场模式
活泼：从下方弹跳进入 | 高端：缓慢淡入 + 缩放 98%→100% | 商务：从右侧滑入 + 透明度 | 活力：从边缘弹入 + 过冲

## 原型混合
- 90% 主原型；特定时刻可借用其他原型
- 个性切换需渐进过渡，不可突兀
- 示例：商务仪表盘仅在成功状态时借用活泼风格
