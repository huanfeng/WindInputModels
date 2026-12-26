# 清风输入法模型

[清风输入法](https://github.com/huanfeng/WindInput)离线训练的模型。模型文件以 **Release 附件**分发，
本仓只放说明；训练与导出脚本在主仓（如联想小模型见主仓 `scripts/lm/nn/`）。

清风的构建脚本按主仓里钉死的「下载地址 + sha256」取用某个 Release 的附件，校验不过就中止构建；
本仓新发 Release 不会影响已有版本的构建。

## Release 命名

`<模型>-<日期>`，如 `assoc-nn-2026.12.26`。同一天重发时追加序号：`assoc-nn-2026.12.26.1`。
每个 Release 附带 `SHA256SUMS`。已发布的附件不替换：要换模型就发新的 Release。

## 模型

| 模型 | 用途 | 文件 | 许可 |
|---|---|---|---|
| `assoc-nn` | 智能联想重排：按光标前文给联想候选重新打分 | `assoc_nn.bin` | GPL-3.0（见下） |

### assoc-nn

单文件，含三部分：模型权重（词级 Transformer，int8）、词表、切词词典。格式见主仓
`wind_input/crates/wind-assoc/src/nn.rs`，设计与评测见主仓 `docs/design/association.md` §4.4。

- **切词词典**取自 [rime-ice](https://github.com/iDvel/rime-ice)（雾凇拼音）`cn_dicts/base.dict.yaml` 与
  `8105.dict.yaml` 的纯汉字词及词频，上游许可 GPL-3.0。
- **模型权重与词表**由清风项目用公开数据集训练（来源见主仓 `NOTICE.md`），训练语料不进产物。

因含 GPL-3.0 数据，`assoc_nn.bin` 整体按 [GPL-3.0](LICENSES/GPL-3.0.txt) 分发。
