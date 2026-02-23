

# 应用创建与编辑流程设计

让我先查看 spec 仓库中的 UI 协议定义，以及 objectui 的现有实现，然后为你设计一个对标 Airtable 体验的应用创建/编辑流程。Now let me also look at the Page schema and the objectui repository to understand the current frontend implementation:Now let me also look at how Airtable handles this to provide a good UX benchmark:现在我已经全面分析了 `spec` 仓库的 UI 协议（App、Page、View、Dashboard）和 `objectui` 仓库的前端实现。下面我将为你设计一个完整的 **创建/编辑应用流程**，对标 Airtable Interface Designer 的用户体验。

---

## 🎨 应用创建 & 编辑流程设计方案

### 整体架构：三层模型

基于你的 spec 协议，应用的层次结构是：

```
App (应用壳) → Navigation (导航树) → Page/Dashboard/Object (内容层)
```

对标 Airtable 的设计理念："**先选数据，再选呈现方式，最后美化**"。

---

## 📐 Phase 1：创建应用 (Create App Wizard)

### Step 1：基础信息 (Identity)

```
┌─────────────────────────────────────────────────────────┐
│  🚀 Create New Application                              │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ App Name:  [Sales CRM          ]                │   │
│  │ Machine:   sales_crm (auto-generated)           │   │
│  │ Icon:      [🎯 briefcase ▾]                     │   │
│  │ Description: [Manage sales pipeline...]          │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  Quick Start:                                           │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐               │
│  │ 📊   │  │ 👥   │  │ 📋   │  │ ⬜   │               │
│  │ CRM  │  │  HR  │  │ PM   │  │Blank │               │
│  └──────┘  └──────┘  └──────┘  └──────┘               │
│  [Use Template]       [Start from Scratch →]            │
└─────────────────────────────────────────────────────────┘
```

这一步对应 `AppSchema` 的核心字段：

```typescript name=app-wizard-step1.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/app.zod.ts#L248-L274
// AppSchema 的必填字段就是第一步
{
  name: SnakeCaseIdentifierSchema,  // 自动从 label 生成
  label: I18nLabelSchema,           // 用户输入
  icon: z.string().optional(),      // 图标选择器
  description: I18nLabelSchema.optional(),
}
```

### Step 2：选择数据源 (Connect Objects)

参考 Airtable "先选 Table" 的范式：

```
┌─────────────────────────────────────────────────────────┐
│  📦 Connect Your Data                                   │
│                                                         │
│  Select objects to include in this app:                  │
│                                                         │
│  ☑ account      Account          12 fields              │
│  ☑ contact      Contact          8 fields               │
│  ☑ opportunity  Opportunity      15 fields              │
│  ☐ case         Support Case     10 fields              │
│  ☐ product      Product          6 fields               │
│                                                         │
│  ┌──────────────────────────────┐                       │
│  │ + Create New Object          │                       │
│  └──────────────────────────────┘                       │
│                                                         │
│  [← Back]                              [Next: Layout →] │
└─────────────────────────────────────────────────────────┘
```

选中的对象会自动生成导航项（对应 `ObjectNavItemSchema`）：

```typescript name=auto-navigation.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/app.zod.ts#L55-L60
// 每个选中的 Object 自动变成一个导航项
export const ObjectNavItemSchema = BaseNavItemSchema.extend({
  type: z.literal('object'),
  objectName: z.string().describe('Target object name'),
  viewName: z.string().optional().describe('Default list view to open'),
});
```

### Step 3：导航与布局 (Navigation Builder)

这是核心交互——**拖拽式导航树构建器**：

