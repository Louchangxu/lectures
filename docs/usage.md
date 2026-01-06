# 使用指南

本仓库主要包含 PDF 讲义与外部链接。下面给出常见使用方式（以 Linux 为主）。

## 打开讲义（PDF）

```bash
xdg-open "Lecture 4 - Language Modelling and RNNs Part 2.pdf"
```

如果你的桌面环境未配置 `xdg-open`，可直接用 PDF 阅读器打开文件（例如 `evince` / `okular`）。

## 在浏览器中离线浏览（可选）

在仓库根目录启动一个静态文件服务：

```bash
python3 -m http.server 8000
```

然后访问：`http://localhost:8000/`

## 批量列出讲义文件（可选）

```bash
ls -1 *.pdf
```

## 快速定位某一讲

先在 `docs/resources.md` 找到对应讲次编号与文件名，然后按文件名打开即可。

## 视频与阅读材料

根 `README.md` 每一讲条目下通常包含：

- `[[slides]](...)`：对应 PDF（本仓库文件）
- `[[video]](...)`：公开视频链接
- `Reading`：阅读材料与论文/博客链接

