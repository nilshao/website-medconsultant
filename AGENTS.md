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

## Website Visual Style Guide

这个项目是医疗器械法规咨询和跨境医疗资源连接网站，视觉要专业、干净、可信、国际化，不能像旅游网站、运动品牌、消费品活动页，也不要过度活泼或攻击性太强。

当前核心方向：

- 白底作为主视觉基础
- 蓝色用于导航、信息层级、栏目结构和专业身份
- 红色只用于 CTA、重要链接、active 下划线和关键操作提示
- 深蓝用于 logo、标题、重要文字和 footer 背景
- 正文使用黑灰和深蓝
- 深色背景上使用白字

### 颜色系统

全局 CSS 的 `:root` 必须使用语义化颜色变量。避免继续使用含义不清的变量名，例如 `--green` 实际是浅蓝、`--mint` 实际是红色这类命名。

```css
:root {
  --color-bg: #FFFFFF;
  --color-bg-soft: #F3F7FC;
  --color-bg-blue: #E8F1FA;

  --color-primary: #264B92;
  --color-primary-dark: #021250;
  --color-primary-light: #E8F1FA;

  --color-accent: #C92341;
  --color-accent-dark: #A81C35;
  --color-accent-light: #FCECEF;

  --color-text-main: #1D1D1F;
  --color-text-secondary: #4D4D4D;
  --color-text-muted: #777777;
  --color-text-inverse: #FFFFFF;

  --color-border: #E5E5E5;
  --color-border-soft: #EEF1F6;

  --color-gold: #F1BF00;
  --color-success: #00B894;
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
- 金色 `#F1BF00` 只用于小徽章、重点数字或认证类强调
- 绿色 `#00B894` 只用于成功状态、通过状态、提交成功等正向状态
- 除 footer 外，不要把 `#021250` 深蓝作为整块 section 背景
- 白色和浅蓝灰用于页面背景

顶部导航建议：

```css
.site-header {
  background: var(--color-bg);
  border-bottom: 1px solid var(--color-border);
}

.nav-links {
  color: var(--color-primary);
}

.nav-links a.active {
  color: var(--color-primary-dark);
  border-bottom: 2px solid var(--color-accent);
}

.btn-primary {
  background: var(--color-accent);
  color: var(--color-text-inverse);
}
```

深蓝 `#021250` 不要作为顶部常驻背景。除 footer 外，也不要作为整块 section 背景；它更适合用于 logo、标题、重要文字和 footer。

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

### 字体系统

全站使用统一无衬线字体：

```css
font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
```

不要在不同页面中随意混用字体。标题、正文、按钮、卡片文字都使用这一套字体。

字重建议使用 `400`、`500`、`600`、`700`、`800`，不要大量使用 `820`、`850` 这类不稳定数值。

### 字号系统

```css
:root {
  --text-xs: 12px;
  --text-sm: 14px;
  --text-base: 16px;
  --text-md: 18px;
  --text-lg: 20px;
  --text-xl: 24px;
  --text-2xl: 32px;
  --text-3xl: 44px;
  --text-4xl: 56px;
}
```

Hero 标题不要超过 `64px`，建议：

```css
h1 {
  font-size: clamp(42px, 5vw, 64px);
  line-height: 1.02;
}
```

`contact.html`、`resources.html` 等二级页面的 Hero 标题也应使用同一套 `h1` 字号规则。不要为了压缩某个页面首屏而单独缩小 Hero 字号；如果首屏显得太大，应优先减少文案、调整 section padding、图片尺寸或布局。

Section 标题建议 `font-size: clamp(28px, 4vw, 42px);`。卡片标题使用 `20px` 到 `28px`，正文使用 `16px` 到 `18px`，辅助说明、标签、分类使用 `12px` 到 `14px`。

首页目标是让用户快速理解两个业务入口，不是展示一个巨大的 slogan。不要让标题过大挤压图片和业务卡片空间。

### 间距系统

