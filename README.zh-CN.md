# 🌿 Animal Island — Typora 主题

> 一款以《集合啦！动物森友会》为灵感来源的 Typora 主题，采用温暖大地色系、薄荷青绿主色与充满游戏感的视觉语言。

[English](./README.md)

---

## ✨ 功能特性

- **温暖治愈的配色** — 奶油米白背景、温暖棕色正文、薄荷青绿（`#19c8b9`）主色调
- **游戏感标题** — H1、H2 渲染为金黄色虚线胶囊标签，两侧带叶子图标装饰
- **精致小装饰** — 引用块左上角叶子图标、`<hr>` 替换为黄色波浪分割线、写作区底部森林剪影
- **深色代码块** — 深暖棕背景，带游戏感 3D 阴影，悬浮时微微上浮
- **精美表格** — 青绿色渐变表头、斑马纹、行悬浮高亮
- **青绿色文字选中** — 选中高亮颜色 `rgba(25, 200, 185, 0.25)`
- **侧边栏完整适配** — 文件树悬浮、激活状态全部主题化
- **打印样式** — 简洁干净的打印排版

---

## 🎨 配色方案

| 变量名 | 色值 | 用途 |
|---|---|---|
| `--animal-primary` | `#19c8b9` | 薄荷青绿 — 链接、强调、列表标记 |
| `--animal-text` | `#794f27` | 温暖棕色 — 标题、加粗文字 |
| `--animal-text-body` | `#725d42` | 正文文字 |
| `--animal-bg` | `#f8f8f0` | 主背景 |
| `--animal-bg-content` | `rgb(247, 243, 223)` | 写作区背景 |
| `--animal-bg-code` | `#2b2118` | 代码块深色背景 |
| `--animal-focus-yellow` | `#ffcc00` | 搜索高亮、H1/H2 边框 |
| `--animal-success` | `#6fba2c` | H3 左边框、成功状态 |

---


## 🚀 安装方法

### 方式一 — 手动安装（推荐）

1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/your-username/animal-island-typora.git
   ```

2. 打开 Typora，进入 **偏好设置 → 外观 → 打开主题文件夹**。

3. 将以下内容复制到 Typora 主题文件夹中：
   - `animal-island.css`
   - `animal-island/`（整个文件夹）

4. 重启 Typora。

5. 进入 **偏好设置 → 外观 → 主题**，选择 **Animal Island** 即可。

### 方式二 — 直接复制

将 `animal-island.css` 和 `animal-island/` 文件夹直接复制到对应系统的 Typora 主题目录：

| 操作系统 | 主题文件夹路径 |
|---|---|
| macOS | `~/Library/Application Support/abnerworks.Typora/themes/` |
| Windows | `%AppData%\Typora\themes\` |
| Linux | `~/.config/Typora/themes/` |

---

## 🖼 样式说明

### 标题样式

| 级别 | 样式 |
|---|---|
| H1 | 金黄色胶囊徽章，虚线边框，两侧叶子图标，居中显示 |
| H2 | 浅黄色胶囊徽章，虚线边框，左侧叶子图标 |
| H3 | 绿色粗左边框（`#6fba2c`），绿色文字 |
| H4 | 薄荷青绿色文字 |
| H5 | 次级暖灰色 |
| H6 | 浅暖灰色 |

### 引用块

卡片浮动风格，圆角边框，左上角带叶子图标装饰。

### 代码块

深色背景（`#2b2118`），暖奶油色文字，游戏感 3D 底部阴影。悬浮时整个代码块微微上移。

### 水平分割线（`---`）

替换为温暖的黄色波浪 SVG（`wave-yellow.svg`）。

---

## 🛠 自定义配置

所有设计 Token 以 CSS 自定义属性的形式定义在 `animal-island.css` 顶部的 `:root` 块中，直接修改变量值即可调整颜色、间距或圆角，无需改动其他样式。

```css
:root {
    --animal-primary: #19c8b9;   /* 修改主色调 */
    --animal-bg:      #f8f8f0;   /* 修改主背景色 */
    --animal-radius:  18px;      /* 修改圆角大小 */
}
```

---

## 📖 字体说明

主题通过 `@import` 加载三款 Google Fonts：

- **[Nunito](https://fonts.google.com/specimen/Nunito)** — 主字体，圆润活泼，与动森风格高度契合
- **[Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)** — 中文字符支持
- **[Zen Maru Gothic](https://fonts.google.com/specimen/Zen+Maru+Gothic)** — 日文圆体，强化游戏视觉感

> **注意：** 字体从 Google Fonts 在线加载，首次使用需要网络连接。如需离线使用，请下载字体文件并本地托管。

---

## 🙏 致谢

- 灵感来源：**[集合啦！动物森友会](https://www.nintendo.com/games/detail/animal-crossing-new-horizons-switch/)**（Nintendo）
- 设计语言参考：**[animal-island-ui](https://github.com/guokaigdg/animal-island-ui)** by [@guokaigdg](https://github.com/guokaigdg)

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源。

欢迎自由使用、修改和分发。如果对你有帮助，欢迎点个 ⭐ Star！

---

<p align="center">用 🌿 和对动物森友会的热爱制作</p>
