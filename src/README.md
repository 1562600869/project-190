# Flexbox 圣杯布局组件使用文档

## 概述

圣杯布局（Holy Grail Layout）是 Web 页面最经典的布局范式，由以下五个区域组成：

```
┌──────────────────────────────────────────┐
│               Header                     │
├────────┬───────────────────┬─────────────┤
│ Left   │                   │   Right     │
│Sidebar │     Content       │   Sidebar   │
│        │   (自适应宽高)     │             │
├────────┴───────────────────┴─────────────┤
│               Footer                     │
└──────────────────────────────────────────┘
```

使用 Flexbox 可以非常简洁地实现这一布局，且天然支持：
- Header / Main / Footer 垂直方向上的空间分配
- 中间三列的**等高排列**
- 内容区的**自适应宽度和高度**

---

## 文件结构

```
src/
├── index.html   # 页面结构（可直接在浏览器中打开）
├── style.css    # 布局样式
└── README.md    # 本文档
```

---

## 快速开始

直接在浏览器中打开 `src/index.html` 即可看到完整效果，无需任何构建工具或依赖。

---

## 布局原理详解

### 第一层：垂直布局（Header / Main / Footer）

```css
.page {
  display: flex;
  flex-direction: column;  /* 子元素垂直堆叠 */
  min-height: 100vh;       /* 至少占满整个视口高度 */
}
```

- `flex-direction: column` 使 header、main、footer 从上到下排列。
- `min-height: 100vh` 确保即使内容不够长，布局也充满视口。

**Header 和 Footer — 固定高度：**

```css
.header,
.footer {
  flex-shrink: 0;  /* 关键：不允许被压缩 */
}
.header { height: 64px; }
.footer { height: 48px; }
```

`flex-shrink: 0` 告诉浏览器：无论空间多紧张，都不要缩小这两个区域。

**Main — 自动填充剩余高度：**

```css
.main {
  flex: 1;  /* 等价于 flex-grow:1 flex-shrink:1 flex-basis:0 */
}
```

`flex: 1` 让 main 区域吃掉 header 和 footer 之外的所有剩余空间。

---

### 第二层：水平布局（左侧栏 / 内容区 / 右侧栏）

```css
.main {
  display: flex;
  flex-direction: row;  /* 子元素水平排列 */
}
```

**左右侧栏 — 固定宽度：**

```css
.sidebar-left  { width: 200px; flex-shrink: 0; }
.sidebar-right { width: 180px; flex-shrink: 0; }
```

**内容区 — 自适应宽度：**

```css
.content {
  flex: 1;  /* 占据两侧栏之外的所有剩余宽度 */
}
```

---

### 等高排列 — Flexbox 的天然优势

在 `flex-direction: row` 的容器中，Flexbox 默认使用 `align-items: stretch`，所有子元素会自动拉伸到与最高子元素相同的高度。这意味着：

> **无需任何额外代码，三列天然等高。**

这是 Flexbox 实现圣杯布局相比传统 float 方案最大的优势。

---

## 关键 CSS 属性速查

| 属性 | 作用 | 用在哪里 |
|------|------|----------|
| `display: flex` | 启用 flex 布局 | `.page` 和 `.main` |
| `flex-direction: column` | 子元素垂直排列 | `.page` |
| `flex-direction: row` | 子元素水平排列 | `.main` |
| `flex: 1` | 可伸缩，占据剩余空间 | `.main` 和 `.content` |
| `flex-shrink: 0` | 不允许被压缩 | `.header`、`.footer`、侧栏 |
| `min-height: 100vh` | 最小高度 = 视口高度 | `.page` |

---

## 自定义指南

### 调整侧栏宽度

直接修改 `.sidebar-left` 和 `.sidebar-right` 的 `width` 值：

```css
.sidebar-left  { width: 250px; }
.sidebar-right { width: 220px; }
```

### 改为弹性侧栏

如果想让侧栏也按比例伸缩，去掉固定 width 并使用 flex：

```css
.sidebar-left  { flex: 1; }  /* 三列等分 */
.content       { flex: 2; }  /* 内容区占两份 */
.sidebar-right { flex: 1; }
```

### 调整 Header / Footer 高度

```css
.header { height: 80px; }  /* 改大 */
.footer { height: 60px; }
```

### 移动端适配（隐藏侧栏）

```css
@media (max-width: 768px) {
  .main { flex-direction: column; }
  .sidebar-left,
  .sidebar-right { width: 100%; }
}
```

---

## 浏览器兼容性

Flexbox 在所有现代浏览器中均有良好支持：

| 浏览器 | 最低版本 |
|--------|---------|
| Chrome | 29+ |
| Firefox | 28+ |
| Safari | 9+ |
| Edge | 12+ |
| IE | 11（部分支持） |

---

## 常见问题

**Q: 为什么 content 区域的内容超出后没有出现滚动条？**
A: 因为 `.content` 设置了 `overflow-y: auto`，只有在内容超出时才会出现垂直滚动条。

**Q: 如何让页面在内容不足时 footer 也固定在底部？**
A: 这正是 `min-height: 100vh` + `flex: 1`（main）的效果。main 会撑满剩余空间，footer 自然被推到底部。

**Q: 三列高度不一致怎么办？**
A: Flexbox row 布局默认 `align-items: stretch`，三列会自动等高。如果出现不一致，检查是否手动设置了 `align-items` 或子元素有固定高度。
