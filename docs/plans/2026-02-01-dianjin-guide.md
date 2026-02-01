# 美团外卖点金推广参数设置指南 - 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 创建一个美观、易用的Web页面，指导新运营人员设置美团外卖点金推广参数。

**Architecture:** 纯静态单页应用，采用步骤卡片式布局，包含响应式设计、深色模式、图片放大和目录导航功能。使用CSS变量实现主题切换，原生JavaScript实现交互功能。

**Tech Stack:** HTML5, CSS3 (Flexbox/Grid, CSS Variables), Vanilla JavaScript (ES6+)

---

## 需求概述

### 核心内容模块

1. **基础设置**
   - 推广模式：手动推广
   - 推广预算：50元
   - 推广出价：0.3元

2. **定向推广参数**
   - 时间加价：午餐+0.1元，晚餐+0.1元
   - 人群加价：店铺新客+0.2元，潜力新客+0.3元
   - 品类偏好：对应品类+0.2元
   - 搜索加价：搜索流量+0.3元

3. **后续调整策略**
   - 烧钱过快：出价下调0.1元
   - 烧钱过慢：出价上涨0.1元
   - 目标：50元烧一天

4. **效果观察指标**
   - 进店率 > 行业均值
   - 下单转化率稳定递增

### 功能需求

- [x] 响应式设计（手机/平板/电脑）
- [x] 深色模式切换
- [x] 图片放大功能
- [x] 目录导航

---

## 项目结构

```
dianjintuiguang-zhinan/
├── index.html          # 主页面
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── main.js         # 交互逻辑
├── images/
│   ├── image.png       # 参数设置截图1
│   └── image 1.png     # 参数设置截图2
└── docs/
    └── plans/
        └── 2026-02-01-dianjin-guide.md  # 本计划文档
```

---

## Task 1: 创建项目目录结构

**Files:**
- Create: `css/style.css`
- Create: `js/main.js`
- Create: `images/` (移动现有图片)

**Step 1: 创建目录**

```bash
mkdir -p css js images
```

**Step 2: 移动图片到images目录**

```bash
move "image.png" "images/image.png"
move "image 1.png" "images/image-1.png"
```

**Step 3: 创建空的CSS和JS文件**

创建 `css/style.css` 和 `js/main.js` 空文件。

---

## Task 2: 创建HTML基础结构

**Files:**
- Create: `index.html`

**Step 1: 创建HTML文件**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>美团外卖点金推广参数设置指南</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <!-- 顶部导航栏 -->
    <header class="header">
        <div class="header-content">
            <h1 class="logo">点金推广指南</h1>
            <nav class="nav-actions">
                <button id="theme-toggle" class="btn-icon" aria-label="切换主题">
                    <span class="icon-sun">☀️</span>
                    <span class="icon-moon">🌙</span>
                </button>
            </nav>
        </div>
    </header>

    <!-- 侧边目录导航 -->
    <aside class="sidebar" id="sidebar">
        <nav class="toc">
            <h3>目录</h3>
            <ul>
                <li><a href="#intro">简介</a></li>
                <li><a href="#basic-settings">基础设置</a></li>
                <li><a href="#targeting">定向推广</a></li>
                <li><a href="#adjustment">后续调整</a></li>
                <li><a href="#monitoring">效果观察</a></li>
            </ul>
        </nav>
    </aside>

    <!-- 主内容区 -->
    <main class="main-content">
        <!-- 内容将在后续任务中添加 -->
    </main>

    <!-- 图片放大模态框 -->
    <div class="modal" id="image-modal">
        <span class="modal-close">&times;</span>
        <img class="modal-image" id="modal-image" src="" alt="">
    </div>

    <script src="js/main.js"></script>
