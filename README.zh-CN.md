# Deep Natural Language Processing (Oxford, HT 2017) 资料库（中文说明）

本仓库是牛津大学 **Deep Natural Language Processing**（Hilary Term 2017）课程的**讲义（PDF）**与**课程说明**汇总。

> 说明：仓库当前 **不包含源代码**（因此也不存在可文档化的公共 API/函数/组件）。本中文文档覆盖本仓库“对外可用的公共入口”：资料清单、观看/下载方式、以及相关外部链接。

## 快速开始

- **浏览讲义（本地）**：直接打开根目录的 `Lecture *.pdf` 文件即可。
- **观看视频（在线）**：每讲在根 `README.md` 中都有对应 `video` 链接。
- **实践课（外部仓库）**：见下方“Practicals（外部仓库）”。

## 资料结构

- **讲义 PDF**：位于仓库根目录，命名形如：
  - `Lecture 1a - Introduction.pdf`
  - `Lecture 4 - Language Modelling and RNNs Part 2.pdf`
- **课程总览**：
  - 英文：`README.md`
  - 中文（本文件）：`README.zh-CN.md`
- **更完整的中文文档**：`docs/README.md`

## 使用说明（Linux）

### 打开 PDF

在仓库根目录执行：

```bash
xdg-open "Lecture 1a - Introduction.pdf"
```

也可以用任何 PDF 阅读器（如 Evince/Okular）直接打开文件。

### 在浏览器中离线浏览（可选）

如果你想用浏览器点开 PDF：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`（按需自行停止服务）。

## Practicals（外部仓库）

这些实践课不在本仓库内，位于独立仓库：

1. Practical 1: word2vec — `https://github.com/oxford-cs-deepnlp-2017/practical-1`
2. Practical 2: text classification — `https://github.com/oxford-cs-deepnlp-2017/practical-2`
3. Practical 3: RNNs for text classification & LM — `https://github.com/oxford-cs-deepnlp-2017/practical-3`
4. Practical 4: open practical — `https://github.com/oxford-cs-deepnlp-2017/practical-open`

## 文档（公共接口）清单

由于本仓库没有代码，公共“接口”主要是**静态资源与入口文件**：

- **讲义文件（PDF）**：见 `docs/resources.md` 的清单与编号映射
- **视频链接**：见根 `README.md` 每讲条目下的 `[[video]](...)`
- **课程讨论（Piazza）**：根 `README.md` 中提供了入口链接（可能已失效/需要权限）

## 许可证/版权提示

讲义与视频链接的版权归原作者/机构所有。本仓库仅作为课程资料汇总；在再分发或公开引用前，请自行确认授权要求。

