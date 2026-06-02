# AGENTS.md

## 项目说明

这是 `brücke` 医疗咨询服务网站的本地 HTML 原型项目。

当前页面包括：

- `index.html`
- `companies.html`
- `patients.html`
- `contact.html`
- `resources.html`


## 页面语言

网站页面本身保持纯英文。

不要在 `index.html` 里加入中文正文、中文按钮、`EN | 中文` 切换按钮或中英文切换脚本。表单里如果需要表达语言选项，也使用英文写法，例如 `English`、`Chinese`、`Both`。

`AGENTS.md` 可以使用中文，因为它是给项目维护者看的说明文档。

## 品牌定位

品牌名：`brücke`

`brücke` 有“桥”的含义，代表连接中国医疗资源、国际患者、医疗器械企业和注册合规服务。

整体气质：

- 简单
- 素雅
- 温暖
- 专业
- 国际化
- 有信任感
- 像一个现代 healthcare access platform
- 带一点轻量 AI 咨询入口的感觉

文案要克制、专业，不要承诺医疗效果或注册结果。

避免使用：

- guaranteed approval
- best doctors
- top hospital
- cure
- official certification
- FDA/NMPA approval guaranteed
- 100% success

可以使用：

- support
- guide
- coordinate
- help organize
- pathway review
- documentation support
- practical next step
- structured communication

## 核心业务

首页必须保留两个清晰入口：

- `For Companies`：医疗器械注册咨询服务
- `For Patients`：外国人来中国就医帮助服务

企业服务重点：

- product classification
- registration pathway review
- technical documentation
- product technical requirements
- registration testing support
- clinical evaluation strategy
- submission dossier preparation
- supplement response support

患者服务重点：

- hospital and doctor matching
- medical record review and translation
- appointment coordination
- travel and hospital visit planning
- companion and interpretation support
- follow-up communication
- remote consultation coordination

## Website Color & Visual Style Guide

这个项目是医疗器械法规咨询和跨境医疗资源连接网站，视觉要专业、干净、可信、国际化，不能像旅游网站、运动品牌、消费品活动页，也不要过度活泼或攻击性太强。

当前核心方向：

- 白底作为主视觉基础
- 蓝色用于导航、信息层级、栏目结构和专业身份
- 红色只用于 CTA、重要链接、active 下划线和关键操作提示
- 深蓝用于 footer、信任背书、数据区、法规能力总结等深色模块
- 正文使用黑灰和深蓝
- 深色背景上使用白字

主色变量：

```css
:root {
  --bg-white: #FFFFFF;
  --nav-bg: #FFFFFF;
  --nav-text: #264B92;
  --nav-text-active: #021250;
  --nav-border: #E5E5E5;

  --brand-blue: #264B92;
  --deep-navy: #021250;
  --action-red: #C92341;
  --text-gray: #4D4D4D;
  --text-dark: #1D1D1F;

  --soft-blue: #E8F1FA;
  --soft-blue-2: #F3F7FC;
  --accent-gold: #F1BF00;
  --success-green: #00B894;
  --warning-cream: #FFF5D6;
}
```

使用规则：

- 主页面背景优先使用 `#FFFFFF`
- 浅信息块、服务区、卡片分隔可以使用 `#F3F7FC` 或 `#E8F1FA`
- 顶部导航使用白底、蓝字和浅灰边框
- 当前导航项使用深蓝文字和红色下划线
- 主 CTA 按钮使用 `#C92341`，按钮文字使用白色
- 不要大面积使用红色
- 主标题使用 `#021250` 或 `#264B92`
- 正文使用 `#4D4D4D`
- 深色模块使用 `#021250` 背景和白色文字
- 金色 `#F1BF00` 只用于小徽章、重点数字或认证类强调
- 绿色 `#00B894` 只用于成功状态、通过状态、提交成功等正向状态
- 奶油色 `#FFF5D6` 可用于温和提示或 warning notice

顶部导航建议：

```css
.site-header {
  background: var(--nav-bg);
  border-bottom: 1px solid var(--nav-border);
}

.nav-links {
  color: var(--nav-text);
}

.nav-links a.active {
  color: var(--nav-text-active);
  border-bottom: 2px solid var(--action-red);
}

.btn-primary {
  background: var(--action-red);
  color: #FFFFFF;
}
```

深蓝 `#021250` 不要作为顶部常驻背景。它更适合用于 footer、首页底部信任区、数据背书区、Why choose us 深色模块、案例区或合规能力总结区。

推荐色彩占比：

- 白色 / 很浅背景：55-65%
- 品牌蓝：15-25%
- 文本灰 / 深色文字：8-12%
- 深蓝：5-10%
- 红色 CTA：3-5%
- 金色、绿色等辅助强调：1-3%

避免：

- 大面积黄色背景
- 大面积红色背景
- 过度装饰性渐变
- 低对比度文字
- 让页面变沉重的深色常驻顶部导航
- 到处使用红十字
- 像保险公司或传统医院官网的 logo

