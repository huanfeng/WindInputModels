# 清风输入法模型

[清风输入法](https://github.com/huanfeng/WindInput)离线训练的模型。模型文件以 **Release 附件**分发，
本仓只放说明；联想小模型的训练与导出脚本在主仓 `scripts/lm/nn/`。

清风的构建脚本按代码仓里钉死的「下载地址 + sha256」取用某个 Release 的附件，校验不过就中止构建；
本仓新发 Release 不会影响已有版本的构建。

## Release 命名

`<模型>-<日期>`，如 `assoc-nn-2026.12.26`。同一天重发时追加序号：`assoc-nn-2026.12.26.1`。
每个 Release 附带 `SHA256SUMS`。已发布的附件不替换：要换模型就发新的 Release。

## 模型

| 模型 | 用途 | 文件 | 许可 |
|---|---|---|---|
| `assoc-nn` | 智能联想重排：按光标前文给联想候选重新打分 | `assoc_nn.bin` | GPL-3.0（见下） |
| `handwriting` | 安卓版手写识别：认单个字 | `handwriting.bin` | 免费使用、须署名，**商用须另行申请授权**（见下） |

### assoc-nn

单文件，含三部分：模型权重（词级 Transformer，int8）、词表、切词词典。格式见主仓
`wind_input/crates/wind-assoc/src/nn.rs`，设计与评测见主仓 `docs/design/association.md` §4.4。

- **切词词典**取自 [rime-ice](https://github.com/iDvel/rime-ice)（雾凇拼音）`cn_dicts/base.dict.yaml` 与
  `8105.dict.yaml` 的纯汉字词及词频，上游许可 GPL-3.0。
- **模型权重与词表**由清风项目用公开数据集训练（来源见主仓 `NOTICE.md`），训练语料不进产物。

因含 GPL-3.0 数据，`assoc_nn.bin` 整体按 [GPL-3.0](LICENSES/GPL-3.0.txt) 分发。

### handwriting

单文件：Transformer 权重（int8）与字表，约 7300 个汉字、字母、数字、标点。

- 用中国科学院自动化研究所的手写数据库 **CASIA-OLHWDB 1.0–1.2** 训练，数据本身不在产物里。
- 可免费使用、转发，须注明模型与数据库出处；**任何商用须先向中国科学院自动化研究所
  [申请授权](https://nlpr.ia.ac.cn/databases/handwriting/Application_form.html)**。不适用 GPL-3.0，
  全文见 [LICENSES/handwriting.txt](LICENSES/handwriting.txt)。
- 引用：C.-L. Liu, F. Yin, D.-H. Wang, Q.-F. Wang, "CASIA online and offline Chinese handwriting
  databases," ICDAR 2011, pp. 37–41.