</body>
</html>
```

**Step 2: 验证HTML结构**

在浏览器中打开 `index.html`，确认页面可以正常加载。

---

## Task 3: 实现CSS基础样式和主题变量

**Files:**
- Modify: `css/style.css`

**Step 1: 添加CSS变量和重置样式**

```css
/* CSS变量 - 浅色主题 */
:root {
    --bg-primary: #f5f7fa;
    --bg-secondary: #ffffff;
    --bg-card: #ffffff;
    --text-primary: #1a1a2e;
    --text-secondary: #4a4a68;
    --text-muted: #8888a0;
    --accent: #ff6b35;
    --accent-light: #fff0eb;
    --border: #e8e8f0;
    --shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
    --shadow-hover: 0 8px 30px rgba(0, 0, 0, 0.12);
    --radius: 16px;
    --radius-sm: 8px;
    --transition: 0.3s ease;
}

/* 深色主题 */
[data-theme="dark"] {
    --bg-primary: #0f0f1a;
    --bg-secondary: #1a1a2e;
    --bg-card: #252540;
    --text-primary: #f0f0f5;
    --text-secondary: #b8b8d0;
    --text-muted: #6868a0;
    --accent: #ff8c5a;
    --accent-light: #2a2040;
    --border: #3a3a50;
    --shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
    --shadow-hover: 0 8px 30px rgba(0, 0, 0, 0.4);
}

/* 重置样式 */
*, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
    background: var(--bg-primary);
    color: var(--text-primary);
    line-height: 1.6;
    transition: background var(--transition), color var(--transition);
}
```

**Step 2: 验证主题变量**

在浏览器开发者工具中检查CSS变量是否正确应用。

---

## Task 4: 实现头部和侧边栏样式

**Files:**
- Modify: `css/style.css`

**Step 1: 添加头部样式**

```css
/* 头部导航 */
.header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    height: 64px;
    background: var(--bg-secondary);
    border-bottom: 1px solid var(--border);
    z-index: 100;
    transition: background var(--transition);
}

.header-content {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 24px;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--accent);
}

.btn-icon {
    width: 40px;
    height: 40px;
    border: none;
    border-radius: var(--radius-sm);
    background: var(--bg-primary);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    transition: all var(--transition);
}

.btn-icon:hover {
    background: var(--accent-light);
}

/* 主题切换图标 */
.icon-moon { display: none; }
[data-theme="dark"] .icon-sun { display: none; }
[data-theme="dark"] .icon-moon { display: inline; }
```

**Step 2: 添加侧边栏样式**

```css
/* 侧边目录 */
.sidebar {
    position: fixed;
    top: 64px;
    left: 0;
    width: 240px;
    height: calc(100vh - 64px);
    background: var(--bg-secondary);
    border-right: 1px solid var(--border);
    padding: 24px;
    overflow-y: auto;
    transition: transform var(--transition), background var(--transition);
}

.toc h3 {
    font-size: 0.875rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: var(--text-muted);
    margin-bottom: 16px;
}

.toc ul {
    list-style: none;
}

.toc li {
    margin-bottom: 8px;
}

.toc a {
    display: block;
    padding: 8px 12px;
    color: var(--text-secondary);
    text-decoration: none;
    border-radius: var(--radius-sm);
    transition: all var(--transition);
}

.toc a:hover,
.toc a.active {
    background: var(--accent-light);
    color: var(--accent);
}
```

---

## Task 5: 实现主内容区和卡片样式

**Files:**
- Modify: `css/style.css`

**Step 1: 添加主内容区样式**

```css
/* 主内容区 */
.main-content {
    margin-left: 240px;
    margin-top: 64px;
    padding: 40px;
    min-height: calc(100vh - 64px);
}

.container {
    max-width: 900px;
    margin: 0 auto;
}
```

**Step 2: 添加卡片样式**

```css
/* 步骤卡片 */
.step-card {
    background: var(--bg-card);
    border-radius: var(--radius);
    padding: 32px;
    margin-bottom: 24px;
    box-shadow: var(--shadow);
    transition: all var(--transition);
}

.step-card:hover {
    box-shadow: var(--shadow-hover);
    transform: translateY(-2px);
}

