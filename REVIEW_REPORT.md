# microeco_tutorial 文档审阅报告

- 审阅日期：2026-12-05
- 审阅对象：`microeco_tutorial` 教程库（16 个 Rmd 章节、`index.Rmd`、构建/部署配置、README、依赖清单、已生成站点）
- 审阅目标：检查文档内容、代码示例、统计表述、章节一致性、依赖与构建配置中的问题，提出改造优化建议
- 本次范围：审阅并完成 P0–P3 优化

> **修复状态（2026-12-05）**：P0–P3 已处理；P2 的版本漂移以“说明当前目标版本”的方式处理。修复明细与验证见文末“九、本次修复记录”。

---

## 一、总体结论

教程整体结构完整，章节组织清晰，新增的 `trans_multiomics`、`trans_mst`、`trans_rarefy`、`trans_niche/trans_phylo` 等章节与当前 microeco 2.5.0 API 基本对得上；各章图片引用、页面链接的完整度较高。

修复前版本存在 **2 个 P0 问题、若干会误导读者或导致示例报错的问题**，已在本次优化中处理：

| 级别 | 原始数量 | 说明 | 当前状态 |
|---|---:|---|---|
| P0（阻断/必须修复） | 2 | PDF 构建整体失败；`trans_metab` 示例使用了不存在的对象路径 | 已修复 |
| P1（高优先级） | 6 | 错误对象调用、无效参数被静默忽略、`trans_rarefy` 事实矛盾与重复实现、Pipeline 示例不可运行、过期参数 | 已修复 |
| P2（中优先级） | 8 | 图形量纲错误、锚点失效、仓库元数据/部署脚本不一致、依赖文档不完整、版本漂移、硬编码结果等 | 已处理 |
| P3（低优先级/文字） | 若干 | 拼写、单复数、表述和格式问题 | 已处理 |

**最关键的结论（修复前）：**

1. 全书 107 处 `out.width = "…px"` 使 `bookdown::pdf_book` 无法通过编译；已跟踪的 `microeco-tutorial.pdf` 只有 6 页，是构建中断后的残件。
2. `06-Explainable_class.Rmd` 的 `trans_metab` 示例把 `microtable` 当成列表使用（`soil_metab$data_metab$otu_table`），按原样运行会得到 `NULL`。
3. `trans_network` 章节存在 `cal_cor`、`p_thres` 等**当前 API 中不存在、但会被 `...` 静默吞掉**的参数，导致“看起来设置了，实际没生效”。
4. `trans_rarefy` 在 `04-Diversity-based_class.Rmd` 与 `12-mecodev.Rmd` 中被重复介绍，且两个包（`microeco` 与 `mecodev`）都导出同名类；第 12 章先加载 `microeco` 再加载 `mecodev`，实际会屏蔽 microeco 版本。
5. `trans_phylo` 环形图把 0–1 的 `Specificity` 和含负值的模块角色 `z` 当作 0–100 的“Connectivity”来画，量纲不匹配。

---

## 二、P0：发布阻断问题

### P0-1 全书 `out.width = "…px"` 导致 PDF 构建失败，已跟踪 PDF 仅为残件

**位置（首个触发点及全量分布）：**

