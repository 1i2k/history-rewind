# 历史回溯官 · History Rewind

一座纯静态的「历史博物馆」小站：把五千年，翻成一页页。

## 内容

- **大厅**：四间屋子导航 + 时间长河动效
- **朝代展厅 · 3D 立体绘本**：Three.js 真 3D 立体弹出书，总览 / 先秦 / 秦汉 / 魏晋隋唐 / 宋元明清五章；每章文物从书页弹起，可拖拽旋转、滚轮缩放，点击文物弹出知识点浮层；每章配时间轴、时代关键词、重要内容、重要事件、代表人物、文化与制度成就、历史影响七板块图鉴
- **千年年表**：从夏到中华人民共和国的 19 个时代节点
- **时光游戏**：猜年份（随机 5 题计分）、时间线排序（3 组轮替）
- **史海工具**：公元年份 → 干支 / 生肖 / 朝代换算；历史上的今天

## 本地预览

```bat
cd history-rewind
python -m http.server 8765 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8765/`。直接双击 `index.html` 也能打开（3D 绘本经 jsDelivr CDN 加载 Three.js，需联网）。

## 部署 GitHub Pages

1. 推送本目录到 GitHub 仓库（如 `1i2k/history-rewind`）的 `main` 分支
2. 仓库 `Settings → Pages → Source` 选 `Deploy from a branch`，分支选 `main` / 根目录
3. 稍等片刻，访问 `https://1i2k.github.io/history-rewind/`

## 说明

- 单文件 `index.html`，原生 HTML/CSS/JS + Three.js 0.160（ES Module + importmap，jsDelivr CDN），hash 路由，无构建、无后端。
- 立体书与文物模型为原创低多边形纸雕风格建模，场景与文案均为重新编写，仅借鉴立体弹出书形式。
- 支持 `prefers-reduced-motion` 降级；旧版 `#/dynasty/...` 深链自动跳转进展厅。
- 历史条目为学习用简编，细节请以权威史书与馆藏资料为准。