```
┌─────────────────────────────────────────────────────────┐
│  🗂 Design Navigation                                    │
│                                                         │
│  ┌─ Navigation Tree ──────┐  ┌─ Preview ──────────────┐│
│  │                        │  │  ┌─────────────────────┐││
│  │  📊 Dashboard  [≡]    │  │  │ 📊 Dashboard        │││
│  │  ─── Sales ────────    │  │  │ ─── Sales           │││
│  │  │  👥 Accounts  [≡]  │  │  │ │  👥 Accounts      │││
│  │  │  📞 Contacts  [≡]  │  │  │ │  📞 Contacts      │││
│  │  │  💰 Deals     [≡]  │  │  │ │  💰 Deals         │││
│  │  ─── Reports ──────   │  │  │ ─── Reports         │││
│  │  │  📈 Pipeline   [≡] │  │  │ │  📈 Pipeline      │���│
│  │  ⚙️ Settings     [≡]  │  │  │ ⚙️ Settings         │││
│  │                        │  │  └─────────────────────┘││
│  │  [+ Add Item ▾]       │  │       (Live Preview)     ││
│  │    + Object Page       │  │                         ││
│  │    + Dashboard         │  └─────────────────────────┘│
│  │    + Custom Page       │                              │
│  │    + External URL      │                              │
│  │    + Report            │                              │
│  │    + Group (Folder)    │                              │
│  └────────────────────────┘                              │
│                                                         │
│  [← Back]                          [Next: Branding →]   │
└─────────────────────────────────────────────────────────┘
```

这直接映射到 spec 的递归导航树：

```typescript name=navigation-tree.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/app.zod.ts#L116-L147
// 递归联合类型——支持无限深度嵌套
export const NavigationItemSchema: z.ZodType<any> = z.lazy(() => 
  z.union([
    ObjectNavItemSchema.extend({
      children: z.array(NavigationItemSchema).optional(),
    }),
    DashboardNavItemSchema,
    PageNavItemSchema,
    UrlNavItemSchema,
    ReportNavItemSchema,
    ActionNavItemSchema,
    GroupNavItemSchema.extend({
      children: z.array(NavigationItemSchema).describe('Child navigation items'),
    })
  ])
);
```

**每种导航项类型对应的添加表单：**

| 导航类型 | 用户操作 | Spec Schema |
|----------|---------|-------------|
| Object Page | 选择 Object + 默认 View | `ObjectNavItemSchema` |
| Dashboard | 选择/新建 Dashboard | `DashboardNavItemSchema` |
| Custom Page | 选择/新建 Page | `PageNavItemSchema` |
| External URL | 输入 URL | `UrlNavItemSchema` |
| Report | 选择/新建 Report | `ReportNavItemSchema` |
| Group | 输入组名，拖入子项 | `GroupNavItemSchema` |

### Step 4：品牌定制 (Branding)

```
┌─────────────────────────────────────────────────────────┐
│  🎨 Customize Branding                                   │
│                                                         │
│  Theme Color:  [■ #3B82F6] ← 色盘选择器                 │
│  Logo:         [📎 Upload Logo]  /custom-logo.svg       │
│  Favicon:      [📎 Upload Icon]  /favicon.ico           │
│                                                         │
│  ┌─ Preview ──────────────────────────────────────────┐ │
��  │  ┌────────┐                                        │ │
│  │  │ [LOGO] │  Sales CRM          🔔  👤            │ │
│  │  ├────────┤──────────────────────────────────────  │ │
│  │  │ 📊 Dash│  Welcome back, John!                   │ │
│  │  │ 👥 Acct│  ┌──────┐ ┌──────┐ ┌──────┐          │ │
│  │  │ 📞 Cont│  │ KPI 1│ │ KPI 2│ │ KPI 3│          │ │
│  │  │ 💰 Deal│  └──────┘ └──────┘ └──────┘          │ │
│  │  └────────┘────────────────────────────────────    │ │
│  └────────────────────────────────────────────────────┘ │
│                                                         │
│  [← Back]                            [Create App ✓]     │
└─────────────────────────────────────────────────────────┘
```

对应 `AppBrandingSchema`：

```typescript name=branding.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/app.zod.ts#L148-L151
export const AppBrandingSchema = z.object({
  primaryColor: z.string().optional().describe('Primary theme color hex code'),
  logo: z.string().optional().describe('Custom logo URL for this app'),
  favicon: z.string().optional().describe('Custom favicon URL for this app'),
});
```

---

## 📐 Phase 2：编辑应用 (App Editor — Airtable Interface Designer 风格)

进入已创建应用后的编辑体验，参考 Airtable Interface Designer 的双模式切换：

### 总体布局