.step-number {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    background: var(--accent);
    color: white;
    border-radius: 50%;
    font-weight: 700;
    margin-bottom: 16px;
}

.step-title {
    font-size: 1.5rem;
    font-weight: 700;
    margin-bottom: 16px;
    color: var(--text-primary);
}

.step-content {
    color: var(--text-secondary);
}
```

---

## Task 6: 实现参数表格和高亮样式

**Files:**
- Modify: `css/style.css`

**Step 1: 添加参数表格样式**

```css
/* 参数表格 */
.param-table {
    width: 100%;
    border-collapse: collapse;
    margin: 16px 0;
}

.param-table th,
.param-table td {
    padding: 12px 16px;
    text-align: left;
    border-bottom: 1px solid var(--border);
}

.param-table th {
    background: var(--bg-primary);
    font-weight: 600;
    color: var(--text-muted);
    font-size: 0.875rem;
}

.param-table td {
    color: var(--text-secondary);
}

/* 高亮数值 */
.highlight {
    display: inline-block;
    padding: 4px 12px;
    background: var(--accent-light);
    color: var(--accent);
    border-radius: 20px;
    font-weight: 600;
}
```

---

## Task 7: 实现图片和模态框样式

**Files:**
- Modify: `css/style.css`

**Step 1: 添加图片样式**

```css
/* 图片容器 */
.image-container {
    margin: 24px 0;
    border-radius: var(--radius-sm);
    overflow: hidden;
    cursor: zoom-in;
}

.image-container img {
    width: 100%;
    display: block;
    transition: transform var(--transition);
}

.image-container:hover img {
    transform: scale(1.02);
}

.image-caption {
    padding: 12px;
    background: var(--bg-primary);
    font-size: 0.875rem;
    color: var(--text-muted);
    text-align: center;
}
```

**Step 2: 添加模态框样式**

```css
/* 图片放大模态框 */
.modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.9);
    z-index: 1000;
    align-items: center;
    justify-content: center;
}

.modal.active {
    display: flex;
}

.modal-image {
    max-width: 90%;
    max-height: 90%;
    border-radius: var(--radius-sm);
}

.modal-close {
    position: absolute;
    top: 20px;
    right: 30px;
    color: white;
    font-size: 40px;
    cursor: pointer;
    transition: color var(--transition);
}

.modal-close:hover {
    color: var(--accent);
}
```

---

## Task 8: 实现响应式设计

**Files:**
- Modify: `css/style.css`

**Step 1: 添加响应式媒体查询**

```css
/* 响应式设计 */
@media (max-width: 1024px) {
    .sidebar {
        transform: translateX(-100%);
    }
    
    .sidebar.active {
        transform: translateX(0);
    }
    
    .main-content {
        margin-left: 0;
    }
}

@media (max-width: 768px) {
    .main-content {
        padding: 24px 16px;
    }
    
    .step-card {
        padding: 24px;
    }
    
    .step-title {
        font-size: 1.25rem;
    }
    
    .param-table {
        font-size: 0.875rem;
    }
    
    .param-table th,
    .param-table td {
        padding: 8px 12px;
    }
}
```

---

## Task 9: 实现JavaScript交互 - 主题切换

**Files:**
- Modify: `js/main.js`

**Step 1: 添加主题切换功能**

```javascript
// 主题切换
const themeToggle = document.getElementById('theme-toggle');
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)');

function setTheme(isDark) {
    document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
}

// 初始化主题
const savedTheme = localStorage.getItem('theme');
if (savedTheme) {
    setTheme(savedTheme === 'dark');
} else {
    setTheme(prefersDark.matches);
}

// 切换按钮事件
themeToggle.addEventListener('click', () => {
    const isDark = document.documentElement.getAttribute('data-theme') === 'dark';
    setTheme(!isDark);
});
```

---

## Task 10: 实现JavaScript交互 - 图片放大

**Files:**
- Modify: `js/main.js`

**Step 1: 添加图片放大功能**

```javascript
// 图片放大模态框
const modal = document.getElementById('image-modal');
const modalImage = document.getElementById('modal-image');
const modalClose = document.querySelector('.modal-close');