- [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd#L18) 第一条 `out.width = "800px"`
- [02-Basic_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/02-Basic_class.Rmd#L5) `out.width = "8000px"`
- [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L24)、[05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L323) 同为 `8000px`
- 全书共 **107 处** `out.width="…px"`，分布在 14 个 Rmd 文件中

**证据：**

`microeco-tutorial.log` 明确显示：

```text
! Illegal unit of measure (pt inserted).
l.177 ...s[width=800px]{Images/microeco_framework}
...
Output written on microeco-tutorial.pdf (6 pages).
```

而 [microeco-tutorial.tex](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial.tex#L177) 中对应写法为：

```latex
\begin{center}\includegraphics[width=800px]{Images/microeco_framework} \end{center}
```

`px` 是 CSS 单位，不是 LaTeX 长度单位；因此 `bookdown::pdf_book`（xelatex）在第一章插图处即中断。文件夹中已跟踪的 [microeco-tutorial.pdf](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial.pdf) 只有 6 页、约 25 KB，正是中断后的残件；而 [_output.yml](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/_output.yml#L10) 仍把 `pdf`、`epub` 列为下载格式。

> 注意：这不是单纯把 `8000px` 改成 `800px` 就能解决。**所有 `px` 宽度都会让 PDF 编译失败**；`8000px` 只是额外的 HTML 布局错误。

**建议：**

1. 将所有 `out.width = "…px"` 改为跨格式安全的百分比，例如 `out.width = "80%"`、`"60%"`；百分比在 HTML 中按容器宽度缩放，在 LaTeX 中会被 knitr 转换为行宽比例。
2. 若某些图必须固定物理尺寸，改用 `fig.width` / `fig.height`（英寸），并配合 `out.width = "100%"`。
3. 把 `02-Basic_class.Rmd#L5`、`05-Model-based_class.Rmd#L24`、`#L323` 的 `8000px` 直接改为合理百分比，避免 HTML 中图片被强制拉成 8000 px 宽。
4. 修复后运行完整 `_build.sh`，验收标准：PDF 页数明显大于 6 页、日志中不再出现 `Illegal unit of measure`、参考文献不再成片 undefined（当前 log 中的 citation undefined 是构建中断后的连锁结果，修复后需复核）。
5. 若 PDF 不是必须交付物，建议从 `_output.yml` 移除 `pdf`/`epub` 下载项，并停止跟踪残件 PDF/TeX/log；若保留，则必须纳入 CI 强制构建。

---

### P0-2 `trans_metab` 示例使用了不存在的 `soil_metab$data_metab$otu_table`

**位置：** [06-Explainable_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/06-Explainable_class.Rmd#L600)

```r
target <- rownames(soil_metab$data_metab$otu_table)[1:50]
```

**证据：**

- `microeco` 中的 `soil_metab` 是 `microtable` 对象，不是含 `data_metab` 元素的列表。
- 实测 `is.null(soil_metab$data_metab)` 为 `TRUE`，`rownames(soil_metab$data_metab$otu_table)` 长度为 0，因此 `target` 为 `NULL`。
- 随后 `tmp$cal_pathway_enrich(target_metabs = target, ...)` 无法得到预期的前 50 个代谢物。

**建议：**

改为：

```r
target <- rownames(soil_metab$otu_table)[1:50]
```

或使用 `soil_metab$taxa_names()[1:50]`。同时建议给该 chunk 增加 `eval = TRUE` 的最小可运行验证，避免同类对象路径错误再次进入文档。

---

## 三、P1：高优先级问题

### P1-1 `t2$plot_network()` 调用了错误的对象（trans_env 没有 plot_network）

**位置：** [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L517-L520)

```r
# default parameter represents using igraph plot.igraph function
t2$plot_network()
# use ggraph method...
t2$plot_network(method = "ggraph", node_color = "Phylum")
```

该处 `t2` 是上一节创建的 `trans_env` 对象（[L466](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L466)），而 `plot_network` 是 `trans_network` 类的方法。`trans_env` 没有该方法，按原样运行会报错。

**建议：** 改为 `t1$plot_network()` 和 `t1$plot_network(method = "ggraph", node_color = "Phylum")`。同段后面的 `t1$plot_network(method = "networkD3", ...)` 已经是正确写法，说明这里是复制/改名遗漏。

---

### P1-2 `trans_network` 的 `cal_cor`、`p_thres` 参数不存在且被 `...` 静默忽略

**位置：**

- [06-Explainable_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/06-Explainable_class.Rmd#L446-L447)
- [09-Otherdata.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/09-Otherdata.Rmd#L51)

```r
network <- trans_network$new(dataset = mt, cal_cor = "base", taxa_level = "OTU",
  filter_thres = 0.0001, cor_method = "spearman")
network$cal_network(p_thres = 0.01, COR_cut = 0.7)
```

```r
t1 <- trans_network$new(dataset = mt_fungi, cal_cor = "WGCNA", taxa_level = "OTU",
  filter_thres = 0.000001, cor_method = "spearman")
```

**证据（microeco 2.5.0）：**

- `trans_network$initialize` 的参数为 `dataset, cor_method, use_WGCNA_pearson_spearman, use_NetCoMi_pearson_spearman, ...`，**没有 `cal_cor`**。
- `trans_network$cal_network` 的参数为 `COR_p_thres, COR_p_adjust, COR_return_padjust, COR_weight, COR_cut, ...`，**没有 `p_thres`**。
- 两个函数都带 `...`，因此错误参数不会报错，而是被静默吸收。

**影响：**

- 第 06 章 `cal_cor = "base"` 完全无效；`p_thres = 0.01` 也无效，只是恰好 `COR_p_thres` 默认值也是 0.01，所以结果“看起来正确”。如果读者改成 `p_thres = 0.05`，实际仍按 0.01 计算。
- 第 09 章 `cal_cor = "WGCNA"` 无效；由于没有设置 `use_WGCNA_pearson_spearman = TRUE`，实际使用的是基础 Spearman 相关，而不是 WGCNA 加速版本。大样本时耗时差异会很明显。

**建议：**

- 第 06 章改为 `network$cal_network(COR_p_thres = 0.01, COR_cut = 0.7)`。
- 第 09 章若要 WGCNA，改为 `trans_network$new(..., use_WGCNA_pearson_spearman = TRUE)`，并删除 `cal_cor`；若不需要 WGCNA，直接删除 `cal_cor`，避免误导。
- 在教程的 `trans_network` 小节增加一句提示：该类的 `new` 与 `cal_network` 都带 `...`，参数名写错不会报错；请以 `?trans_network` 的参数列表为准。

---

### P1-3 `trans_rarefy` 关于测序深度的表述自相矛盾

**位置：** [04-Diversity-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/04-Diversity-based_class.Rmd#L535-L540)

原文：

```text
* The sample sums of the example data range from 10364 to 37374, so all the depths used here are available
  for every sample.
* For a sample whose sequencing depth is smaller than the rarefying depth, the sample is removed...
  In this example the numbers of retained samples are 90 at the depths 0-10000, 54 at 15000 and 25 at
  20000, so t1$res_rarefy has 709 rows in total.
```

**证据：**

- 实测 90 个样本的 `colSums(otu_table_16S)` 范围为 10364–37374。
- 深度 ≥15000 的样本为 **54** 个，深度 ≥20000 的样本为 **25** 个，与第二段“54 / 25”一致。
- 因此第一句“所有深度对每个样本都可用”是错误的：15000 和 20000 会分别移除 36 和 65 个样本。
- 实测 `trans_rarefy` 在 `depth = c(0, 10000, 15000, 20000)` 下，各深度保留样本数为 90 / 90 / 54 / 25，合计 259 行，与文档的 709 行（含 0–10000 共 7 个深度）逻辑一致。

**建议：** 将第一句改为“示例数据的最小测序深度为 10364，因此 0–10000 的深度对所有样本可用；15000 和 20000 会移除部分低深度样本”，或直接删除“all the depths ... available for every sample”这一断言。

---

### P1-4 `trans_rarefy` 被 microeco 与 mecodev 重复实现并互相屏蔽

**位置：**

- [04-Diversity-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/04-Diversity-based_class.Rmd#L445-L457)（microeco 版 `trans_rarefy`）
- [12-mecodev.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/12-mecodev.Rmd#L4-L26)（mecodev 版 `trans_rarefy`）

**证据：**

- 当前 `microeco` 2.5.0 已导出 `trans_rarefy`；`mecodev` 0.2.0 也导出同名 `trans_rarefy`。
- [12-mecodev.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/12-mecodev.Rmd#L9-L10) 先 `library(microeco)` 再 `library(mecodev)`，后者会**屏蔽**前者的 `trans_rarefy`。
- 第 04 章只加载/隐式使用 microeco 版本，并注明“checked with microeco v2.4.0”；第 12 章却把同名类归到 mecodev 包。读者无法判断两处是否为同一实现、参数是否一致、应以哪个为准。

**建议（二选一）：**

1. **推荐**：保留第 04 章的 microeco 版为唯一正式文档，将第 12 章的 `trans_rarefy` 小节标注为“legacy / moved to microeco”，并说明迁移时间与差异；删除或折叠重复示例。
2. 若必须保留两处，明确写出 `microeco::trans_rarefy` 与 `mecodev::trans_rarefy`，并说明参数/默认值差异，避免 `library()` 顺序造成的隐式屏蔽。

同时建议统一第 04 章与第 12 章的图（当前分别使用 `tcr_plot_rarefy_*` 与较旧的 `plot_trans_rarefy.png`），避免同一功能出现两套视觉结果。

---

### P1-5 Pipeline 示例包含未定义变量和已弃用 API

**位置：** [15-Pipeline.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/15-Pipeline.Rmd#L66) 与 [15-Pipeline.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/15-Pipeline.Rmd#L183-L187)

```r
test$
  rarefy_samples()$
  cal_abund()$
  save_abund(file.path(test_dir, "taxa_abund"))$
  ...
```

`test_dir` 在全文未定义，读者复制该链式调用会立即报错 `object 'test_dir' not found`。建议在 chunk 开头定义 `test_dir <- "test_output"` 并 `dir.create(test_dir, showWarnings = FALSE)`，或改用 `tempdir()`。

同章末尾仍在使用旧版 trans_func API：

```r
trans_func$
  new(dataset)$
  cal_spe_func(prok_database = "FAPROTAX")$
  cal_spe_func_perc(abundance_weighted = FALSE)$
  plot_spe_func_perc()
```

当前 `trans_func` 的正式方法为 `cal_func()`、`cal_func_FR()`、`plot_func_FR()`；`cal_spe_func` / `cal_spe_func_perc` / `plot_spe_func_perc` 虽然仍以别名形式存在，但属于旧接口。建议改用新 API，或在文中明确标注“deprecated alias”。

另外，`filter_taxa()` 在 Pipeline 中被无参调用；其默认 `freq = 1` 表示“至少在 1 个样本中出现”，基本是空过滤，而不是常见的“去除低丰度/低频特征”。若这里意图是过滤，应显式写出参数；若意图是保留全部特征，建议删除该调用以免读者误解。

---

### P1-6 `boxplot_add` 是过期参数，实际不会添加均值

**位置：** [14-Other_examples.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd#L281)

```r
g1 <- t2$plot_group_distance(boxplot_add = "mean")
```

**证据：**

- 当前 `trans_beta$plot_group_distance` 的正式参数只有 `plot_group_order` 和 `...`；实际控制均值层的是 `add = "mean"`（第 04 章即使用该写法）。
- 实测 `boxplot_add = "mean"` 不会报错，但不会增加均值图层；`add = "mean"` 会增加第 3 个图层。
- 同章 [L132](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd#L132) 注释写的是 `'KW_dunn' for non-parametric test`，实际代码却是 `method = "anova"`，注释与代码不一致。

**建议：** 改为 `add = "mean"`，并修正注释；同时可检查全书是否还有 `boxplot_add` 的残留（当前仅此一处）。

---

## 四、P2：中优先级问题

> 以下 P2 问题已在本次优化中处理；本节保留原始审阅记录，便于追溯。

### P2-1 `trans_phylo` 环形图的量纲与指标语义不匹配

**位置：** [07-1.Niche_visualization.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-1.Niche_visualization.Rmd#L57-L63) 与 [07-1.Niche_visualization.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-1.Niche_visualization.Rmd#L186-L206)

```r
specificity <- 1 - niche$res_niche_breadth[rownames(otu), "Levins_Standardized"]
...
connectivity <- net$res_node_table[rownames(otu), "z"]
```

并把它们分别以 `limits = c(0, 100)` 画成环形条：

```r
pviz$add_ring(col_name = "Specificity", ..., limits = c(0, 100), ...)
pviz$add_ring(col_name = "Connectivity", ..., limits = c(0, 100), ...)
```

**证据（在 `dataset` 上实测）：**

- `Specificity` 实际范围为 **0.51–0.997**（0–1 量纲），不是 0–100。
- `z` 实际范围为 **-1.95–2.88**，362 个节点中有 **177 个为负值**；`z` 是模块内连接度的标准化值（module role），不是通常意义的“Connectivity/degree”。
- 同一网络节点表的 `degree` 范围为 **1–37**，若想表达“连接度”，`degree` 比 `z` 更合适。
- `trans_phylo$add_ring` 的 `limits` 直接传给 `scale_fill_gradient(limits = limits)`；负值会被判为超出范围（显示为 `na_fill`），0–1 的值在 0–100 的色标上几乎都落在最低端。

**建议：**

- `Specificity` 使用 `limits = c(0, 1)`。
- 若保留 `z`，改为合适的对称范围（如 `c(-2.5, 2.5)`），并把环形图标签改为“Module role z”；若想表达网络连接度，改用 `degree` 并按其实际范围设限。
- 对 `NA`/负值做显式处理，避免环层大量灰色或反向条。

---

### P2-2 一处跨章锚点失效

**位置：** [02-Basic_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/02-Basic_class.Rmd#L250)

```text
https://chiliubio.github.io/microeco_tutorial/file2meco-package.html#humann-metagenomic-results
```

**证据：**

- 已生成页面 [file2meco-package.html](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/docs/file2meco-package.html) 中 `## HUMAnN` 的实际锚点是 `id="humann"`，不存在 `humann-metagenomic-results`。
- 其余 14 个跨章锚点和 28 个页面链接均可解析。

**建议：** 改为 `file2meco-package.html#humann`；若希望锚点更语义化，可在 `08-file2meco.Rmd` 的 HUMAnN 标题上显式加 `{#humann-metagenomic-results}`，但需同步重建站点。

---

### P2-3 仓库元数据与“Edit”链接指向 bookdown demo

**位置：**

- [index.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/index.Rmd#L10)：`github-repo: rstudio/bookdown-demo`
- [_output.yml](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/_output.yml#L9)：`edit: https://github.com/rstudio/bookdown-demo/edit/master/%s`

**影响：** GitBook 页面右上角的“Edit”会跳到 bookdown 官方 demo 仓库，而不是本教程仓库，读者无法直接提交修改。

**建议：** 改为 `ChiLiubio/microeco_tutorial`，并确认默认分支名（`master` 或 `main`）与链接一致。

---

### P2-4 构建/部署脚本与 `output_dir: "docs"` 不一致

**位置：**

- [_bookdown.yml](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/_bookdown.yml#L6)：`output_dir: "docs"`
- [_build.sh](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/_build.sh#L5-L7)：构建 gitbook/epub/pdf
- [_deploy.sh](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/_deploy.sh#L11-L13)：`git clone ... gh-pages` 后 `cp -r ../_book/*`
- [Dockerfile](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/Dockerfile#L7)：`mv _book /public`

**影响：** 当前实际输出目录是 `docs/`，而部署脚本仍假设 `_book/`；若直接运行旧脚本，会复制不到文件或部署旧内容。`.travis.yml` 还固定了很旧的 `pandoc_version: 2.9.2.1`，与当前 bookdown/knitr 生态不匹配。

**建议：** 统一为 `docs/`，或删除已废弃的 Travis/Docker 脚本；若继续使用 GitHub Actions/Vercel，请把构建产物路径与部署步骤对齐，并在 CI 中执行一次完整 `bookdown::render_book`。

---

### P2-5 依赖清单不完整，部分包只出现在正文/代码中

**位置：** [prerequisite_packages.tsv](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/prerequisite_packages.tsv) 与 [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd#L102-L176)

**证据：**

- 多个隐藏 chunk 使用 `pander::pander()`（02、04、05、06 章），但 `pander` 原先未出现在 `prerequisite_packages.tsv` 或 intro 的 CRAN 安装列表中；全新环境缺少 `pander` 时，构建会在隐藏 chunk 处失败。本次已补充到清单。
- [07-1.Niche_visualization.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-1.Niche_visualization.Rmd#L13-L16) 使用 `ggtreeExtra`，intro 只列了 `ggtree`。
- `circlize`（05、15 章）和 `reshape2`（07-2、14 章）也只在行内注释或代码中出现，未进入统一依赖清单。
- 原文件名 `prerequite_packages.tsv` 拼写有误，本次已重命名为 `prerequisite_packages.tsv`；该文件只覆盖部分可选包，容易被误认为完整清单。

**建议：**

- 将 `pander`、`ggtreeExtra`、`circlize`、`reshape2` 等加入统一依赖清单，或在对应 chunk 中用 `requireNamespace()` 做友好提示。
- 文件名已改为 `prerequisite_packages.tsv`；建议在 README 中说明“该表是可选包说明，不是完整依赖”。
- 考虑在 `index.Rmd` 增加一个 `sessionInfo()`/版本矩阵，方便复现。

---

### P2-6 版本标识漂移

**位置：**

- [index.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/index.Rmd#L2)：`Tutorial for R microeco package (v2.4.0)`
- [04-Diversity-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/04-Diversity-based_class.Rmd#L457)：`checked with microeco v2.4.0`
- [07-2.Multiomics_MST.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd#L16)：`checked with microeco 2.4.0 and mixOmics 6.36.0`

**现状：** 当前环境安装的 microeco 为 **2.5.0**。如果教程已经适配 2.5.0，标题和“checked with”应同步更新；如果仍以 2.4.0 为基线，应在 README 中明确“教程固定对应 2.4.0，2.5.0 可能有 API 差异”。

**建议：** 选定一个目标版本，统一标题、各章版本说明和依赖安装命令；对于 2.5.0 新增/变更的 API，增加迁移提示。

---

### P2-7 07-2 章节包含较多硬编码结果与时间估计

**位置：** [07-2.Multiomics_MST.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd#L168-L176)、[L193-L211](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd#L193-L211)、[L233-L239](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd#L233-L239)、[L414-L427](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd#L414-L427)

文档中写死了 BER（0.533/0.400/0.333）、AUC 表、`best_keepX`、特征数（40 vs 25）以及“约 20 s / 约 10 s”等结果。这些数值会随 `mixOmics` 版本、BLAS、随机种子、CPU 和样本划分变化，读者按文档运行时很可能对不上，造成“是不是我跑错了”的困惑。

**建议：**

- 在“Typical output”前加一句“以下为特定版本/环境下的示例输出，数值会随版本与随机种子变化”。
- 将时间估计改为定性描述（“在普通笔记本上通常为几十秒量级”），或删除具体秒数。
- 对必须稳定的结果（如 `get_stability` 的特征数）标明 `seed`、`folds`、`nrepeat` 和 `mixOmics` 版本。

---

### P2-8 已跟踪的构建缓存/产物过多，PDF 残件影响发布质量

**位置：**

- [microeco-tutorial_files/](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial_files)（86 个由 bookdown 生成的图形缓存文件）
- [microeco-tutorial.log](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial.log)
- [microeco-tutorial.tex](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial.tex)
- [microeco-tutorial.pdf](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/microeco-tutorial.pdf)（6 页残件）
- [.gitignore](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/.gitignore) 只忽略了 `_bookdown_files`，没有忽略 `microeco-tutorial_files`、`*.log`、`*.tex`、`*.pdf`

**影响：** 构建缓存和残件会随仓库长期存在，容易与最新源码不一致；PDF 残件还会被用户当作正式电子书下载。

**建议：** 把 `microeco-tutorial_files/`、`*.log`、`*.tex` 加入 `.gitignore` 并从索引移除；PDF 要么在 CI 中成功生成后作为 release 资产，要么不要跟踪。`docs/` 作为 GitHub Pages 输出可以继续跟踪，但建议每次发布统一重建，避免部分页面时间戳不一致（当前 `docs/intro.html` 与多数页面的日期不同）。

---

## 五、P3：低优先级与文字问题

> 以下 P3 问题已在本次优化中修复；本节保留原始记录，便于追溯。

### 5.1 内容/表述一致性问题

| 位置 | 问题 | 建议 |
|---|---|---|
| [03-Composition-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/03-Composition-based_class.Rmd#L369) | Key points 写“ratio parameter in trans_abund$new”，实际 ratio 是 `trans_venn$new` 的参数 | 改为 `trans_venn$new` |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L43-L44) | 正文说“we show 20 taxa”，代码是 `use_number = 1:30` | 统一为 20 或 30 |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L780-L788) | `cal_process(..., group = "Group")` 的结果紧接着被第二次 `cal_process(...)` 覆盖 | 若要展示分组结果，删除第二次调用或先保存到变量 |
| [12-mecodev.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/12-mecodev.Rmd#L60-L62) | 注释说“there are only 22 taxa ... we use 0”，代码是 `filter_thres = 0.005` | 修正注释或代码 |
| [14-Other_examples.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd#L132) | 注释说 `'KW_dunn'`，代码是 `method = "anova"` | 统一方法 |
| [14-Other_examples.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd#L164-L172) | `x_lim <- range(tmp[, 1]) * 1.4` 在取值全为负时会截断上界 | 改用 `range * c(1.4, 1.4)` 之外的对称扩展，或按 `c(min*1.4, max*1.4)` 显式检查正负 |
| [08-file2meco.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/08-file2meco.Rmd#L144-L149) | MetaPhlAn 小节没有自己的示例，只让读者“See the following example of Kraken2 part” | 把 `mpa2meco` 示例移到 MetaPhlAn 小节，或在 Kraken2 小节加交叉引用 |
| [README.md](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/README.md#L11) | 引用写 Nature Protocols (2025)，`packages.bib` 中 `Liu_workflow_2026` 的 `year = {2026}` | 统一在线年份/卷期年份，或在 README 写“2025 online, 2026 issue” |

### 5.2 拼写与格式问题（建议统一做一次 spell-check）

| 位置 | 原文 | 建议 |
|---|---|---|
| [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd#L90) | `donot` | `do not` |
| [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd#L187) | `the the` | 删除一个 `the` |
| [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd#L248) | `Rstudio` | `RStudio` |
| [02-Basic_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/02-Basic_class.Rmd#L43) | `Miseq` | `MiSeq` |
| [02-Basic_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/02-Basic_class.Rmd#L361) | `donnot` | `do not` |
| [03-Composition-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/03-Composition-based_class.Rmd#L370) | `ploting` | `plotting` |
| [04-Diversity-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/04-Diversity-based_class.Rmd#L250) | `ploting` | `plotting` |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L100) | `choosed` | `chosen` |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L883) | `silit` | `split` |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L933) | `accross` | `across` |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd#L999) | `donot` | `do not` |
| [06-Explainable_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/06-Explainable_class.Rmd#L374) | `the the funtional` | `the functional` |
| [06-Explainable_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/06-Explainable_class.Rmd#L432) | `the the result` | `the result` |
| [08-file2meco.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/08-file2meco.Rmd#L8) | `seperated`（两处） | `separated` |
| [08-file2meco.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/08-file2meco.Rmd#L20) | `donot` | `do not` |
| [08-file2meco.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/08-file2meco.Rmd#L174) | `donot` | `do not` |
| [09-Otherdata.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/09-Otherdata.Rmd#L92) | `donot` | `do not` |
| [11-meconetcomp.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/11-meconetcomp.Rmd#L312) | `swith` | `switch` |
| [13-mecoturn.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/13-mecoturn.Rmd#L182) | `TURE` | `TRUE` |
| [14-Other_examples.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd#L11) | `Dr.Jarrod` | `Dr. Jarrod` |

---

## 六、逐章审阅摘要

| 章节 | 主要发现 | 最高级别 |
|---|---|---|
| [index.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/index.Rmd) | 标题版本 v2.4.0 与当前 2.5.0 漂移；`github-repo` 指向 bookdown demo | P2 |
| [01-intro.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/01-intro.Rmd) | 首个 `out.width="800px"` 触发 PDF 编译失败；依赖清单遗漏 `pander` 等；拼写问题 | P0 |
| [02-Basic_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/02-Basic_class.Rmd) | `8000px` 宽度；HUMAnN 跨章锚点失效；`donnot` | P1/P2 |
| [03-Composition-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/03-Composition-based_class.Rmd) | Key points 把 `ratio` 参数归到 `trans_abund`；`ploting` | P3 |
| [04-Diversity-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/04-Diversity-based_class.Rmd) | `trans_rarefy` 深度表述自相矛盾；与第 12 章重复；px 宽度 | P1 |
| [05-Model-based_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/05-Model-based_class.Rmd) | `t2$plot_network()` 调错对象；`8000px`；20 vs 30；`cal_process` 覆盖；拼写 | P1 |
| [06-Explainable_class.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/06-Explainable_class.Rmd) | `soil_metab$data_metab` 不存在；`cal_cor`/`p_thres` 无效；`the the`/`funtional` | P0/P1 |
| [07-1.Niche_visualization.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-1.Niche_visualization.Rmd) | `Specificity`/`z` 环层量纲与语义不匹配；`si` 未使用 | P2 |
| [07-2.Multiomics_MST.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/07-2.Multiomics_MST.Rmd) | 方法名与 2.5.0 全部对得上；硬编码 BER/AUC/耗时；`reshape2` 未列入依赖 | P2 |
| [08-file2meco.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/08-file2meco.Rmd) | MetaPhlAn 小节无独立示例；`seperated`/`donot` | P3 |
| [09-Otherdata.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/09-Otherdata.Rmd) | `cal_cor="WGCNA"` 被静默忽略，实际未启用 WGCNA | P1 |
| [10-Notes.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/10-Notes.Rmd) | 示例直接修改全局 `dataset`；`paletteer` 及其调色板包未在统一依赖中 | P3 |
| [11-meconetcomp.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/11-meconetcomp.Rmd) | `pheatmap + ggsave` 实测可用，无问题；`swith`、大小写 | P3 |
| [12-mecodev.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/12-mecodev.Rmd) | `trans_rarefy` 重复/包屏蔽；`doMC` 的 Windows 说明错误；`filter_thres` 注释与代码不一致 | P1/P2 |
| [13-mecoturn.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/13-mecoturn.Rmd) | `TURE` 拼写；展示用 chunk 与隐藏执行 chunk 重复 | P3 |
| [14-Other_examples.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/14-Other_examples.Rmd) | `boxplot_add` 过期；注释与代码方法不一致；`x_lim` 负值截断风险 | P1/P2 |
| [15-Pipeline.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/15-Pipeline.Rmd) | `test_dir` 未定义；旧版 trans_func API；`filter_taxa()` 空过滤易误解 | P1 |
| [16-references.Rmd](file:///E:/3_R_packages/R_package_make/microeco_tutorial/microeco_tutorial/16-references.Rmd) | 仅 HTML 条件输出，PDF 由 bookdown 处理，无问题 | — |

---

## 七、改造优化路线图

### 阶段一：发布前必须完成（P0，已完成）

1. 全量替换 107 处 `out.width="…px"` 为百分比或 `fig.width`/`fig.height`；优先修复 `01-intro`、`02-Basic`、`05-Model` 中的 `800px`/`8000px`。
2. 修复 `06-Explainable_class.Rmd#L600` 的 `soil_metab$data_metab$otu_table`。
3. 重新运行 `_build.sh`，确认 PDF 大于 6 页、无 `Illegal unit of measure`、无成片 citation undefined；根据结果决定保留或移除 `download: ["pdf","epub"]`。
4. 删除或重新生成已跟踪的残件 `microeco-tutorial.pdf`，并考虑停止跟踪 `.log`/`.tex`。

### 阶段二：正确性与一致性问题（P1，已完成）

1. `05-Model-based_class.Rmd`：`t2$plot_network()` → `t1$plot_network()`。
2. `06`/`09`：修正 `trans_network` 的 `cal_cor`、`p_thres`；WGCNA 场景显式设置 `use_WGCNA_pearson_spearman = TRUE`。
3. `04`：修正 `trans_rarefy` 深度表述；与 `12-mecodev` 统一实现与文档归属，消除同名类屏蔽。
4. `15`：定义 `test_dir`；更新 trans_func 旧 API；澄清 `filter_taxa()` 默认行为。
5. `14`：`boxplot_add = "mean"` → `add = "mean"`；修正 `KW_dunn`/`anova` 注释。

### 阶段三：结构与维护性优化（P2，已完成）

1. 修正 `trans_phylo` 环层量纲（Specificity 0–1；Connectivity 用 degree 或合适的 z 范围）。
2. 修正 HUMAnN 锚点；修正 `github-repo`/Edit 链接。
3. 统一构建/部署脚本到 `docs/`；淘汰旧 Travis/Docker 或迁移到 GitHub Actions。
4. 补齐 `pander`、`ggtreeExtra`、`circlize`、`reshape2` 等依赖说明；将 `prerequite_packages.tsv` 重命名为 `prerequisite_packages.tsv`（已完成）。
5. 统一版本标识（2.4.0 vs 2.5.0）和 README 引用年份。
6. 给 07-2 的硬编码结果加“示例输出、随版本/种子变化”说明。
7. 清理 `microeco-tutorial_files/` 等构建缓存。

### 阶段四：文字与体验打磨（P3，已完成）

1. 统一拼写（见 5.2 表），建议用一次 `hunspell`/拼写检查。
2. 统一 20/30、`KW_dunn`/`anova` 等数字与方法表述。
3. 将 MetaPhlAn 示例移到对应小节，或在 Kraken2 小节增加更明确的交叉引用。
4. 对长章节增加“本章要点 / 前置条件 / 预计运行时间”提示，提升可读性。

---

## 八、审阅方法与验证记录

本次审阅采用静态阅读 + 针对性运行验证，未做全量渲染（全量 bookdown 渲染耗时较长，且当前 PDF 构建已在第一章中断）。

已执行的关键检查：

1. **逐章阅读**：16 个 Rmd、`index.Rmd`、`_bookdown.yml`、`_output.yml`、`_build.sh`、`_deploy.sh`、`Dockerfile`、`.travis.yml`、`README.md`、`prerequisite_packages.tsv`、`book.bib`、`packages.bib`。
2. **API 核对**：使用本机 `R 4.5.2` + `microeco 2.5.0`，检查 `microtable`、`trans_network`、`trans_diff`、`trans_alpha`、`trans_env`、`trans_metab`、`trans_multiomics`、`trans_mst`、`trans_phylo`、`trans_rarefy` 的方法与参数。
3. **数据/统计验证**：
   - `env_data_16S` 为 200 × 11，`sample_info_16S` 为 90 × 4；
   - `colSums(otu_table_16S)` 范围 10364–37374；≥15000 有 54 个样本，≥20000 有 25 个；
   - `soil_metab` 为 `microtable`（160 × 60），`soil_metab$data_metab` 为 `NULL`；
   - `Specificity` 实际范围 0.51–0.997；网络 `z` 范围 -1.95–2.88，362 个节点中 177 个为负；`degree` 范围 1–37；
   - `boxplot_add="mean"` 不增加均值层，`add="mean"` 会增加第 3 层。
4. **链接/资源审计**：
   - 108 个 `include_graphics()` 引用全部存在；`Images/` 中仅 `trans_env_corr_pheatmap.png` 未被引用；
   - 28 个跨章页面链接均存在；15 个锚点中 1 个失效（HUMAnN）；
   - `microeco-tutorial.log` 显示 PDF 在 `width=800px` 处中断，输出仅 6 页。
5. **构建产物检查**：`microeco-tutorial.pdf` 25 KB / 6 页；`microeco-tutorial.tex` 628 KB；`microeco-tutorial_files/` 86 个跟踪文件。

**已确认无需修改的检查项（避免误报）：**

- `trans_env$plot_scatterfit(x = "pH", y = <distance matrix>, x_axis_title = "Euclidean distance of pH")` 是合理的：当 x 为向量、y 为矩阵时，函数内部会对 x 计算欧氏距离，标签没有写反。
- `trans_niche$res_niche_breadth[rownames(otu), "Levins_Standardized"]` 可以正常工作：该 data.frame 的行名被设为 OTU 名称（实测行名为 OTU_32、OTU_50 等），不是默认 1:n。
- `pheatmap::pheatmap()` 的输出可以直接传给 `ggplot2::ggsave()`（本机实测成功），不构成错误。
- `trans_network$new(dataset = NULL); cal_network(network_method = NULL)` 是受支持的“自定义网络”入口，会提示手动赋值 `res_network`，不是 bug。
- `trans_multiomics`/`trans_mst` 章节使用的方法名在当前 `microeco` 中全部存在；`soil_microb` 1245×90、`soil_metab` 160×60 与文中描述一致。
- `trans_diff` 的 `alpha` 参数存在（默认 0.05），07-1 中 `alpha = 1` 不是无效参数。

---

## 九、本次修复记录（P0–P3）

### 9.1 修复清单

| ID | 修复内容 | 涉及文件 |
|---|---|---|
| P0-1 | 107 处 `out.width = "…px"` 改为百分比；`8000px` 统一改为 `80%`，`1000px` 改为 `100%` | 01-intro、02-Basic、03-Composition、04-Diversity、05-Model、06-Explainable、07-1、07-2、09-Otherdata、10-Notes、11-meconetcomp、12-mecodev、13-mecoturn、14-Other_examples |
| P0-2 | `target <- rownames(soil_metab$data_metab$otu_table)[1:50]` → `rownames(soil_metab$otu_table)[1:50]` | 06-Explainable |
| P1-1 | `t2$plot_network()` → `t1$plot_network()`（两处） | 05-Model |
| P1-2 | 移除不存在的 `cal_cor`；`p_thres` → `COR_p_thres`；09 章改为 `use_WGCNA_pearson_spearman = TRUE` | 06-Explainable、09-Otherdata |
| P1-3 | 修正 trans_rarefy 深度表述，明确 15000/20000 会移除部分样本 | 04-Diversity |
| P1-4 | 增加 microeco/mecodev 同名类屏蔽说明；12 章改用 `mecodev::trans_rarefy` | 04-Diversity、12-mecodev |
| P1-5 | 定义 `test_dir` 并创建目录；`filter_taxa()` 改为显式阈值；trans_func 旧 API 改为 `cal_func`/`cal_func_FR`/`plot_func_FR` | 15-Pipeline |
| P1-6 | `boxplot_add = "mean"` → `add = "mean"`；修正 `KW_dunn`/`anova` 注释 | 14-Other_examples |

### 9.2 验证结果

- `out.width`：全书 Rmd 中已无 `out.width = "…px"`；107 处均为百分比（含 100%）。
- `trans_metab`：`rownames(soil_metab$otu_table)[1:50]` 长度为 50。
- `trans_network`：`microeco 2.5.0` 的 `initialize` 含 `use_WGCNA_pearson_spearman`；`cal_network` 含 `COR_p_thres`，不含 `p_thres`。
- `mecodev`：导出 `trans_rarefy`，`mecodev::trans_rarefy$new()` 可用。
- `trans_func`：`cal_func`、`cal_func_FR`、`plot_func_FR` 均存在；`plot_func_FR()` 的参数均有默认值。
- `trans_alpha$plot_alpha`：含 `add` 参数，不含 `boxplot_add`。
- P2/P3：全书目标拼写问题已清理；HUMAnN 锚点改为 `#humann`；`github-repo`/Edit 链接指向本仓库；`_deploy.sh`/`Dockerfile` 改为 `docs/`；`prerequisite_packages.tsv` 为 25 行 × 3 列；07-1 的 `Specificity` 使用 0–1、`Connectivity` 改用 `degree`，两张示例图已重新生成。
- 构建产物：`microeco-tutorial_files/`、`.log`、`.tex`、`.pdf` 已从 Git 索引移除（本地文件保留），并加入 `.gitignore`；`_output.yml` 不再声明 pdf/epub 下载。
- `git diff --check` 无空白错误。
- 未执行全量 PDF/HTML 渲染：当前 Rscript 环境缺少 Pandoc（`pandoc version 1.12.3 or higher is required`）。完整构建请在具备 Pandoc/LaTeX 的 CI 或本地运行 `_build.sh`；`docs/` 仍是旧输出，发布前需重新构建。

### 9.3 修改范围

本次修改了 15 个 Rmd、`index.Rmd`、`_output.yml`、`_deploy.sh`、`Dockerfile`、`.travis.yml`、`.gitignore`、`README.md`、依赖清单以及 07-1 的两张示例图；未重建 `docs/`，也未改动 `Files/`、`_bookdown.yml` 等输入/配置。

### 9.4 P2/P3 处理记录

- **P2-1 07-1 环层量纲**：`Specificity` 改为 `limits = c(0, 1)`；`Connectivity` 从模块角色 `z` 改为 `degree` 并移除 0–100 限制；删除未使用的 `si`、`centrality`；重新生成 `Images/Phylotree_addring.png` 与 `Phylotree_addringbatch.png`。
- **P2-2 锚点**：`02-Basic_class.Rmd` 的 HUMAnN 链接改为 `#humann`。
- **P2-3 仓库元数据**：`github-repo` 与 `_output.yml` 的 edit URL 改为 `ChiLiubio/microeco_tutorial`。
- **P2-4 构建/部署**：`_deploy.sh` 与 `Dockerfile` 的输出目录改为 `docs/`；`.travis.yml` 的 Pandoc 版本更新为 3.1.11。
- **P2-5 依赖文档**：`prerequite_packages.tsv` 重命名为 `prerequisite_packages.tsv`，补充 `pander`、`ggtreeExtra`、`circlize`、`reshape2`、`mixOmics`、`multimedia`、`lmerTest`、`glmmTMB`。
- **P2-6 版本漂移**：在 `index.Rmd` 与 `README.md` 说明教程以 microeco v2.4.0 为基线、与 v2.5.0 大体兼容；未强行将版本号改为 2.5.0。
- **P2-7 07-2 硬编码结果**：增加“示例输出、随版本/种子变化”的说明；将两处具体耗时改为定性描述。
- **P2-8 构建产物**：从 Git 索引移除 `microeco-tutorial_files/`、`.log`、`.tex`、`.pdf`，更新 `.gitignore`，并移除 `_output.yml` 的 pdf/epub 下载声明。
- **P3 文字与一致性**：修复 `donot`/`donnot`/`seperated`/`ploting`/`silit`/`TURE`/`wheter`/`crutial`/`contruct` 等拼写；统一 `RStudio`、`MiSeq`；修正 05 章 20/30、`cal_process` 覆盖、12 章 `filter_thres` 注释、14 章 `x_lim` 负值扩展、08 章 MetaPhlAn 交叉引用、README 引用年份；将 `doMC` 的 Windows 说明改为“不支持 Windows，请使用 doParallel 或 Unix 环境”。

---

## 十、结论

教程的内容覆盖和章节设计已经比较成熟，新增章节与包 API 的匹配度总体较高；修复前最主要的风险不是“讲得不全”，而是 **PDF 构建链路整体失效** 以及 **少量代码示例的静默错误**。本次已完成 P0–P3 优化，包括构建链路、示例正确性、图形量纲、仓库元数据、依赖说明和文字一致性。

发布前仍需在具备 Pandoc/LaTeX 的环境重新构建 `docs/` 与 PDF，确认 HTML/PDF 输出与修正后的源码一致。