```
┌────────────────────────────────────────────────────────────────┐
│  Sales CRM             [📝 Edit Mode] [👁 Preview] [⚙ Settings]│
├──────────┬─────────────────────────────────────────────────────┤
│ 🗂 Pages │                                                     │
│          │  ┌──────────────────────────────────────────────┐   │
│ 📊 Dash  │  │              Page Canvas                     │   │
│ 👥 Accts │  │                                              │   │
│ 📞 Conts │  │  (拖拽组件区域 — 所见即所得)                   │   │
│ 💰 Deals │  │                                              │   │
│ 📈 Report│  │                                              │   │
│          │  └──────────────────────────────────────────────┘   │
│──────────│                                                     │
│ + Add    │  ┌─ Component Panel ──────────────────────────────┐ │
│   Page   │  │ 📊 Grid │ 🗃 Kanban │ 📅 Calendar │ 📝 Form  │ │
│          │  │ 📈 Chart │ 🔢 Number │ 📖 Text    │ 🖼 Image  │ │
│          │  └────────────────────────────────────────────────┘ │
├──────────┴─────────────────────────────────────────────────────┤
│ ┌─ Properties Panel ────────────────────────────────────────┐  │
│ │ Data Source: [opportunity ▾]  View: [pipeline ▾]          │  │
│ │ Columns: ☑ name ☑ amount ☑ stage ☐ created_at            │  │
│ │ Sort: [amount ▾] [DESC ▾]    Filter: [stage = Open]      │  │
│ └───────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### 页面类型与编辑器

根据 `PageTypeSchema`，不同页面类型有不同的编辑器：

```typescript name=page-types.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/page.zod.ts#L142-L153
export const PageTypeSchema = z.enum([
  // Platform page types (Salesforce FlexiPage style)
  'record', 'home', 'app', 'utility',
  // Interface page types (Airtable Interface style)
  'dashboard', 'grid', 'list', 'gallery', 'kanban',
  'calendar', 'timeline', 'form', 'record_detail',
  'record_review', 'overview', 'blank'
]);
```

#### 2a. Dashboard 页面编辑器

```
┌─────────────────────────────────────────────────────────┐
│  Edit: Sales Dashboard                                   │
│                                                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐      │
│  │ Revenue │ │ Deals   │ │Win Rate │ │ Pipeline│  ← KPI │
│  │ $1.2M   │ │   47    │ │  68%    │ │ $3.4M  │  Cards │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘      │
│  ┌───────────────────────┐ ┌───────────────────────┐    │
│  │  Revenue by Month     │ │  Pipeline by Stage    │    │
│  │  📈 [Line Chart]     │ │  📊 [Bar Chart]      │    │
│  │                       │ │                       │    │
│  └───────────────────────┘ └───────────────────────┘    │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Recent Activities                                │   │
│  │  📋 [Table Widget]                               │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  [+ Add Widget]  — 拖拽到任意网格位置                     │
└─────────────────────────────────────────────────────────┘
```

Widget 编辑器映射到 `DashboardWidgetSchema`：

```typescript name=widget-editor.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/dashboard.zod.ts#L86-L142
// 每个 Widget 的属性面板
{
  title: '月度收入',           // 标题
  type: 'line',               // 图表类型选择器
  object: 'opportunity',       // 数据源选择器
  categoryField: 'close_date', // X 轴字段
  valueField: 'amount',        // Y 轴字段
  aggregate: 'sum',            // 聚合方式
  filter: {...},               // 筛选条件
  layout: { x: 0, y: 2, w: 6, h: 4 }, // 网格位置（拖拽自动计算）
}
```

#### 2b. Object/Grid 页面编辑器

```
┌─────────────────────────────────────────────────────────┐
│  Edit: Accounts Page                                     │
│                                                         │
│  View Type: [Grid ▾] [Kanban] [Gallery] [Calendar]      │
│                                                         │
│  ┌────���─────────────────────────────────────────────┐   │
│  │ Name          │ Industry    │ Revenue    │ Owner  │   │
│  │───────────────│─────────────│────────────│────────│   │
│  │ Acme Corp     │ Tech        │ $500K      │ John   │   │
│  │ Global Inc    │ Finance     │ $1.2M      │ Jane   │   │
│  │ ...           │ ...         │ ...        │ ...    │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─ Properties ─────────────────────────────────────┐   │
│  │ Columns: [拖拽排序]                               │   │
│  │   ☑ name  ☑ industry  ☑ revenue  ☐ created_at   │   │
│  │ Quick Filters: [+ Add Filter]                     │   │
│  │ Row Click: [Open Record ▾] (page/modal/drawer)    │   │
│  │ Add Record: [+ Button ▾] (inline/form/modal)      │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

