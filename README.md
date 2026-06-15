# Shopify Dawn Theme Customization

这是一个基于 Shopify Dawn 主题进行二次开发的电商主题项目。项目重点展示了 Shopify Online Store 2.0 主题开发能力，包括自定义 Section、Theme Editor 配置、Liquid 模板组织、响应式布局、商品展示模块以及前端交互实现。

本项目不是从零开发一个 Shopify 主题，而是在 Dawn 原有架构的基础上进行功能扩展和视觉模块定制，使主题更适合品牌展示、商品推荐和首页营销场景。

## 项目目标

本项目的目标是基于 Dawn 主题构建一个更灵活、更适合品牌首页展示的 Shopify 店铺前台。

主要改造方向包括：

- 增强首页模块的可配置性
- 优化商品集合展示体验
- 适配桌面端、平板端和移动端浏览体验
- 保持 Dawn 原有的主题结构、性能优势和可维护性

## 技术栈

- Shopify Liquid
- Shopify Online Store 2.0
- Shopify Theme Schema
- HTML
- CSS
- JavaScript
- Dawn Theme
- Shopify CLI

## 核心模块

### 1. Featured Collections 多集合商品展示模块

对应文件：

```txt
sections/featured-collections.liquid
snippets/featured-collection-card.liquid
```
该模块用于在同一个区域展示多个商品集合。用户可以通过 tab 切换不同 collection，并横向浏览对应商品。

核心功能：

- 支持多个 collection 作为 tab 切换
- 每个 tab 展示对应 collection 的商品列表
- 支持商品横向滑动
- 支持桌面端、平板端、移动端分别配置展示列数
- 支持配置每个 collection tab 的标题
- 支持配置商品展示数量
- 支持空 collection 的占位展示
- 支持页面宽度、颜色方案和上下间距配置
- 在自定义商品展示模块中适配 Dawn 原生 Quick Add / Product Form 能力
- 该模块的重点不是从零实现 Shopify 加购流程，而是将 Dawn 原有的商品表单和 Quick Add 能力正确接入到自定义商品展示模块中，保证自定义模块仍然保持与主题原生购物流程一致。

### 2. Image Banner 主视觉模块

对应文件：
```
sections/image-banner.liquid
```
核心功能：

- 支持桌面端和移动端分别配置图片
- 使用 <picture> 实现响应式图片加载
- 支持根据不同屏幕加载合适尺寸的图片资源
- 支持图片高度配置，包括自适应、小、中、大等展示方式
- 支持图片遮罩透明度配置，增强文字可读性
- 支持内容位置和文字对齐方式配置
- 支持移动端文字位置控制，可选择文字覆盖图片或显示在图片下方
- 保留 Dawn 的滚动动画和图片动效配置

该模块体现了对 Shopify Section Schema、响应式图片、移动端适配和可配置内容区块的理解。通过桌面端和移动端独立图片配置，Banner 可以适配不同营销场景，而不需要修改代码。

## Theme Editor 可配置能力

项目中的自定义模块均通过 Shopify Section Schema 暴露配置项，使非技术用户可以在 Shopify 后台直接维护内容和布局。

主要配置能力包括：

- 图片配置
- 标题和富文本配置
- 按钮文案和链接配置
- collection 选择
- 颜色方案配置
- 页面宽度配置
- 响应式列数配置
- 图标样式配置
- 上下间距配置
- block 增删和排序
这种方式符合 Shopify Online Store 2.0 的主题开发模式，可以降低后续运营和维护成本。

## 技术亮点
### Liquid 模板组织
项目遵循 Shopify 主题开发习惯，将页面模块拆分为 section 和 snippet：

- section 负责模块结构、配置项和页面级展示
- snippet 负责可复用 UI，例如商品卡片
- schema 负责向 Theme Editor 暴露可配置项
通过这种组织方式，模块既可以复用，也方便后续维护。

### 响应式图片处理
Image Banner 模块中使用 <picture> 区分桌面端和移动端图片，并结合 Shopify 的 image_url 和 image_tag 输出不同尺寸的图片资源。

这样可以让移动端加载更合适的图片，提升视觉适配效果和页面加载体验。

### CSS 配置化
对于单一 CSS 属性配置，项目使用 CSS variables 接收 Theme Editor 中的设置值，例如：

```
style="
  --desktop-columns: {{ section.settings.desktop }};
  --tablet-columns: {{ section.settings.tablet }};
  --mobile-columns: {{ section.settings.mobile }};
"
```
这种方式可以减少重复 class，并让布局配置和样式逻辑更加清晰。

## 项目结构

```
assets/      静态资源，如 CSS、JS、图片、字体
blocks/      可复用 theme blocks
config/      主题全局配置和设置数据
layout/      页面基础布局
locales/     多语言文案
sections/    可配置页面模块
snippets/    可复用 Liquid 片段
templates/   JSON 页面模板
```

## 我在项目中完成的内容
- 分析 Dawn 主题结构和 Online Store 2.0 模块机制
- 开发 Featured Collections 多集合商品展示 section
- 编写并适配商品卡片 snippet
- 定制 Image Banner 主视觉模块
- 开发 Icon Columns 品牌卖点模块
- 编写 Theme Editor schema 配置
- 实现响应式商品 slider 和 tab 切换交互
- 适配桌面端、平板端和移动端布局
- 复用并接入 Dawn 原生 Quick Add / Product Form 能力
- 保持代码结构符合 Shopify 主题开发习惯

本地运行
安装 Shopify CLI 后，使用以下命令启动本地主题预览：
```
shopify theme dev --store your-store.myshopify.com
```
运行后，Shopify CLI 会输出本地预览地址和 Theme Editor 地址。

## 项目截图
![Featured Collections](docs/featured-collections.png)
![Featured Collections](docs/mobile_featured_collections.png)
![image banner](docs/mobile_image_banner.png)
![image banner](docs/image-banner.png)

## 总结
这个项目展示了我基于 Shopify Dawn 主题进行二次开发的能力，包括 Liquid 模板开发、Section Schema 配置、响应式布局、原生 JavaScript 交互以及 Dawn 原有能力的复用和适配。

通过 Featured Collections、Image Banner 和 Icon Columns 等模块，本项目实现了更灵活的首页内容展示能力，同时保持了 Shopify 主题应有的可配置性、可维护性和运营友好性。