使用 8px 规则建立统一间距：

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;
  --space-9: 96px;
  --space-10: 128px;
}
```

页面 section 上下间距控制在 `64px` 到 `96px`。首屏 Hero 上下 padding 不要过大，避免业务图片被挤到下一屏。卡片内部 padding 使用 `24px` 到 `32px`。卡片之间 gap 使用 `20px` 到 `32px`。

### 页面容器

全站使用统一容器宽度：

```css
:root {
  --container-max: 1160px;
}
```

桌面端：

```css
width: min(var(--container-max), calc(100% - 48px));
```

移动端：

```css
width: min(100% - 24px, var(--container-max));
```

不要让不同页面出现不同的主体宽度。

### 按钮系统

全站只保留三类按钮：

- Primary Button：用于最重要 CTA，背景使用 `--color-accent`，文字使用白色，圆角 `999px`
- Secondary Button：用于次级入口，背景使用白色或浅蓝，文字使用品牌蓝或深蓝，边框使用浅灰
- Text Link：用于卡片或文章中的轻量链接，使用品牌蓝，字重 `600` 或 `700`

不要在不同页面创建新的按钮风格。

### 卡片系统

全站卡片应保持统一：

- 背景：白色
- 边框：`1px solid --color-border-soft`
- 圆角：`24px` 到 `28px`
- 阴影：`0 16px 36px rgba(2, 18, 80, 0.08)`
- 内部 padding：`24px` 到 `32px`

不要使用复杂渐变、厚重阴影、玻璃拟态或强烈科技感。

### 图片风格

网站图片采用统一插画风格：

Clean modern editorial comic illustration. Human-centered composition. Blue, green and soft warm accent colors. Rounded shapes, clear linework, soft flat colors. Professional, warm and trustworthy healthcare atmosphere. People should be the main subject. No photorealism. No 3D. No icon-only image. No text. No watermark.

首页两张业务图片必须保持相同尺寸、相同比例、相近画风。

图片用途：

- 首页首屏业务入口
- 二级页面服务说明
- News & Blog 卡片辅助图

不要使用轮播图。两个核心业务入口必须同时出现。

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
- Two pathways, one bridge
- Why choose brücke
- News & Blog
- Footer

`contact.html` 是独立 Contact Us / Inquiry 页面，承载完整联系说明和咨询表单。

`resources.html` 是独立 News & Blog 页面，承载新闻、博客、法规引用、法规解读、项目经验和资源卡片。页面首屏要比首页 Hero 更紧凑，不要做成过大的 landing hero。文章卡片题图如果还没有真实配图，先使用中性的占位题图，不要把首页业务插画硬塞进每篇文章卡片，也不要依赖外部 Unsplash 图片链接。News & Blog 的内容重点放在法规引用、法规解读、项目经验、医疗体系沟通和一般性 healthcare access 信息，避免写患者个人准备、病历细节、真实患者案例或任何容易涉及个人隐私的信息。

News & Blog 页面的首屏主视觉使用 `resources/news_blogs_comic.png`，图片应干净展示，不要再包成卡片或 featured article，但可以保留 `28px` 圆角和轻阴影以匹配全站视觉。首屏文案保持简短。文章卡片的单篇题图仍优先等待真实配图；没有真实配图时使用中性占位样式。

Contact Us 页面应使用 `resources/contact_us_comic.png` 作为主要视觉插画，不要继续使用外部 Unsplash 医疗照片。Contact 页面保持旧版白底、浅蓝、品牌蓝、红色 CTA 的视觉标准，结构以清晰联系入口和表单转化为主。

这些模块后续可以迁移成 Shopify sections。

## Hero 当前方向

Hero 要体现“一个 brücke 品牌官网，两个清晰业务入口”的结构。首屏必须同时让用户看到品牌主张、两个业务方向、两张业务主题图片和两个明确行动按钮。

不要使用轮播图。不要让桥梁图形占据首屏主视觉。桥梁概念保留在 logo、小标签、标题和文案中即可。

顶部导航保持为：

- `Home`
- `For Companies`
- `For Patients`
- `News & Blog`
- `Contact Us`

Hero 左侧用于表达品牌官网定位，保留：

- eyebrow：`Bridge across healthcare markets and care access`
- h1：`A bridge into China healthcare.`
- lead：一句话说明两个业务

Hero 左侧不要再放 `Medical Device Registration`、`Medical Travel to China` 两个大 CTA，避免和右侧业务入口卡片里的按钮重复。

Hero 右侧必须保留两个带图片的业务入口卡片：

- `Medical Device Registration Consulting`：图片、`FDA · NMPA · India · Southeast Asia`、简短说明、`Explore regulatory services`
- `Medical Travel Support in China`：图片、`Hospital matching · Translation · Visit coordination`、简短说明、`Plan a medical visit`

Hero 右侧两个业务卡片按钮使用品牌蓝色按钮样式，不要使用白色按钮放在白色卡片里，也不要全部使用红色按钮。红色保留给更关键的全站 CTA。

桌面端 Hero 建议使用左右布局：左侧文案，右侧两个业务图片卡片并列。移动端改为单列，两张卡片上下排列。

原 Business Entrances 区块不要在 Hero 下方重复出现。详细流程不要放在首页，应放到 `companies.html` 和 `patients.html`。

`companies.html` 和 `patients.html` 是两个独立 landing page。子页面保持导航栏、品牌 logo 和视觉规范一致，但不要机械复制首页 hero。业务页可以采用更像 solution / product page 的结构：一句 slogan 开场，再用横向 section 介绍服务愿景、具体工作内容、通用步骤、工作优势、准备材料和 CTA。

`companies.html` 与 `patients.html` 的首屏也应采用二级页面统一结构：左侧为 kicker、h1、lead 和 CTA，右侧为对应业务插画。`companies.html` 使用 `resources/consultant_comic.png`，`patients.html` 使用 `resources/medic_travelling_comic.png`。图片保持圆角 `28px`，不要做厚重卡片。首屏字体、容器宽度、导航、footer grid 应与 `index.html`、`resources.html`、`contact.html` 保持一致。

## For Patients 页面当前结构

`patients.html` 的首屏当前方向是保留简洁的 patient landing hero：左侧说明 medical care in China 的组织和协调价值，右侧使用 `resources/medic_travelling_comic.png`。

首屏之后按下面四个内容层级组织，整体保持清爽，避免长篇正文：

- Why Consider China：用简短卡片说明大检查 / 检查项目价格比较、等待时间比较，以及来华就医前需要提前准备访问路径。文案只做比较框架和准备提醒，不承诺费用、速度或医疗结果。
- Patient Journey / How brücke supports：使用左右并列卡片，把患者步骤和 brücke 服务步骤对应展示。患者步骤包括提交基本医疗信息、分享病历、接收初步医院方向、确认医院或科室选择、准备旅行和预约文件、来中国就医、回国后随访沟通。服务步骤包括 case intake、record organization、translation preparation、hospital communication、appointment coordination、visit preparation、follow-up document support。
- China Visit Tips：只放轻量提示，例如 mobile payment、SIM / eSIM、visa and itinerary。不要写成完整攻略；实际对接中可以线下提供更详细 patient pack，覆盖从首次联系到离境后随访的步骤。
- Hospital Reference：当前医院介绍以 301 Hospital / Chinese PLA General Hospital in Beijing 作为 reference point，使用 `resources/hospital_comic.png`。必须说明这是协调参考，不是预约、治疗结果或医院官方背书的保证。

## Shopify 后续方向

如果将来转换为 Shopify，可以按这些 sections 拆：

- `header`
- `hero`
- `two-pathways`
- `why-choose-brucke`
- `news-blog-preview`
- `footer`

在转换前，`index.html` 应该继续保持可以直接本地预览。

## Contact Us 页面原则

咨询表单统一放在 `contact.html`，不要在 `index.html`、`companies.html` 或 `patients.html` 中重复放完整 inquiry/contact 表单。

联系 / 咨询相关入口应连接到 `contact.html`：

- 顶部导航 `Contact Us`
- `companies.html` 的 `Start a company inquiry`
- `patients.html` 的 `Start a patient inquiry`
- 其他任何 ask / inquiry / contact CTA

首页 Hero 的两个业务入口按钮应分别连接到 `companies.html` 和 `patients.html`，不要统一导向 Contact。

如果后续需要根据入口预选 inquiry type，可以在 `contact.html` 上用查询参数或锚点实现，但仍保持一个统一 Contact Us 页面。

## 页面链接与锚点原则

跨页面回到首页时，logo 和 `Home` 链接统一使用 `index.html`，不要使用 `index.html#home`。带 `#home` 的锚点会让浏览器进入首页后再自动滚动一次，用户会看到页面整体被向上拉动。