这映射到 `ListViewSchema` + `InterfacePageConfigSchema`：

```typescript name=list-view-config.ts url=https://github.com/objectstack-ai/spec/blob/8d187ba1ca4dd0efafe3afd8c68724fa3fd6eb8f/packages/spec/src/ui/view.zod.ts#L341-L349
export const ListViewSchema = z.object({
  name: SnakeCaseIdentifierSchema.optional(),
  label: I18nLabelSchema.optional(),
  type: z.enum(['grid', 'kanban', 'gallery', 'calendar', 'timeline', 'gantt', 'map']),
  columns: z.array(/* ... */),
  filter: /* ... */,
  sort: /* ... */,
  // ...
});
```

---

## 📐 Phase 3：完整流程状态机

```
┌──────────┐    ┌──────────────┐    ┌────────────────┐    ┌──────────┐
│  Create   │───▶│ Connect Data │───▶│ Build Nav Tree │───▶│ Branding │
│  (Step 1) │    │  (Step 2)    │    │   (Step 3)     │    │ (Step 4) │
└──────────┘    └──────────────┘    └────────────────┘    └────┬─────┘
                                                               │
                                                               ▼
┌��─────────────────────────────────────────────────────────────────────┐
│                        APP EDITOR (Main Loop)                        │
│                                                                      │
│  ┌────────────┐     ┌───────────────┐     ┌──────────────────┐      │
│  │  Add/Edit  │────▶│  Page Canvas  │────▶│ Component Config │      │
│  │   Pages    │     │  (WYSIWYG)    │     │  (Properties)    │      │
│  └────────────┘     └───────────────┘     └──────────────────┘      │
│        │                    │                       │                 │
│        ▼                    ▼                       ▼                 │
│  ┌────────────┐     ┌───────────────┐     ┌──────────────────┐      │
│  │  Manage    │     │  Preview Mode │     │  Publish / Save  │      │
│  │  Nav Tree  │     │  (Real Data)  │     │  (defineApp())   │      │
│  └────────────┘     └───────────────┘     └───────────��──────┘      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🔧 关键交互模式设计

### 1. "Add Page" 流程（Airtable 风格）

```
┌─────────────────────────────────────────────────────────┐
│  + Add a new page                                        │
│                                                         │
│  What kind of page?                                      │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ 📊 Grid  │  │ 🗃 Kanban│  │ 📅 Calendar│             │
│  │ Data grid │  │ Card board│  │ Date view │             │
│  └──────────┘  └──────────┘  └──────────┘              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ 🖼 Gallery│  │ 📈 Chart │  │ 📝 Form  │             │
│  │ Card deck │  │ Analytics│  │ Data entry│             │
│  └──────────┘  └────────��─┘  └──────────┘              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ 📋 Detail│  │ 🏠 Home  │  │ ⬜ Blank │              │
│  │ Record pg│  │ Landing  │  │ Free-form│              │
│  └──────────┘  └──────────┘  └──────────┘              │
│                                                         │
│  Which data source?                                      │
│  [account ▾]                                            │
│                                                         │
│  Page Name: [Account Grid          ]                     │
│                              [Create Page →]             │
└──────────────────────────────────────────────��──────────┘
```

### 2. 属性面板 (Properties Panel) — 右侧抽屉

选中任何组件后，右侧弹出属性配置：

```
┌─ Properties ────────────────────┐
│ 📊 Grid: Account List           │
│                                  │
│ ◉ Data                          │
│   Object: [account ▾]           │
│   View:   [all_active ▾]        │
│                                  │
│ ◉ Columns                       │
│   [≡] name         ✕            │
│   [≡] industry     ✕            │
│   [≡] revenue      ✕            │
│   [+ Add Column]                 │
│                                  │
│ ◉ Filters                       │
│   status = "active"             │
│   [+ Add Filter]                 │
│                                  │
│ ◉ Sort                          │
│   revenue ↓ DESC                │
│                                  │
│ ◉ Behavior                      │
│   Row Click: [Open Detail ▾]     │
│   ☑ Allow Search                │
│   ☑ Allow Sort                  │
│   ☑ Allow Filter                │
│   ☐ Allow Export                │
│                                  │
│ ◉ Appearance                    │
│   Row Height: [Comfortable ▾]    │
│   ☑ Striped Rows                │
│   ☑ Show Record Count           │
└──────────────────────────────────┘
```

### 3. 实时预览 + 编辑模式切换

```typescript name=editor-modes.ts
// 编辑器模式状态
type EditorMode = 
  | 'edit'      // 拖拽组件，配置属性
  | 'preview'   // 真实数据渲染，用户视角
  | 'data'      // 查看底层 JSON Schema