Logo 方向可以继续使用桥梁、路径、弧线、连接点等抽象意象。

## 代码要求

项目保持简单：

- 纯 HTML + CSS + 少量原生 JavaScript
- 不使用 React
- 不使用 Vue
- 不使用 Tailwind
- 不使用构建工具
- 优先保持单文件 `index.html`
- CSS 使用变量
- 每个主要 section 保留清晰注释
- 保持语义化结构
- 响应式要做好，优先考虑手机端
- 不要出现横向滚动
- 表单、按钮、链接、卡片要有 hover/focus 状态

如果用户没有要求拆文件，不要主动拆成多个 CSS/JS 文件。当前新增的 `companies.html`、`patients.html`、`contact.html` 和 `resources.html` 是独立静态子页面，保持可以直接本地预览。

## 页面模块

`index.html` 当前应包含这些模块：

- Header
- Hero
- Services
- How it works
- Footer

`contact.html` 是独立 Contact Us / Inquiry 页面，承载完整联系说明和咨询表单。

`resources.html` 是独立 Resources & Blog 页面，承载博客 / 资源卡片。卡片保持图片 + 类别 + 标题 + 副标题描述的形式。

这些模块后续可以迁移成 Shopify sections。

## Hero 当前方向

Hero 要体现“一个 brücke 品牌官网，两个独立业务 landing page 入口”的结构，整体保持干净，不在 hero 左侧放 `Home`、`For Companies`、`For Patients`、`Resources & Blog`、`Contact Us` 这些导航小卡片。

顶部导航保持为：

- `Home`
- `For Companies`
- `For Patients`
- `Resources & Blog`
- `Contact Us`

Hero 左侧用于表达品牌官网定位，保留简洁标题、说明文字和一个主要 CTA：

- `Start an inquiry`

Hero 右侧保留两个主要业务入口：

- `For Companies`：medical device registration consulting、pathway review、dossier support
- `For Patients`：hospital matching、medical record translation、visit coordination in China

`For Companies` 和 `For Patients` 已经分别对应 `companies.html` 和 `patients.html` 两个独立 landing page。两个子页面只需要保持导航栏、品牌 logo 和蓝绿色视觉语言一致，不要机械复制首页 hero。业务页可以采用更像 solution / product page 的结构：一句 slogan 开场，再用横向 section 介绍服务愿景、具体工作内容、通用步骤、工作优势、准备材料和 CTA。

## Shopify 后续方向

如果将来转换为 Shopify，可以按这些 sections 拆：

- `header`
- `hero`
- `services`
- `how-it-works`
- `inquiry-form`
- `resources-preview`
- `footer`

在转换前，`index.html` 应该继续保持可以直接本地预览。

## Contact Us 页面原则

咨询表单统一放在 `contact.html`，不要在 `index.html`、`companies.html` 或 `patients.html` 中重复放完整 inquiry/contact 表单。

所有相关入口都应连接到 `contact.html`：

- 顶部导航 `Contact Us`
- 首页 `Start an inquiry`
- `companies.html` 的 `Start a company inquiry`
- `patients.html` 的 `Start a patient inquiry`
- 其他任何 ask / inquiry / contact CTA

如果后续需要根据入口预选 inquiry type，可以在 `contact.html` 上用查询参数或锚点实现，但仍保持一个统一 Contact Us 页面。

## 导航栏一致性原则

所有页面的顶部导航栏必须严格保持一致，包括：

- `.site-header`
- `.nav`
- `.brand`
- `.brand-mark`
- `.nav-links`
- `.nav-links a`
- `.nav-links a:hover`

不要在单独页面里为了页面正文风格修改导航栏字体、字重、间距、高度、hover 样式或 active 样式。`.site-header` 必须自己声明统一字体栈，不能继承各页面 `body` 的字体设置；品牌文字 `brücke`、logo、导航项字重和行高必须在所有页面完全一致。当前导航不使用特殊 active underline，也不使用会改变视觉格式的当前页样式；即使当前页是 `companies.html`、`patients.html` 或 `contact.html`，导航链接的视觉格式也应和首页一致。

如果将来需要改导航样式，应同步修改所有 HTML 页面里的导航相关 CSS 和导航 HTML，确保点击任意导航项后 header 看起来完全一致。修改后需要比对 `index.html`、`companies.html`、`patients.html`、`contact.html`、`resources.html` 五个文件的 header/nav。

## 字体一致性原则

所有页面正文和导航默认使用同一套字体栈：

```css
font-family: "Segoe UI", Arial, Helvetica, sans-serif;
```

不要为了单个页面单独切换字体栈。若需要调整字体观感，优先通过字号、字重、行高和段落宽度调整，并同步检查 `index.html`、`companies.html`、`patients.html`、`contact.html`、`resources.html` 的整体一致性。