同一页面内部如果确实需要锚点导航，可以继续使用锚点，但要确认不会造成首屏进入时的跳动感。

## 导航栏一致性原则

所有页面的顶部导航栏必须严格保持一致，包括：

- `.site-header`
- `.nav`
- `.brand`
- `.brand-mark`
- `.nav-links`
- `.nav-links a`
- `.nav-links a:hover`

不要在单独页面里为了页面正文风格修改导航栏字体、字重、间距、高度、hover 样式或 active 样式。品牌文字 `brücke`、logo、导航项字重和行高必须在所有页面尽量一致。当前页导航项可以使用深蓝文字和红色下划线作为 active 状态。

如果将来需要改导航样式，应同步修改所有 HTML 页面里的导航相关 CSS 和导航 HTML，确保点击任意导航项后 header 看起来完全一致。修改后需要比对 `index.html`、`companies.html`、`patients.html`、`contact.html`、`resources.html` 五个文件的 header/nav。

## 字体一致性原则

所有页面正文和导航默认使用同一套字体栈：

```css
font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
```

不要为了单个页面单独切换字体栈。若需要调整字体观感，优先通过字号、字重、行高和段落宽度调整，并同步检查 `index.html`、`companies.html`、`patients.html`、`contact.html`、`resources.html` 的整体一致性。
