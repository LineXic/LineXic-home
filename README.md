# LineXic 个人主页

LineXic 的个人主页，一个单页静态站：头像、自我介绍、正在做的事、最新文章（实时同步博客 RSS）、联系方式链接。深浅双色，Catppuccin 配色。

线上旧址：<https://i.linexic.top/>（是否已切到本仓库版本以部署平台为准）
博客：<https://www.linexic.top/>

## 技术栈

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| [Astro](https://astro.build/) | ^7.4.1（实装 7.5.5） | 静态站点生成：构建时把页面渲染成纯 HTML，浏览器端零框架运行时 |
| [Tailwind CSS](https://tailwindcss.com/) | ^4.0.0（实装 4.3.5） | 工具类写样式，通过 `@tailwindcss/vite` 插件接入，不需要 `tailwind.config.js` |
| TypeScript | Astro 内置 | `src/data/site.ts` 数据文件 |
| pnpm | — | 包管理 |

没有 React/Vue，没有后端，没有数据库。页面上只有三段原生 JS：深浅切换、北京时间时钟、RSS 文章同步。

## 安装与运行

环境要求：**Node.js ≥ 22.23.4**（Astro 7 的要求，低于这个版本构建会直接报错）、pnpm。

```bash
# 1. 克隆
git clone https://github.com/LineXic/LineXic-home.git
cd LineXic-home

# 2. 安装依赖（只有 astro、tailwindcss、@tailwindcss/vite 三个）
pnpm install

# 3. 本地开发（热更新，监听 0.0.0.0:4322，局域网也能访问）
pnpm dev
# 打开 http://localhost:4322

# 4. 构建静态站（产物在 dist/，纯 HTML/CSS/JS，可部署到任意静态托管）
pnpm build

# 5. 本地预览构建产物
pnpm preview
```

部署到 Vercel 或 Cloudflare Pages（推荐，二选一）：仓库已带好两边的配置文件，连上仓库就能直接用，不用手填构建设置。

- **Vercel**：Import 本仓库即可。根目录 `vercel.json` 已声明 framework=astro、构建命令 `pnpm build`、输出目录 `dist`、安装命令 `pnpm install`。之后每次 push 到 main 自动重新部署。
- **Cloudflare Pages**：Workers & Pages → Create → Pages → Connect to Git 选本仓库。根目录 `wrangler.toml` 已声明 `pages_build_output_dir = "dist"`；控制台里构建命令填 `pnpm build`、构建输出目录填 `dist`（若控制台已自动识别可直接保存）。之后每次 push 到 main 自动重新部署，自定义域名在项目 Settings → Custom domains 里绑。

也可以把 `dist/` 丢到 GitHub Pages 或自己的服务器，纯静态文件无特殊要求。

## 目录结构与每个文件的作用

```
LineXic-home/
├── astro.config.mjs          # Astro 配置
├── vercel.json               # Vercel 部署配置（连仓库即用）
├── wrangler.toml             # Cloudflare Pages 部署配置（输出目录 dist）
├── package.json              # 依赖与脚本
├── pnpm-lock.yaml            # 依赖锁定文件（pnpm 自动生成，不要手改）
├── .gitignore                # 忽略 node_modules/、dist/、.astro/
├── public/                   # 静态资源，原样复制到站点根目录
│   ├── avatar.png            # 头像（1254×1254，页面上显示为圆形）
│   ├── favicon.ico           # 浏览器标签图标（16/32/64 三个尺寸打包在一个文件里）
│   ├── favicon-64.png        # 64×64 PNG 版图标
│   └── apple-touch-icon.png  # 180×180，iOS 添加到主屏幕时用
└── src/
    ├── styles/
    │   └── global.css        # Tailwind 入口 + Catppuccin 主题色 + 深色模式变体
    ├── data/
    │   └── site.ts           # 站点数据：标签、项目卡片、链接
    ├── layouts/
    │   └── Layout.astro      # 页面骨架：<head>、标题、favicon 引用
    ├── components/
    │   ├── Header.astro      # 顶部栏：站名 + 深浅模式切换按钮
    │   ├── Footer.astro      # 页脚：版权行 + 北京时间时钟
    │   ├── Card.astro        # 通用卡片（项目区用）
    │   └── LatestPosts.astro # 最新文章：浏览器端实时 fetch 博客 RSS 渲染
    └── pages/
        └── index.astro       # 唯一页面：把上面所有组件组装起来
```

构建时还会生成两个目录，都已在 `.gitignore` 里，不要提交：

- `node_modules/`：依赖包
- `dist/`：构建产物
- `.astro/`：Astro 生成的类型定义

### 逐个文件说明

**`astro.config.mjs`** —— Astro 的总配置。只有两件事：开发服务器监听所有网卡、端口 4322；把 Tailwind 的 Vite 插件挂上。Tailwind 4 是 CSS 优先配置，所以这里不需要再写主题。

**`package.json`** —— 项目名 `linexic-home`，三个脚本 `dev` / `build` / `preview`，三个依赖。改端口就改脚本里的 `--port` 和 `astro.config.mjs` 里的 `port`，两处保持一致。

**`src/styles/global.css`** —— 全站唯一样式文件，三部分：

1. `@import "tailwindcss";` 引入 Tailwind。
2. `@custom-variant dark (...)` 把 Tailwind 的 `dark:` 变体改成「`html` 上有 `.dark` 类才生效」，这样深浅切换由按钮控制，而不是跟随系统。页面里写 `bg-latte-card dark:bg-mocha-card` 就是浅色用 Latte、深色用 Mocha。
3. `@theme` 里定义 Catppuccin 两套颜色变量（`--color-latte-*` / `--color-mocha-*`：base 背景、card 卡片、text 主文字、sub 次要文字、accent 强调蓝、peach 桃色、border 边框）。定义完就能在工具类里直接用，如 `text-latte-sub`、`border-mocha-border`。换配色只改这里。

**`src/data/site.ts`** —— 所有「内容数据」集中放这里，改内容不用碰页面结构：

- `traits`：介绍下面那排小标签（身份、地址、语言等）
- `projects`：「正在做的事」三张卡片（名称、描述、链接、分类标签）
- `links`：「找到我」那排链接按钮

注意：最新文章不在这里，它是实时同步的，见 `LatestPosts.astro`。

**`src/layouts/Layout.astro`** —— 页面骨架组件。负责 `<!doctype html>`、`<head>`（charset、viewport、标题、三个 favicon 引用）、引入 `global.css`，中间 `<slot />` 是页面内容插槽。标题默认 `LineXic`，页面可以传 `title` 覆盖。

**`src/components/Header.astro`** —— 顶部栏：左边站名，右边深浅切换按钮。下面的 `<script>` 给按钮绑点击事件，切换 `document.documentElement`（即 `<html>`）上的 `dark` 类，并同步按钮文字。当前不记忆选择，刷新回浅色；想记住就往 `localStorage` 存一下再在 Layout 里提前读。

**`src/components/Footer.astro`** —— 页脚：左边版权行，右边北京时间。脚本每秒用 `toLocaleTimeString('zh-CN', { timeZone: 'Asia/Shanghai' })` 刷新时钟，访客在任何时区看到的都是北京时间。

**`src/components/Card.astro`** —— 通用卡片组件，接收四个 props：`tag`（顶部小标签）、`title`、`desc`（可空，空就不渲染描述行）、`url`（整卡可点，新窗口打开）。「正在做的事」区用它渲染 `projects`。

**`src/components/LatestPosts.astro`** —— 最新文章，**实时同步**，不写死数据。原理：页面打开后，浏览器端 `fetch('https://www.linexic.top/rss.xml')` 拉博客 RSS，用 `DOMParser` 解析 XML，取最新 6 篇，把日期、标题、摘要拼成和 Card 同款样式的卡片注入页面。博客 RSS 带 `Access-Control-Allow-Origin: *`，所以跨域 fetch 没问题。拉取失败时显示兜底文案和博客链接。改显示篇数改脚本里的 `slice(0, 6)`；换数据源改 fetch 的 URL。

**`src/pages/index.astro`** —— 唯一页面，纯组装：引入 Layout、Header、Footer、Card、LatestPosts 和 `site.ts` 的数据，从上到下排：头像+标题、介绍、标签、「正在做的事」卡片网格、「最新文章」、「找到我」链接、页脚。样式全部是 Tailwind 工具类（`mx-auto max-w-[860px]` 居中限宽、`grid grid-cols-[repeat(auto-fit,minmax(240px,1fr))]` 自适应卡片网格等），没有手写 CSS 块。

**`public/` 下四张图** —— 头像和三张图标。`public/` 里的文件构建时原样复制到站点根目录，引用路径就是 `/avatar.png` 这种。换头像直接覆盖 `avatar.png`；favicon 是从头像生成的，换头像后记得重新生成三个图标文件。

## 常见修改

| 想改什么 | 改哪里 |
| --- | --- |
| 自我介绍文案 | `src/pages/index.astro` 里介绍那段 `<p>` |
| 标签 / 项目卡片 / 链接 | `src/data/site.ts` 对应数组，加一项就多一张卡 |
| 头像 | 覆盖 `public/avatar.png`，并重新生成 favicon 三件套 |
| 网页标题 | `src/pages/index.astro` 里 `<Layout title="...">` |
| 配色 | `src/styles/global.css` 的 `@theme` 颜色变量 |
| 文章显示篇数 | `src/components/LatestPosts.astro` 里 `slice(0, 6)` |
| 端口 | `package.json` 脚本 + `astro.config.mjs`，两处一起改 |
| 加新页面 | 在 `src/pages/` 新建 `.astro` 文件，文件名即路由 |

## 版本历史

- 2027-01-01：新版主页上线本仓库（覆盖旧版）。Astro 单页 + Catppuccin 深浅双色，信息参考旧主页 i.linexic.top。
- 2027-01-01：样式改用 Tailwind CSS 4，拆分 Layout / Header / Footer / Card 组件与 `src/data/site.ts` 数据层。
- 2027-01-01：最新文章从写死列表改为实时同步博客 RSS。