document.querySelectorAll('.image-container img').forEach(img => {
    img.addEventListener('click', () => {
        modal.classList.add('active');
        modalImage.src = img.src;
    });
});

modalClose.addEventListener('click', () => {
    modal.classList.remove('active');
});

modal.addEventListener('click', (e) => {
    if (e.target === modal) {
        modal.classList.remove('active');
    }
});

// ESC键关闭
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
        modal.classList.remove('active');
    }
});
```

---

## Task 11: 实现JavaScript交互 - 目录导航高亮

**Files:**
- Modify: `js/main.js`

**Step 1: 添加滚动监听和导航高亮**

```javascript
// 目录导航高亮
const sections = document.querySelectorAll('section[id]');
const tocLinks = document.querySelectorAll('.toc a');

function updateActiveLink() {
    const scrollPos = window.scrollY + 100;
    
    sections.forEach(section => {
        const top = section.offsetTop;
        const height = section.offsetHeight;
        const id = section.getAttribute('id');
        
        if (scrollPos >= top && scrollPos < top + height) {
            tocLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${id}`) {
                    link.classList.add('active');
                }
            });
        }
    });
}

window.addEventListener('scroll', updateActiveLink);
updateActiveLink();
```

---

## Task 12: 添加HTML主内容 - 简介和基础设置

**Files:**
- Modify: `index.html`

**Step 1: 在main-content中添加简介部分**

在 `<main class="main-content">` 内添加：

```html
<div class="container">
    <!-- 简介 -->
    <section id="intro" class="step-card">
        <span class="step-number">0</span>
        <h2 class="step-title">简介</h2>
        <div class="step-content">
            <p>本指南用于指导新运营设置美团外卖点金推广参数。</p>
            <p>操作路径：<strong>门店推广 → 点金推广 → 右上方推广设置</strong></p>
        </div>
    </section>
</div>
```

---

## Task 13: 添加HTML主内容 - 基础设置卡片

**Files:**
- Modify: `index.html`

**Step 1: 添加基础设置部分**

```html
<!-- 基础设置 -->
<section id="basic-settings" class="step-card">
    <span class="step-number">1</span>
    <h2 class="step-title">基础设置</h2>
    <div class="step-content">
        <table class="param-table">
            <thead>
                <tr>
                    <th>参数</th>
                    <th>设置值</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>推广模式</td>
                    <td><span class="highlight">手动推广</span></td>
                </tr>
                <tr>
                    <td>推广预算</td>
                    <td><span class="highlight">50元</span></td>
                </tr>
                <tr>
                    <td>推广出价</td>
                    <td><span class="highlight">0.3元</span></td>
                </tr>
            </tbody>
        </table>
    </div>
</section>
```

---

## Task 14: 添加HTML主内容 - 定向推广卡片

**Files:**
- Modify: `index.html`

**Step 1: 添加定向推广部分**

```html
<!-- 定向推广 -->
<section id="targeting" class="step-card">
    <span class="step-number">2</span>
    <h2 class="step-title">定向推广参数</h2>
    <div class="step-content">
        <p>点击进入<strong>定向推广</strong>，设置以下参数：</p>
        
        <h4>时间加价</h4>
        <table class="param-table">
            <tr><td>午餐时段</td><td><span class="highlight">+0.1元</span></td></tr>
            <tr><td>晚餐时段</td><td><span class="highlight">+0.1元</span></td></tr>
        </table>
        
        <h4>人群加价 - 顾客类型</h4>
        <table class="param-table">
            <tr><td>店铺新客</td><td><span class="highlight">+0.2元</span></td></tr>
            <tr><td>潜力新客</td><td><span class="highlight">+0.3元</span></td></tr>
        </table>
        <p class="tip">注：潜力新客始终比店铺新客多0.1元</p>
        
        <h4>品类偏好</h4>
        <table class="param-table">
            <tr><td>店铺对应品类</td><td><span class="highlight">+0.2元</span></td></tr>
        </table>
        
        <h4>搜索加价</h4>
        <table class="param-table">
            <tr><td>搜索流量</td><td><span class="highlight">+0.3元</span></td></tr>
        </table>
    </div>
</section>
```

---

## Task 15: 添加HTML主内容 - 截图展示

**Files:**
- Modify: `index.html`

**Step 1: 添加参数设置截图**

```html
<!-- 参数设置截图 -->
<div class="step-card">
    <h3>参数设置截图参考</h3>
    <div class="image-container">
        <img src="images/image.png" alt="参数设置截图1">
        <p class="image-caption">点击图片可放大查看</p>
    </div>
    <div class="image-container">
        <img src="images/image-1.png" alt="参数设置截图2">
        <p class="image-caption">点击图片可放大查看</p>
    </div>
</div>
```

---

## Task 16: 添加HTML主内容 - 后续调整卡片

**Files:**
- Modify: `index.html`

**Step 1: 添加后续调整部分**

```html
<!-- 后续调整 -->
<section id="adjustment" class="step-card">
    <span class="step-number">3</span>
    <h2 class="step-title">后续调整策略</h2>
    <div class="step-content">
        <p>第一天需要观察点金推广烧钱的速度：</p>
        <table class="param-table">
            <tr>
                <td>烧钱过快</td>
                <td>推广出价 <span class="highlight">下调0.1元</span></td>
            </tr>
            <tr>
                <td>烧钱过慢</td>
                <td>推广出价 <span class="highlight">上涨0.1元</span></td>
            </tr>
        </table>
        <p><strong>目标：</strong>50元烧一天</p>
        <p><strong>调整周期：</strong>约1-2天趋于稳定</p>
    </div>
</section>
```

---

## Task 17: 添加HTML主内容 - 效果观察卡片

**Files:**
- Modify: `index.html`

**Step 1: 添加效果观察部分**

```html
<!-- 效果观察 -->
<section id="monitoring" class="step-card">
    <span class="step-number">4</span>
    <h2 class="step-title">效果观察</h2>
    <div class="step-content">
        <p>稳定后需要持续观察以下指标：</p>
        <table class="param-table">
            <tr>
                <td>进店率</td>
                <td>应 <span class="highlight">大于行业均值</span></td>
            </tr>
            <tr>
                <td>下单转化率</td>
                <td>应 <span class="highlight">稳定递增</span></td>
            </tr>
        </table>
        <p>如果以上指标达标，说明点金推广带来的人群非常精准，后续可持续提高推广预算来扩大单量。</p>
    </div>
</section>
```

---

## Task 18: 添加提示样式

**Files:**
- Modify: `css/style.css`

**Step 1: 添加提示文字样式**

```css
/* 提示文字 */
.tip {
    margin-top: 8px;
    padding: 12px;
    background: var(--accent-light);
    border-left: 3px solid var(--accent);
    border-radius: var(--radius-sm);
    font-size: 0.875rem;
    color: var(--text-secondary);
}

h4 {
    margin-top: 20px;
    margin-bottom: 8px;
    color: var(--text-primary);
    font-size: 1rem;
}
```

---

## Task 19: 测试和验证

**Step 1: 在浏览器中打开页面**

```bash
start index.html
```

**Step 2: 验证清单**

- [ ] 页面正常加载，无控制台错误
- [ ] 深色模式切换正常工作
- [ ] 图片点击可放大，ESC可关闭
- [ ] 目录导航点击可跳转
- [ ] 滚动时目录高亮正确更新
- [ ] 手机端响应式布局正常

---

## 执行选项

**计划已完成并保存到 `docs/plans/2026-02-01-dianjin-guide.md`。**

两种执行方式：

**1. Subagent-Driven（当前会话）** - 我逐任务派发子代理，任务间审查，快速迭代

**2. Parallel Session（独立会话）** - 打开新会话使用 executing-plans，批量执行带检查点

选择哪种方式？
