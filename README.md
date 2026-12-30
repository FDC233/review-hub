# 学习中心 · 高数 × 化学 × 历史 × 思修

四科交互式复习资料：复习讲义、综合测试卷、刷题训练，以及可打印的 PDF。全部页面自包含、离线可用，电脑和手机都能打开。

## 在线访问

**👉 [打开学习中心](https://fdc233.github.io/review-hub/)**

（GitHub Pages 会自动跳转到 `interactive-review/index.html`。）

## 内容

| 科目 | 复习讲义 | 综合测试卷 | 刷题训练 |
|---|---|---|---|
| 高等数学（含下册拓展） | [高数讲义](docs/interactive-review/math-handbook.html) · 13 章 152 例题 · [PDF](docs/math-review/高等数学（上）复习讲义.pdf) | [高数考卷](docs/interactive-review/math-exam.html)（23 题 · 上册 7 章） | [高数刷题](docs/interactive-review/math-practice.html) · 52 题 · 13 章 |
| 无机及分析化学 | [化学讲义](docs/interactive-review/chem-handbook.html) · 7 章 78 例题 · [PDF](docs/chem-review/无机及分析化学复习讲义.pdf) | [化学考卷](docs/interactive-review/chem-exam.html)（23 题） | [化学刷题](docs/interactive-review/chem-practice.html) · 35 题 |
| 中国近现代史纲要 | [历史讲义](docs/interactive-review/history-handbook.html) · 10 章 47 例题 · [PDF](docs/history-review/中国近现代史纲要复习讲义.pdf) | [历史考卷](docs/interactive-review/history-exam.html)（37 题） | [历史刷题](docs/interactive-review/history-practice.html) · 40 题 |
| 思想道德与法治 | [思修讲义](docs/interactive-review/sixiu-handbook.html) · 绪论+6 章 23 例题 · 22 个背中背考点 · [PDF](docs/sixiu-review/思想道德与法治复习讲义.pdf) | [思修考卷](docs/interactive-review/sixiu-exam.html)（37 题） | [思修刷题](docs/interactive-review/sixiu-practice.html) · 40 题 |

## 功能

- **复习讲义**：例题解答默认收起、点击查看；「已掌握」标记与进度；只看待复习；关键词搜索并跳转；目录高亮；**阅读进度自动保存——下次进入自动跳回上次看到的位置**（含节内位置；首页卡片显示「上次读到…」）；深色/浅色主题；手机端抽屉目录。
- **综合测试卷**：120 分钟倒计时、暂停/继续、时间到自动交卷；单选/多选自动判分；填空自动比对 + 自评（高数、化学）；计算/简答/材料题对照参考答案自评；成绩单、只看错题、打印成绩单、重新考试；刷新恢复进度。
- **刷题训练**（四科共 **167 题**）：按章节筛选、全部/未做/错题筛选；点击选项立刻判对错并看解析；答错自动进错题本；随机一题；进度保存在本机浏览器。
- **手机适配**：全部 13 个交互页面在 320 / 360 / 390 / 430 px 下做过自动化审计，无横向溢出；考卷顶栏、刷题页、公式显示均做了窄屏适配。
- **完全离线**：所有 HTML 把样式、脚本、KaTeX 字体与数据内嵌，单个文件即可打开；GitHub Pages 只是方便在线访问。

## 目录结构

```
docs/
├─ index.html                 # 自动跳转到 interactive-review/
├─ interactive-review/        # 四科交互 HTML（首页 + 讲义/考卷/刷题各 12 个页面）
├─ math-review/                # 高数 PDF（讲义 + 综合测试卷）
├─ chem-review/                # 化学 PDF
├─ history-review/             # 历史 PDF
└─ sixiu-review/               # 思修 PDF
```

## 说明

- 数据来源：高数（`mathpdf` 38 份 + 新增「高数」8 份资料）、化学、历史 19 份、思修 19 份（重点为《思修背中背》）；历史与思修旧版资料与 2023 年版教材不一致处按 2023 年版教材更新。
- 进度、刷题记录、考试成绩保存在浏览器本机（localStorage），不会上传到服务器；换设备/清浏览器数据不会同步。
- 高数综合测试卷仍覆盖上册七章；新增下册六章（第 8～13 章）在讲义与高数刷题中覆盖。
- 打印版 PDF 在首页卡片底部和各科目录下均可打开/下载。

## 本地构建

源文件位于本机工作区（`D:\WhaleGirl\works`），交互端由 `interactive-review/build/build.mjs` 生成，高数 PDF 由 `math-review/build/make_all.ps1` 生成，历史/思修 PDF 由 `interactive-review/build/makepdf.ps1` 生成。详细说明见各项目的 README。

---

由 **冰凉主人的星渊之鲸** 整理。

## DLC1 历史与思修整卷练习（2026-12-27）

- 历史刷题 120 题（原 40 + DLC1 新增 80）；思修刷题 93 题（原 40 + DLC1 新增 53）。
- 历史整卷练习库：`docs/interactive-review/history-papers.html`；思修整卷练习库：`docs/interactive-review/sixiu-papers.html`。
- 历史 2 套整卷：2016-2017 期末 B 卷（整理补全，44 题 100 分）、DLC1 题库综合模拟卷（42 题 100 分）。
- 思修 2 套整卷：模拟试题一（55 题 100 分，含答案）、2018 C 卷（48 题 100 分，补全客观题答案与解析）。
- 讲义 PDF（历史 44 页、思修 31 页）与 HTML 附录均加入 DLC1 资料整合、易错辨析/高频考点。

## DLC3 高数二重积分与期末大题（2026-12-30）

- 高数讲义 HTML/PDF 同步更新：第七章 7.2 直角坐标系下二重积分计算、7.3 作业点评，新增 DLC3 专题（2026 高数 C 期末大题 6 道 + 第七章作业点评精讲 + 交换积分次序速查）。
- 高数例题 152 → 176，全站 300 → 324；首页与高数卡片已更新。

## 公式手册（2026-12-30）

- 高数公式手册：`docs/interactive-review/math-formulas.html`（10 模块 / 127 条公式）。
- 化学公式手册：`docs/interactive-review/chem-formulas.html`（8 模块 / 106 条公式）。
- 每条公式标注基础/衍生/进阶、用途、变量含义与提示；支持关键词搜索、模块与层级筛选、一键复制 LaTeX、深色模式与手机端。
- 已并入高数、化学讲义 PDF 与 HTML（高数 101 页，化学 67 页）。
