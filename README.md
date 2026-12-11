# 历史回溯官 · History Rewind

一座纯静态的「历史博物馆」小站：把五千年，翻成一页页。

## 内容

- **大厅**：四间屋子导航 + 时间长河动效
- **朝代展厅**：秦、汉、唐、宋、元、明清六间展厅，每间一件镇馆之宝 + 大事时间轴
- **千年年表**：从夏到中华人民共和国的 19 个时代节点
- **时光游戏**：猜年份（随机 5 题计分）、时间线排序（3 组轮替）
- **史海工具**：公元年份 → 干支 / 生肖 / 朝代换算；历史上的今天

## 本地预览

```bat
cd history-rewind
python3 -m http.server 8765 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8765/`。直接双击 `index.html` 也能打开。

## 部署 GitHub Pages

1. 推送本目录到 GitHub 仓库（如 `1i2k/history-rewind`）的 `main` 分支
2. 仓库 `Settings → Pages → Source` 选 `Deploy from a branch`，分支选 `main` / 根目录
3. 稍等片刻，访问 `https://1i2k.github.io/history-rewind/`

## 说明

- 单文件 `index.html`，原生 HTML/CSS/JS，hash 路由，无构建、无后端、无外部接口。
- 六张文物照片已以 base64 内联进 HTML，整站只需这一个文件即可运行；原图另存于本地 `assets/`（无需上传）。
- 文物图片仅作学习展示，版权归原拍摄者与馆藏机构所有。
- 历史条目为学习用简编，细节请以权威史书与馆藏资料为准。
