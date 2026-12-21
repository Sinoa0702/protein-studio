# Protein Studio v0.2.12｜Windows ユーザーガイド

[English](USER_GUIDE_EN.md) · [Windows 版のダウンロード](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12) · [公開 README](https://github.com/Sinoa0702/protein-studio)

参照複合体を 1 つ開き、複数の候補を 3D で見比べてから、V4 BinderBench の結果を CSV に保存します。まずは同梱の合成データ D1〜D3 で、ファイルの対応付けから結果の読み方までを確認しましょう。

**接触数と面積を見たい場合は、複合体の PDB ファイルだけで始められます。** 既定の重みで総合点を出すには、候補の予測信頼度と ProteinMPNN の値も必要です。計算はローカルで行われます。ビューアと V4 比較には SoluProt、WSL、追加の予測モデルは不要です。

[セットアップ](#setup) · [D1〜D3 で試す](#demo) · [CSV の見方](#csv) · [採点の仕組み](#scores) · [自分の PDB を使う](#inputs) · [トラブル対処](#help) · [検証範囲](#checks)

<a name="setup"></a>

## 1. Windows で準備する

### エクスプローラーとインストーラーで行うこと

1. [v0.2.12 のリリースページ](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12)の **Assets** から [Protein_Studio_v0.2.12_Windows.1.zip](https://github.com/Sinoa0702/protein-studio/releases/download/v0.2.12/Protein_Studio_v0.2.12_Windows.1.zip) をダウンロードします。GitHub の自動生成ファイル **Source code (zip)** とは別の配布物です。
2. ZIP を右クリックし、**すべて展開** で新しいフォルダーに展開します。`Launch_Protein_Studio.cmd`、`app.py`、`requirements-v4.txt`、`examples`、`vendor` が並ぶ場所を開きます。以降のパスはここを起点とします。
3. 単体の EXE は付属しません。Tcl/Tk を含む [Windows 用 Python](https://www.python.org/downloads/windows/) **3.12 系** を用意します。すでにインストール済みなら、次の手順で確認します。`py` ランチャーは任意です。

### 初回のみ PowerShell で行う設定

エクスプローラーで `requirements-v4.txt` がある展開先のフォルダーを開き、アドレスバーに `powershell` と入力して Enter を押します。**A または B のどちらか**を選び、同じウィンドウで 1 行ずつ実行します。`py` が見つからない場合は B に進みます。ほかのエラーが出たら、先に[トラブル対処](#help)を確認してください。

<a name="setup-py"></a>

#### A. `py -3.12` が使える場合

```powershell
py -3.12 --version
py -3.12 -m tkinter
```

バージョンが `Python 3.12.x` であることを確認し、開いた Tk のテストウィンドウを閉じます。次のコマンドで仮想環境を作成したら、[パッケージのインストール](#setup-install)に進みます。

```powershell
py -3.12 -m venv .venv
```

<a name="setup-path"></a>

#### B. `py` が見つからない場合（Python 3.12 の実行ファイルが必要）

`py` が見つからなくても、Python と Tk がインストールされている場合があります。引用符内の `C:\path\to\python.exe` を、**お使いの Python 3.12 の実行ファイルのフルパス**に置き換えます。パスに空白がある場合も引用符は残します。Python 3.12 の実行ファイル自体がなければ、この方法は使えません。先に Tcl/Tk を含む Python 3.12 をインストールしてください。

```powershell
$python312 = 'C:\path\to\python.exe'
& $python312 --version
& $python312 -m tkinter
```

バージョンが `Python 3.12.x` であることを確認し、開いた Tk のテストウィンドウを閉じてから仮想環境を作成します。

```powershell
& $python312 -m venv .venv
```

<a name="setup-install"></a>

#### パッケージのインストールと初回起動（A・B 共通）

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-v4.txt
```

アプリ専用の `.venv` に NumPy、pandas、openpyxl、Pillow が入ります。初回の取得には通常インターネット接続が必要です。エラーが出ずに入力待ちに戻ったら、ランチャーを実行します。

```powershell
.\Launch_Protein_Studio.cmd
```

**確認**　左にビューア、右に候補一覧があり、**V4 BinderBench** のチェーン選択欄が見えます。初期状態の **No reference** は正常です。

### 2 回目以降の起動

同じ展開先で PowerShell を開き、`.\Launch_Protein_Studio.cmd` を実行します。ランチャーはフォルダー内の `.venv` を優先します。仮想環境の再作成や手動での有効化、パッケージの再インストールは不要です。エクスプローラーで拡張子が非表示のときは **Launch_Protein_Studio** と表示されます。[ダブルクリックでの起動は未検証です](#checks)。

<a name="demo"></a>

## 2. 合成データ D1〜D3 で一括比較する

以下の画面は配布版のアプリを Linux の Tk 環境で起動して撮影したものです。Windows とはボタンの外観やパスの区切りが異なる場合があります。座標・配列・補助入力はすべて動作確認用の合成データです。

### ① 参照複合体を 1 つ開く

**Open Reference…** をクリックし、`examples/synthetic_demo/reference/reference.pdb` を開きます。上部の表示が **Reference · reference.pdb** に変わることを確認します。

![参照構造を開いた後の上部バー。Reference の右に候補の追加・取り込み・消去ボタンが並ぶ](docs/assets/guide-01-reference.png)

### ② 候補 3 件と補助入力をまとめて取り込む

**Import Candidate Folder…** で **`examples/synthetic_demo/candidates`** を選びます。この階層から、PDB のある `00_PDB` と補助入力のある `inputs` の両方を検索できます。`00_PDB` だけを選ぶと、隣の `inputs` は検索されません。

| 候補 | PDB | Confidence JSON | MPNN | MPNN source |
| --- | --- | --- | ---: | --- |
| D1 | `00_PDB/D1 sample.pdb` | `inputs/D1/complex_scores.json` | 0.83 | `inputs/D1/mpnn.json` |
| D2 | `00_PDB/D2 sample.pdb` | `inputs/D2/complex_scores.json` | 1.17 | `inputs/D2/mpnn.json` |
| D3 | `00_PDB/D3 sample.pdb` | `inputs/D3/complex_scores.json` | 0.92 | `inputs/D3/mpnn.json` |

![取り込み前のプレビュー。3 行とも Ready で、D2 の JSON と MPNN の出典が下段に表示されている](docs/assets/guide-02-matches.png)

**確認**　行をクリックすると下段で取り込みフォルダーからの相対パスを確認できます。各行の ID、ファイル、数値と `[designed_positions_NLL]` を照合します。ID 欄の `d1` などは小文字で表示されます。3 行とも **Link status** が **Ready** で **Apply** 列にチェックがあることを確認し、**Apply selected** を押します。青色は現在見ている行、チェックは取り込む行を示します。この時点ではまだ比較は始まりません。

### ③ 3D 表示を切り替え、チェーンを確認する

右の **Candidate** 一覧で D1、D2、D3 を順にクリックします。**Candidate** 表示では、行に合わせて左の構造とファイル名が切り替わります。**Reference** で参照構造、**Overlay** で対応を確認できた標的の重ね合わせを表示できます。

![D2 を選択した比較前の画面。左に 3D 構造、右に候補 3 件と V4 BinderBench のチェーン選択欄がある](docs/assets/guide-03-viewer.png)

| 操作 | 結果 |
| --- | --- |
| 中央をドラッグ / 外周をドラッグ | 立体を回転 / 画面内で回転（ロール） |
| ホイール / Shift キーを押しながらドラッグ | 拡大・縮小 / 平行移動 |
| **Reset view** | 視点を初期化 |
| 配列バーまたは 3D 上の残基をクリック | 両方で強調。選択箇所を再クリックすると解除 |
| 配列バーをドラッグ | 同じチェーン内の範囲を選択 |

**V4 BinderBench** で、結合相手として比較する鎖を **binder**、共通の標的鎖を **target** に指定します。候補側の設定は行ごとに確認します。

| 対象 | binder | target |
| --- | :---: | :---: |
| Reference | A | C |
| Candidate（D1・D2・D3 の各行） | A | B |

**確認**　D2 を選ぶとビューア下のファイル名が `D2 sample.pdb` になり、右側には上の組み合わせが表示されます。自分の PDB では鎖の役割に合わせて指定し直します。

### ④ 合成データ用の設定で比較する

1. **Batch settings…** を開き、**No fixed positions** で固定残基欄を空にします。
2. この例では **All candidate PDB B-factors represent predicted pLDDT** をオンにします。合成 PDB の B-factor 欄を pLDDT として読み込むテストです。
3. **Restore default weights** で上から 40、25、20、10、5 に戻します。**Total: 100%** を確認して **Apply** を押します。

![Batch settings の固定残基は空欄。pLDDT のチェックが入り、既定の重みは合計 100%](docs/assets/guide-04-settings.png)

> **実験構造に切り替えるときは、このチェックを見直してください。** 例えば X 線結晶構造の B-factor は原子の変位などを反映する温度因子です。予測信頼度 pLDDT とは意味が異なります。この設定は候補全体に適用されます。すべての候補の B-factor 欄に予測 pLDDT（0〜100）が格納されたと確認できる場合に限りオンにします。値の範囲だけでは判別できません。

**Compare batch** を押して完了を待ちます。**3 complete · 0 error(s)** と、3 行の **Total (PS)** に数値があることをそれぞれ確認します。D2 の行を選ぶと、下段に 5 項目の内訳が表示されます。

![比較後の候補一覧と D2 の内訳。総合点は 87.72、接触は 167 ペア、標的の埋没面積は 968.05 Å²](docs/assets/guide-05-results.png)

**接触だけを確認したい場合**　`5 Å pairs · Target Å²` の左は接触残基ペア数、右は標的側の埋没表面積です。**Interface contacts** で **Residue pairs ≤5 Å** または **Salt bridges ≤4 Å** を選ぶと、原子名と距離を確認できます。この用途では画面の **Total (PS)** が **Incomplete** でも、計算できた構造指標を読めます。

### ⑤ CSV に保存する

**V4 BinderBench** タブに戻り、**Export CSV…** を押します。保存先とファイル名（例 `D1-D3.csv`）を指定し、保存した CSV を開きます。**SoluProt** タブでは単一鎖予測の出力に切り替わるため、比較結果の保存前にタブを確認します。

**確認**　見出しの下に候補が 3 行あります。**All columns** は画面の表示切り替えで、オフでも CSV に各項目の値・重み・加点・欠測情報が入ります。元の CSV にはローカルパスも含まれるため、共有前に確認してください。

<a name="csv"></a>

## 3. CSV の 5 列を照合する

[実際の出力から 5 列だけを抽出した CSV](docs/assets/D1-D3_selected_columns.csv) で照合できます。下表では面積を小数第 2 位、総合点を小数第 3 位まで表示しています。

| Candidate | Scored pairs ≤5 Å | Target buried (Å²) | Weighted total (uncapped) | Legacy Full V4 |
| --- | ---: | ---: | ---: | ---: |
| D1 sample.pdb | 216 | 1105.41 | 101.888 | 93.689 |
| D2 sample.pdb | 167 | 968.05 | 87.720 | 75.844 |
| D3 sample.pdb | 126 | 861.19 | 81.613 | 53.691 |

`Candidate` でファイルを確認し、次の 2 列を画面の `5 Å pairs · Target Å²` と照合します。`Weighted total (uncapped)` が画面の **Total (PS)** に対応します。末尾の **Legacy Full V4** は別の採点方式です。D2 の `87.72` と `87.720` の違いは表示桁数によるものです。

<a name="scores"></a>

## 4. V4 の結果を読む

### Total (PS) の 5 項目

アプリのバージョンは **v0.2.12**、採点方式の表示は **PS 0.2.5** です。下段には入力・計算値 **Raw**、換算点 **Score**、重み **Weight**、総合点に加算する **Points** が並びます。

| 項目 | 既定 | 入力と読み方 |
| --- | ---: | --- |
| Contacts + salt bonus | 40% | 参照と候補の PDB から求めた、塩橋候補を含む接触スコアの比率。参照を 100 とします。 |
| Contact PAE | 25% | 候補の JSON から、接触残基ペアの予測アラインメント誤差（PAE、Å）を両方向で平均します。小さいほど V4 の段階評価で高得点になります。 |
| ipTM | 20% | 候補の JSON にある鎖間の相対配置の信頼度。0〜1 の値を 100 倍します。 |
| Interface pLDDT | 10% | 上記の設定がオンのとき、候補 PDB の B-factor 欄から両鎖の界面についてそれぞれ平均を求め、その 2 値を平均します。 |
| ProteinMPNN | 5% | 設計位置の負の対数尤度（NLL）。候補に対応する値を読み込み、小さいほど V4 の段階評価で高得点になります。 |

**各項目の加点 = 換算点 × 重み（%）÷ 100**。5 項目の加点の合計が **Total (PS)** です。表示用に丸めた数値の合計とは末尾がずれる場合があります。

### 接触比率が 100% を超える理由

- 参照と候補のそれぞれで、V4 が読み取った両鎖の原子間距離が 1 組でも 5 Å 以下なら、その残基ペアを 1 回数えます。読み込まれた水素や代替位置も判定対象です。
- 選択された側鎖の Lys NZ または Arg NE/NH1/NH2 と、相手鎖の Asp OD1/OD2 または Glu OE1/OE2 の距離が 4 Å 以下なら、塩橋候補として残基ペアごとに **0.5** を 1 回加えます。
- 接触の素点は `5 Å 以内の残基ペア数 + 0.5 × 塩橋候補ペア数`。換算点は `100 × 候補の素点 ÷ 参照の素点` です。参照に接触がない場合や、参照で接触していた標的残基をすべて対応付けられない場合は、比率を算出できません。

例えば接触比率が **120%**、重みが **40%** なら、加点は **120 × 0.40 = 48 点** です。接触比率に上限を設けていないため、総合点も 100 を超えることがあります。

### D2 で比率を区別する

**Interface contacts → Target interface changes** を開きます。D2 では、接触していた標的残基をすべて保持しながら、接触ペア数や埋没面積は参照より小さくなっています。

![D2 の標的界面の変化。保持率 100%（49/49）、標的側の埋没面積比 95.58%](docs/assets/guide-06-interface.png)

| 見たいこと | D2 での値 | 総合点への反映 |
| --- | --- | --- |
| 塩橋候補も含めた接触スコアは参照の何 % か | 候補は 167 + 0.5 × 2 = 168。参照は 179 + 0.5 × 3 = 180.5。比率は 93.07% | 40% の重みで **37.23 点** |
| 参照で接触していた標的残基のうち、何個が候補でも接触するか | **Reference interface retention**（画面の `Reference contact residues retained (5 Å)`）は 49/49 = 100%。同じ標的残基は 1 回だけ数え、対応が不確かな場合は割合を保留 | 表示のみ |
| バインダーが標的表面をどれだけ覆うか | **Target buried SASA** は 968.05 Å²。参照の 1012.78 Å² に対して 95.58% | 面積・面積比ともに表示のみ |

埋没面積は、座標を固定したまま、標的単独の溶媒接触可能表面積（SASA）からバインダーがあるときの標的の SASA を引いた値です。単位は面積の Å² です。新たに接触した標的残基にも別枠の加点はありません。

### 重み・欠測・Legacy Full V4

**Batch settings…** または **Score weights (%)…** で各重みを 0〜100% に設定します。合計が 100% のときだけ **Apply** が有効になります。0% の項目は省略できます。正の重みを持つ項目が欠けると **Incomplete** になり、重みは再配分されません。

![pLDDT のチェックを外して再計算した D2。Interface pLDDT が欠測となり、Missing 欄にも表示される](docs/assets/guide-07-missing.png)

**処理完了と採点完了は別です。** この例では 3 件とも処理が完了していても、pLDDT のチェックがオフなら詳細に `Missing: Interface pLDDT` と表示され、CSV の総合点は空欄になります。候補ごとに確認してください。

**Legacy Full V4** は **All columns** をオンにして右にスクロールするか、CSV で確認します。従来エンジンは全 5 項目、pLDDT の指定、複数の処理成功候補、幅がゼロでない有効な接触スコアの正規化範囲を必要とします。候補の追加や除外で正規化が変わるため、**同じバッチ内で比較**してください。PS 側の重みを 0% にしても Legacy 側の要件は変わりません。

**Analysis** 列は従来方式の評価状況を示します。JSON も MPNN 値もない場合は **Structure-only**、補助入力があっても従来方式の全条件を満たさない場合は **Partial inputs** と表示されます。後者でも PS の総合点が出る場合があります。従来エンジンで入力エラーが起きると、処理が完了しても **Legacy input error** と表示される場合があります。

> これらは構造モデルの比較指標です。実際の結合や親和性を証明するものではありません。親和性の差は、同一条件で測定した解離定数（K_D）などで評価します。

<a name="inputs"></a>

## 5. 自分の PDB に切り替える

**Clear Candidates** は候補・選択・関連入力・結果を消去し、参照を残します。**Clear Reference** は候補を残し、以前の参照を使った結果を無効にします。両方を入れ替える場合は両方を押し、**Batch settings…** の設定も見直します。元のファイルと保存済み CSV はディスクに残ります。

### 必要な入力

| 目的 | 用意するもの |
| --- | --- |
| 構造の比較 | 参照 1 件と候補 1 件以上。各 `.pdb` は単一モデルの複合体で、異なる名前の binder 鎖と target 鎖に `ATOM` 座標が必要です。 |
| Contact PAE と ipTM | 各候補と同じ予測に由来する confidence JSON。 |
| Interface pLDDT | 全候補の PDB で、B-factor 欄に予測 pLDDT が入っていることの確認。 |
| ProteinMPNN | その候補の設計位置について計算された NLL。 |

ファイル単位なら **Add Candidates…** で PDB を複数選択できます。フォルダー単位なら、例と同様に **Import Candidate Folder…** を使います。アプリは既存の予測値を読み込みます。PDB だけから予測信頼度や ProteinMPNN の値を生成する機能はありません。

### JSON と PAE の順序

- 自動取り込みには、`iptm`（0〜1）と `pae` または `predicted_aligned_error` を含む JSON オブジェクトを候補ごとに 1 つ用意します。両方の値が同じモデル・順位・シードの PDB に対応することを確認します。
- PAE 付きの候補では、PDB の `ATOM` レコードに **binder → target** の順で 2 鎖が現れる必要があります。PAE の行と列も、座標から読み取れる binder の全残基、続いて target の全残基の順です。
- 観測残基数の合計を N とすると、PAE は有限かつ非負の数からなる N × N 行列です。欠損残基や鎖順の違いに注意します。行列サイズが同じでも対応の証明にはなりません。番号だけを振り直したり、役割の選択欄だけを入れ替えたりしても、行列の順序は直りません。

### ProteinMPNN とファイル名の対応

**設計位置の NLL** は、与えられた構造のもとで、設計対象の残基にそのアミノ酸を割り当てることをモデルがどの程度支持するかを表します。小さいほどモデルによる支持が高くなります。全体を対象にした `global_NLL` や `global_score` は代用できません。

一括入力では `candidate_id,designed_positions_NLL` を列名とする CSV、または同じキーを持つ `mpnn.json` を使います。`candidate_id,score_type,score` 形式では `score_type` に `designed_positions_NLL` を明示します。同一候補の値は 1 か所にまとめます。

- **1 件を修正**　行を選び、**Candidate confidence / MPNN… → Choose JSON…** で JSON を指定します。**ProteinMPNN score (optional)** に設計位置の NLL を入力して **Apply** を押します。
- **登録済みの候補に JSON をまとめて追加**　**Import confidence JSONs… → Choose JSON folder…** または **Choose JSON files…** を使います。**Matched** の対応を確認し、**Apply selected** を押します。手動設定済みの値は自動で上書きされません。
- **名前が一致しない場合**　候補フォルダー直下の `candidate_map.csv` に `candidate_id,pdb,confidence_json` の 3 列を用意し、ファイルはそのフォルダーからの相対パスで指定します。このファイルがあると、記載された PDB が取り込み対象になるため、必要な候補をすべて記載します。

最後にチェーンと設定を再確認し、**Compare batch** を押します。

<a name="help"></a>

## 6. うまくいかないとき

| 症状 | 確認すること |
| --- | --- |
| `py -3.12` が使える | [手順 A](#setup-py) でバージョンと Tk を確認し、仮想環境を作成します。 |
| PowerShell で `py` が見つからない | Python 3.12 の `python.exe` があれば、[手順 B](#setup-path) で実際のパスを指定します。今回の Windows 検証でもこの方法を使いました。 |
| Python 3.12 がない、または別のバージョンが表示される | 実行ファイルのパスを確認します。3.12 系がなければ、Tcl/Tk を含む Python 3.12 をインストールしてから再確認します。 |
| Tk のテストウィンドウが開かない | 選んだ Python 3.12 に Tcl/Tk が含まれているか確認します。同じ方法で `-m tkinter` を再実行し、テストウィンドウが開いてから閉じます。 |
| 起動時にウィンドウが閉じる、モジュールが見つからない | 展開先で PowerShell から起動し、エラーを読みます。`requirements-v4.txt` が見える場所で、同じ `.venv` の Python を指定してパッケージのインストールコマンドを再実行します。 |
| PDB しか取り込めない、ID が重複する | PDB と補助入力の共通の親フォルダーを選びます。PDB の ID が重複していれば解消して再度取り込みます。PDB が一意で補助入力だけが不明な場合は、PDB を取り込んでから正しい入力を個別に指定します。 |
| 鎖のエラー、Overlay や RMSD が表示されない | 鎖名と役割を確認します。標的配列の完全一致、または短い方が長い方に一意に連続一致し、対応する Cα が 8 組以上かつ長い方の 80% 以上必要です。対応が曖昧なら個別に表示します。 |
| PAE のエラー | 同じ予測の JSON か、PDB の鎖順と残基数が両軸に一致するかを確認します。正しい対応を確認できない場合は JSON を外して構造だけを比較します。 |
| **Total (PS)** が **Incomplete** | 行を選び **Missing** を読みます。補助入力、pLDDT の由来、参照の接触と標的の対応を確認します。欠測値を 0 で埋めないでください。 |
| PS は出るのに Legacy が空欄 | 5 項目、成功した候補数、接触スコアの正規化範囲を確認します。候補 1 件だけでは算出されません。 |
| 比較 CSV を保存できない | 候補一覧が残っている状態で **V4 BinderBench** に戻り、書き込み可能な場所に別名で保存します。 |

<a name="checks"></a>

## 7. 検証範囲と資料

| 環境 | 確認できた範囲 |
| --- | --- |
| 確認済み（既存の Windows 11 環境） | 公開 ZIP の SHA-256 がリリースの記載と一致しました。新しい `.venv` を作成し、PowerShell から `Launch_Protein_Studio.cmd` で起動できることを確認しました。 |
| 確認済み（Windows 上の Tk 自動テスト） | ファイル選択時のパスをコードで指定し、合成データ D1〜D3 を比較しました。保存した CSV を開き直し、[公開サンプル CSV](./docs/assets/D1-D3_selected_columns.csv) と共通の数値 12 個がすべて一致しました。空白・日本語・韓国語を含むパスでも取り込みと CSV 保存に成功しました。 |
| 未検証 | クリーンな Windows 環境での初回インストール、エクスプローラーでの CMD ファイルのダブルクリック起動、ファイル選択を含む全手順のマウス操作。 |
| ガイド作成時の再現試験 | Linux x86-64 で配布 ZIP の Tk 画面と実際の V4 処理を使用。ファイル選択には自動でパスを渡し、取り込み、行の切り替え、回転、pLDDT のオン・オフ、CSV、消去後の再実行を確認しました。掲載画面は Tk 8.6 で撮影し、Python 3.12 でも結果を照合しました。 |

[公開 README](https://github.com/Sinoa0702/protein-studio) と [v0.2.12 の配布 ZIP](https://github.com/Sinoa0702/protein-studio/releases/tag/v0.2.12) に同梱されたリリース時点の `README_KO.md`、`docs/Protein_Studio_Windows_Guide_KO.pdf`、`V4_ADAPTER.md`、`VALIDATION_KO.md` を照合しました。最新のインストール手順は[オンライン版の韓国語ガイド（PDF、4 ページ）](./Protein_Studio_Windows_Guide_KO.pdf)にも掲載しています。

関連資料　[Python 3.12 と Windows](https://docs.python.org/3.12/using/windows.html) · [Tk の動作確認](https://docs.python.org/3.12/library/tkinter.html) · [PDB の原子レコード](https://www.wwpdb.org/documentation/file-format-content/format33/sect9.html) · [AlphaFold の出力](https://github.com/google-deepmind/alphafold#alphafold-output) · [ProteinMPNN](https://github.com/dauparas/ProteinMPNN)