// 模式切换栏
// [📝 Edit] [👁 Preview] [{ } Code]  ← 三个 Tab
```

### 4. 保存输出

最终生成的是一个合法的 `defineApp()` 调用：

```typescript name=output-example.ts
import { defineApp } from '@objectstack/spec/ui';

export const CrmApp = defineApp({
  name: 'sales_crm',
  label: 'Sales CRM',
  icon: 'briefcase',
  description: 'Sales pipeline management',
  branding: {
    primaryColor: '#3B82F6',
    logo: '/assets/crm-logo.svg',
  },
  homePageId: 'nav_dashboard',
  navigation: [
    {
      id: 'nav_dashboard',
      type: 'dashboard',
      dashboardName: 'sales_overview',
      label: 'Dashboard',
      icon: 'layout-dashboard',
    },
    {
      id: 'grp_sales',
      type: 'group',
      label: 'Sales',
      icon: 'trending-up',
      expanded: true,
      children: [
        { id: 'nav_accounts', type: 'object', objectName: 'account', label: 'Accounts', icon: 'building-2' },
        { id: 'nav_contacts', type: 'object', objectName: 'contact', label: 'Contacts', icon: 'users' },
        { id: 'nav_deals',    type: 'object', objectName: 'opportunity', label: 'Deals', icon: 'dollar-sign' },
      ],
    },
    {
      id: 'nav_reports',
      type: 'report',
      reportName: 'pipeline_report',
      label: 'Reports',
      icon: 'bar-chart',
    },
  ],
  requiredPermissions: ['app.access.crm'],
  mobileNavigation: {
    mode: 'bottom_nav',
    bottomNavItems: ['nav_dashboard', 'nav_accounts', 'nav_contacts'],
  },
});
```

---

## 📋 实施建议 (Action Items)

| 优先级 | 任务 | 涉及的 Spec Schema | 对标 Airtable |
|--------|------|-------------------|---------------|
| **P0** | App Creation Wizard (4步) | `AppSchema` | ✅ "Create Interface" |
| **P0** | 导航树拖拽编辑器 | `NavigationItemSchema` (递归) | ✅ Pages 侧边栏 |
| **P0** | Page Canvas 编辑器 | `PageSchema` + `PageComponentSchema` | ✅ Interface Designer |
| **P1** | Dashboard Widget 编辑器 | `DashboardSchema` + `DashboardWidgetSchema` | ✅ Dashboard page type |
| **P1** | View 配置面板 (Grid/Kanban/Gallery) | `ListViewSchema` + `FormViewSchema` | ✅ View toolbar |
| **P1** | 右侧 Properties Panel | 各 Component Props | ✅ Element config |
| **P2** | 品牌编辑器 | `AppBrandingSchema` | Interface branding |
| **P2** | 移动端导航配置 | `mobileNavigation` | Responsive preview |
| **P2** | 实时预览 + Code View | `defineApp()` 输出 | Edit/Preview toggle |
| **P3** | 模板市场 | Template 系统 | "Start with template" |
| **P3** | AI 辅助生成 | `AgentSchema` | AI-powered suggestions |

### 关键设计原则

1. **渐进式披露 (Progressive Disclosure)**：基础用户只看到 Object 选择器 + 视图切换器；高级用户才看到 formula、自定义组件
2. **所见即所得 (WYSIWYG)**：编��模式和预览模式使用同一个渲染引擎，只是多了拖拽手柄和选中高亮
3. **Schema-Driven 一致性**：UI 编辑器的每个配置项都直接映射到一个 Zod Schema 属性，前端表单由 Schema 自动生成
4. **双向同步**：可视化编辑 ↔ Code 编辑（类似 Figma ↔ Code），任何更改实时反映到 `defineApp()` 的 TypeScript 输出