# J1百年構想リーグに関するSNSテキスト分析と反応量予測

[中文](#zh) · [日本語](#ja) · [English](#en) · [Notebook 索引 / Index](#notebooks)

> **代码与运行说明 / コードと実行手順 / Code and instructions**  
> 不含 X 帖子数据 / Xの投稿データは非公開 / X post data are not included

<a name="zh"></a>

## 中文

### 项目简介

这是京都情报大学院大学硕士项目（MP-4）的分析代码。项目以 J1 百年构想联赛的 6 场比赛为例，用自然语言处理分析 X 上的日语公开帖子：用日语 BERT 区分正面、中立和负面情感，用 BERTopic 提取话题，再比较帖子文字能在多大程度上帮助预测互动量。

通过 [X API v2 全历史搜索](https://docs.x.com/x-api/posts/search/introduction) 获取 2,850 条帖子。采集窗口为开球前 24 小时、开球起 150 分钟和此后 24 小时；150 分钟是分析设定，并不表示每场比赛的实际时长。剔除 68 条带有商业推广关键词的帖子后，对 2,782 条做情感与话题分析；再排除一个与比赛关联较弱的话题组的 32 条，得到 2,750 条主分析样本。

**预测的是数据采集时每条帖子的累计公开反应量**：将点赞、转发、回复和引用相加，再计算 `log(engagement + 1)`。它不是对今后互动增量、实际触达人数或传播路径的预测。

### 主要结果

用 6 场比赛做 3 折交叉验证，每次用 4 场训练、2 场测试。包含文字特征的模型比只用发帖时段和文本长度的模型误差低。再加入只从训练折学习的话题特征，平均 RMSE 从 **1.7616** 降到 **1.7605**，但平均绝对误差略有上升，且有一折 RMSE 变差，因此没有发现稳定的改善。该比较固定了分析样本，不代表从数据筛选开始的所有步骤都在各折独立完成，也不支持因果结论。[查看四种模型结果](#results)。

### 如何运行

1. 先阅读[环境配置](#setup)和[数据字典](docs/data_dictionary.md)。已有获准使用的原始 CSV 时，把副本放入项目的 `raw/`，**跳过 `01`，从 `02` 开始**。主流程：`02 → 03 → 05 → 06 → 08 → 09 → 10 → 11`。
2. 感情分类的核对是支线：`03 → 04 → 人工核对 → 07`。把核对后的文件保存为 `analysis/05_感情分類_人手確認済みサンプル.csv`。若有 `確認状態`（核对状态）列，每行应为 `確認済み`（已确认）。结果针对核对样本，不是全体帖子的准确率。
3. 如果已有中间数据，也可单独检查 `02` 和 `06`：前者读原始 CSV，后者读 `analysis/06_BERTopic話題分析結果.csv`；`02` 不会生成 `06` 所需的这个输入。文件名和输出位置见数据字典。

**公开范围：** 这里只提供代码和运行说明，不含帖子原文、帖子 ID、人工标注或逐帖结果，Notebook 的保存输出也已清空。没有原始快照和核对标签，不能仅凭仓库重现报告中的确切数值。`01` 默认关闭付费请求；只有确实需要重新采集时才核对 API 权限和费用，绝不能把令牌保存到源码或 Git。

<a name="ja"></a>

## 日本語

### プロジェクト概要

京都情報大学院大学のマスタープロジェクト（MP-4）で使用した分析コードです。J1百年構想リーグの6試合に関するXの日本語公開投稿を対象に，日本語BERTによる感情分類（肯定・中立・否定），BERTopicによる話題分析，投稿の言語特徴を用いた反応量予測を行いました。

[X API v2の全履歴検索](https://docs.x.com/x-api/posts/search/introduction)で2,850件を取得しました。収集区間はキックオフ前24時間，キックオフから150分間，その後24時間です。150分は実際の試合時間ではなく，分析上の区切りです。商業宣伝キーワードに該当した68件を除く2,782件に感情分類と話題抽出を適用し，さらに関連性が低い話題群の32件を除いた2,750件を主分析に用いました。

**予測対象はデータ取得時点の累積公開反応量です。** いいね，リポスト，返信，引用の合計を `engagement` とし，`log(engagement + 1)` に変換しました。今後の反応数の変化，閲覧者数，情報の伝播経路を予測するものではありません。

### 主な結果

試合単位の3分割交差検証を行い，各分割で4試合を学習，残りの2試合を評価に用いました。言語特徴を含むモデルは，投稿時期と文字数のみを用いるモデルよりも誤差が小さくなりました。訓練データ内で学習した話題特徴を加えると，平均RMSEは **1.7616** から **1.7605** に低下しましたが，平均絶対誤差は微増し，1分割ではRMSEも悪化しました。このため，一貫した改善は確認できませんでした。この比較は分析対象を固定したものであり，対象選別を含む全処理の分割内独立性や因果関係を示すものではありません。[4モデルの結果](#results)を参照してください。

### 実行手順

1. [環境構築](#setup)と[データ項目・入出力](docs/data_dictionary.md)を確認してください。利用が認められた取得済みの原データがある場合は，その複製を `raw/` に置き，**`01` を実行せず `02` から**進めます。主な実行順は `02 → 03 → 05 → 06 → 08 → 09 → 10 → 11` です。
2. 感情分類の妥当性評価は `03 → 04 → 人手確認 → 07` の順です。確認後のファイルは `analysis/05_感情分類_人手確認済みサンプル.csv` として保存します。`確認状態` 列がある場合は全行を `確認済み` にします。この評価は確認用サンプルに対するもので，全投稿の分類精度を表すものではありません。
3. `02` と `06` を個別に確認する場合，`02` は原データを読み込み，`06` は既存の `analysis/06_BERTopic話題分析結果.csv` を読み込みます。`02` だけでは `06` の入力は生成されません。入出力の詳細はデータ項目の資料を参照してください。

**公開範囲：** 分析コードと実行手順のみを掲載し，投稿本文，投稿ID，人手確認ラベル，投稿単位の結果は含めません。Notebookの保存済み出力も削除しています。元のデータスナップショットと確認済みラベルがないため，このリポジトリだけでは報告書の数値を厳密には再現できません。`01` の有料リクエストは既定で無効です。再収集する場合はAPIの利用条件と料金を確認し，トークンをコードやGitに保存しないでください。

<a name="en"></a>

## English

### Project overview

This repository accompanies an MP-4 Master Project at The Kyoto College of Graduate Studies for Informatics. It analyzes Japanese-language public X posts about six J1 100 Year Vision League matches. Japanese BERT classifies sentiment as positive, neutral, or negative; BERTopic extracts discussion topics; and predictive models test whether text features help estimate engagement.

The dataset was collected through [X API v2 Full-archive Search](https://docs.x.com/x-api/posts/search/introduction). The collection windows were the 24 hours before kickoff, the first 150 minutes after kickoff, and the following 24 hours. The 150-minute window is an analytical convention, not the actual length of every match. Of 2,850 collected posts, 68 flagged by commercial-promotion keywords were removed, leaving 2,782 for sentiment and topic analysis. Excluding 32 posts in a low-relevance topic cluster left 2,750 for the main analysis.

**The prediction target is cumulative public engagement at the time of data collection.** Engagement is the sum of likes, reposts, replies, and quotes, and the models predict `log(engagement + 1)`. They do not forecast future interactions or estimate unique reach or diffusion paths.

### Key findings

Three-fold cross-validation grouped posts by match, with four matches for training and two for testing in each fold. The model with language features had a lower error than the model using posting phase and text length alone. Adding topics learned within each training fold reduced mean RMSE from **1.7616** to **1.7605**, but mean absolute error rose slightly and RMSE worsened in one fold. The improvement was therefore not consistent. The comparison holds the analysis sample fixed; it does not establish that all preprocessing, including sample selection, was independent across folds or that the observed associations are causal. [See all four models](#results).

### How to run

1. See [setup](#setup) and the [data dictionary](docs/data_dictionary.md). If you already have authorized access to the original CSV, put a copy in `raw/`, **skip `01` and start with `02`**. The main pipeline is `02 → 03 → 05 → 06 → 08 → 09 → 10 → 11`.
2. The sentiment-validation branch is `03 → 04 → manual review → 07`. Save the reviewed copy as `analysis/05_感情分類_人手確認済みサンプル.csv`. If the `確認状態` (review status) column is present, set each row to `確認済み` (reviewed). This evaluation measures agreement on the reviewed sample, not accuracy on all posts.
3. To check `02` and `06` separately, supply the original CSV to `02` and an existing `analysis/06_BERTopic話題分析結果.csv` to `06`. Notebook `02` alone does not produce that input. The data dictionary lists the inputs and outputs.

**Availability:** The repository contains code and instructions only. It omits post text, post IDs, human annotations, and post-level results. Saved notebook outputs have been cleared. The exact report results cannot be reproduced from this repository alone without the original snapshot and reviewed labels. Paid requests in `01` are disabled by default. Check access and pricing before collecting data again, and never store a token in source code or Git.

<a name="setup"></a>

## 环境配置 / 環境構築 / Setup

- **中文：** 研究使用 Python 3.13.9 和 Jupyter Notebook。请在项目根目录（含 `requirements.txt` 的文件夹）运行下方命令。依赖文件记录的是研究环境中的主要软件版本，并非完整的可复现环境。
- **日本語：** 主にPython 3.13.9とJupyter Notebookを使用しました。`requirements.txt` があるディレクトリで実行してください。依存関係の記録は主なライブラリの版を示したもので，全環境を固定するものではありません。
- **English:** The research used Python 3.13.9 and Jupyter Notebook. Run the commands from the folder containing `requirements.txt`. The file records key package versions from the research environment; it is not a complete environment lockfile.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

预训练模型 / 使用モデル / Pretrained models: [Japanese BERT sentiment model](https://huggingface.co/koheiduck/bert-japanese-finetuned-sentiment), [multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small).

- **中文：** `10` 在本地使用固定版本的 E5 模型。如果没有该版本，先从项目根目录下载一次。
- **日本語：** `10` は指定した版のE5をローカルで使用します。未取得の場合は，リポジトリ直下で一度ダウンロードしてください。
- **English:** `10` uses a pinned E5 revision from the local cache. If it is not available, download it once from the repository root.

```sh
python -c "from huggingface_hub import snapshot_download; snapshot_download('intfloat/multilingual-e5-small', revision='614241f622f53c4eeff9890bdc4f31cfecc418b3', cache_dir='models/huggingface')"
```

<a name="results"></a>

## 模型结果 / モデル評価 / Model results

各折 RMSE 的平均（越低越好） / 各分割のRMSEの平均（小さいほどよい） / Mean fold RMSE (lower is better).

| 中文 | 日本語 | English | RMSE |
| --- | --- | --- | ---: |
| 训练集均值 | 平均値ベースライン | Training-set mean baseline | 1.9179 |
| 发帖时段与文本长度 | コンテクストモデル | Posting phase and text length | 1.8744 |
| 再加入文本特征与情感标签 | 言語特徴モデル | With text features and sentiment labels | 1.7616 |
| 再加入训练折内学习的话题特征 | 言語特徴＋話題モデル | With additional fold-trained topic features | 1.7605 |

<a name="notebooks"></a>

## 11 个 Notebook / Notebook一覧 / Notebook index

| 编号 / No. | 中文 | 日本語 | English |
| --- | --- | --- | --- |
| [01](notebooks/01_X_APIによる投稿データ収集.ipynb) | X API 数据采集 | X APIによる投稿データ収集 | Collect posts with the X API |
| [02](notebooks/02_データ前処理と分析対象の作成.ipynb) | 数据清理与样本筛选 | データ前処理と分析対象の作成 | Clean and select posts for analysis |
| [03](notebooks/03_BERTによる感情分類.ipynb) | BERT 感情分类 | BERTによる感情分類 | Classify sentiment with BERT |
| [04](notebooks/04_感情分類の確認サンプル作成.ipynb) | 抽取人工核对样本 | 感情分類の確認サンプル作成 | Sample posts for manual review |
| [05](notebooks/05_BERTopicによる話題分析.ipynb) | BERTopic 话题分析 | BERTopicによる話題分析 | Extract topics with BERTopic |
| [06](notebooks/06_話題別集計と図表作成.ipynb) | 话题汇总与绘图 | 話題別集計と図表作成 | Summarize topics and create figures |
| [07](notebooks/07_感情分類の妥当性評価.ipynb) | 核对感情分类结果 | 感情分類の妥当性評価 | Evaluate sentiment against reviewed labels |
| [08](notebooks/08_反応量予測の基準モデル.ipynb) | 反应量预测基准模型 | 反応量予測の基準モデル | Compare baseline engagement models |
| [09](notebooks/09_予測評価用データの固定と確認.ipynb) | 固定并核对预测样本 | 予測評価用データの固定と確認 | Freeze and verify the evaluation sample |
| [10](notebooks/10_試合単位の交差検証と訓練内話題学習.ipynb) | 按比赛分折并学习话题 | 試合単位の交差検証と訓練内話題学習 | Split by match and fit topics within training folds |
| [11](notebooks/11_話題特徴の有無による反応量予測の比較.ipynb) | 比较有无话题特征的预测结果 | 話題特徴の有無による反応量予測の比較 | Compare prediction with and without topic features |
