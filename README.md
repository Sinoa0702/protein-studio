# Protein Studio

**Load a reference and candidates → Inspect them in 3D → Compare candidates in a batch**

Protein Studio is a Windows desktop app for viewing protein structures and comparing candidate interfaces against a reference with V4 BinderBench. Analysis runs locally on the structures you provide.

[Download Windows ZIP (v0.2.12)](https://github.com/Sinoa0702/protein-studio/releases/download/v0.2.12/Protein_Studio_v0.2.12_Windows.1.zip)

**First-time setup / 初回セットアップ / 첫 실행 준비:** Python 3.12 (Tcl/Tk) + `requirements-v4.txt`.

**Windows v0.2.12 사용자 설명서 / User guides:** [한국어 (PDF)](./Protein_Studio_Windows_Guide_KO.pdf) · [日本語](./USER_GUIDE_JA.md) · [English](./USER_GUIDE_EN.md)

[View the D1–D3 synthetic example CSV (no installation needed)](./docs/assets/D1-D3_selected_columns.csv)

**Reading the CSV:** Total (PS) is a comparison score, not a probability. It can exceed 100; if a required input is missing, the CSV leaves the total blank rather than writing zero.

![Protein Studio showing the 3D viewer, candidate comparison table, and V4 score details. Sequence text is obscured.](./protein-studio-demo.png)

*Example of a computational structure comparison in Protein Studio. Sequence text is obscured; the scores do not demonstrate experimental binding.*

上の画面例を見て「候補を絞るのに、この項目も欲しい」と思ったら、[GitHub Issues](https://github.com/Sinoa0702/protein-studio/issues)で教えてください。

**English:** Have feedback, found a bug, or want to suggest a feature? Please let me know on [GitHub Issues](https://github.com/Sinoa0702/protein-studio/issues).

**한국어:** 사용 후기, 오류 제보, 추가로 원하는 기능이 있다면 [GitHub Issues](https://github.com/Sinoa0702/protein-studio/issues)에 남겨주세요.

- **日本語:** Issues は公開です。不具合の報告には、バージョン、最後に成功した操作、期待した結果と実際の結果をお書きください。付属の合成サンプルを使うか、文章だけでお知らせください。未公開の研究データ、配列、画面は添付しないでください。
- **English:** Issues are public. For bug reports, include the version, the last step that worked, and what you expected versus what happened. Use the bundled synthetic demo or describe the issue in text. Do not attach unpublished research data, sequences, or screenshots.
- **한국어:** Issues는 공개됩니다. 오류를 제보할 때는 버전, 마지막으로 성공한 단계, 기대한 결과와 실제 결과를 적어 주세요. 동봉된 합성 예제로 재현하거나 글로 설명하고, 미공개 연구 데이터·서열·화면은 첨부하지 말아 주세요.

## Quick start: Windows v0.2.12

1. Get the Windows ZIP from [Releases](../../releases), then extract the whole archive to a new folder.
2. Follow the online setup guide in [English](./USER_GUIDE_EN.md#setup), [日本語](./USER_GUIDE_JA.md#setup) or [한국어 (PDF, 4쪽)](./Protein_Studio_Windows_Guide_KO.pdf) to set up Python 3.12 with Tcl/Tk and install the packages in `requirements-v4.txt`. Each guide covers setup with or without the `py` command.
3. Open `Launch_Protein_Studio.cmd`. Load `examples/synthetic_demo/reference/reference.pdb` with **Open Reference…** and load the D1–D3 candidates with **Import Candidate Folder…**. Confirm the PDB, confidence JSON and ProteinMPNN matches before applying them.
4. Inspect the structures in 3D, then select the binder and target chains. In the synthetic demo the reference is A/C and the candidates are A/B. Run **Compare batch**, then **Export CSV…**. To see all scores for this demo, enable the candidate B-factor/pLDDT option. For your own inputs, enable it only if those B-factors contain predicted pLDDT.

The example coordinates, sequences and auxiliary scores are synthetic, not biological results. SoluProt requires a separate optional setup; the viewer and V4 do not require it. Models and external prediction binaries are not bundled.

## How scoring works in v0.2.12

The app evaluates existing complex PDBs. It reads prediction confidence and ProteinMPNN scores when supplied; it does not generate those predictions. For each candidate, ensure that the confidence JSON matches the PDB and that its PAE matrix follows the binder-then-target order. The ProteinMPNN input is the negative log-likelihood (NLL) for the designed positions, not global NLL.

### Total (PS): the desktop weighted score

| Component | Default weight | How it is scored |
| --- | ---: | --- |
| Contacts + salt bonus | 40% | 100 × candidate interface raw score / reference interface raw score |
| Contact PAE | 25% | Lower predicted alignment error at interface contacts gives a higher V4 component score |
| ipTM | 20% | Inter-chain placement confidence, scaled from 0–1 to 0–100 |
| Interface pLDDT | 10% | Mean predicted confidence at the interface, on the 0–100 scale |
| ProteinMPNN | 5% | Lower designed-position NLL gives a higher V4 component score |

The interface raw score is the number of unique binder–target residue pairs with an accepted atom pair within **5 Å**, plus **0.5** per qualifying inter-chain salt-bridge residue pair. The salt-bridge rule uses selected Lys/Arg nitrogen and Asp/Glu oxygen atoms within **4 Å**. The contact ratio is uncapped: 120% at a 40% weight contributes 48 points, so the total can exceed 100.

The weights are configurable and must sum to 100%. The total is the sum of the weighted component scores. Missing positive-weight inputs leave **Total (PS)** incomplete; a zero-weight component can be omitted.

### Interface diagnostics and Legacy Full V4

- **Reference interface retention** is the share of unique contacting target residues in the reference that still contact the candidate binder after target mapping. The percentage is withheld if the reference interface cannot be fully verified.
- **Target buried SASA** is the difference between target-only SASA and target SASA with the binder present, calculated from the same coordinates. Retention and SASA are shown separately and do not add points in this build.
- **Legacy Full V4** is a separate result from the bundled V4 engine. It requires all five components and valid contact normalization across multiple candidates. Compare that score within the same batch, since the normalization depends on the candidates in it.

The CSV records raw metrics, weights, component contributions and missing inputs. These scores describe structural models; they do not establish experimental binding or affinity.

## 日本語概要

Protein Studioは、参照構造と候補構造を読み込み、3D表示とV4による一括比較を同じ画面で行えるWindows向けアプリです。独自の加重スコア（Total (PS)）と従来のLegacy Full V4は別々に表示されます。同梱の合成サンプルで操作を試し、比較結果をCSVに出力できます。
