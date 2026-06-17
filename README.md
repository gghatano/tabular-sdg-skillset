# tabular-sdg-skillset

テーブルデータ合成（tabular SDG）アルゴリズムを、**同じ形式で実証評価・レポート化・公開**するための
Claude Code スキル集（**コピー用テンプレート**）。

[dpsynth-demo](https://github.com/gghatano/dpsynth-demo) で確立した
「実験デモ + 実証評価レポート（論文調）+ GitHub Pages 公開」型リポジトリの構成・運用知見を、
他の合成アルゴリズム（CTGAN・TVAE・Copula・各種 DP 合成 など）の評価にそのまま横展開できる形に
パッケージ化したもの。

> このテンプレート自体は **DP 合成の評価を具体例として保持**している
> （指標 TVD/TSTR/MIA・予算 ε・ベースライン INDEPENDENT 等）。
> プロセス（骨子→計画→実行→整理→公開）と記述の分離原則は合成手法に依存しないため、
> DP 以外の手法へは「指標・ベースラインの読み替え」だけで適用できる。

## 含まれるもの

```
tabular-sdg-skillset/
└── .claude/
    ├── README.md                       … スキル集の概要と使い方
    ├── docs/documentation-conventions.md … 規約の本体（構成・記述分離・計画/実行・公開/再現性/課題管理）
    ├── agents/                         … モデルティア制サブエージェント
    │   ├── planner.md                  …   計画・調査・issue 起案（上位ティア）
    │   ├── reviewer.md                 …   レビュー・指摘洗い出し（中位ティア）
    │   └── implementer.md              …   実装・実行・修正適用（下位ティア）
    └── skills/                         … プロセススキル + オーケストレーター
        ├── research-cycle/             …   全体統括（①→②→③→④）
        ├── report-skeleton/            … ① レポート骨子
        ├── experiment-plan/            … ② 実験計画（公平な比較・業務シナリオ）
        ├── experiment-run/             … ③ 実験実行（uv 固定環境・再現性）
        ├── doc-cycle/                  …   整理系統括（④〜⑦）
        ├── report-review/              … ④ 前提・結果・考察・課題のレビュー
        ├── repro-engineering-review/   … ⑤ 再現手順・依存固定・パッチのレビュー
        ├── related-info-review/        … ⑥ 参考文献・上流情報・課題の整理
        └── publish-check/              … ⑦ content↔ビルド↔公開の整合確認
```

構成は「**プロセスごとのスキル + それらを順に呼ぶオーケストレーター**」の二層。
詳細は [.claude/README.md](.claude/README.md) を参照。

## 新規リポジトリへの適用手順

1. **コピー**: このリポジトリの `.claude/` を、評価対象の新規リポジトリ直下にコピーする。

   ```bash
   # 例: 新しい合成アルゴリズム評価リポジトリ my-sdg-eval の直下で
   cp -r /path/to/tabular-sdg-skillset/.claude ./.claude
   ```

2. **プレースホルダの差し替え**: 下表のトークンを対象リポジトリに合わせて置換する。

   | プレースホルダ | 置換内容 | 出現箇所 |
   |---|---|---|
   | `<owner>/<repo>` | 対象リポジトリの GitHub `owner/repo` | `.claude/docs/documentation-conventions.md`（課題管理の Issues URL） |

   > 上記以外のファイル名・スクリプト番号（`03_build_html.py` 等）・ディレクトリ名（`content/` 等）は、
   > 規約中で「相当」「例」として汎用的に書かれている。対象リポジトリの構成が異なる場合のみ読み替える。

3. **（DP 以外の手法の場合）指標・ベースラインの読み替え**: 規約とチェックリストに残る
   DP 固有の例示を、対象手法に合わせて読み替える。

   | DP 合成での例示 | 読み替えの考え方 |
   |---|---|
   | 指標 TVD / TSTR / MIA | 分布再現性 / 下流タスク有用性 / 経験的プライバシー の各カテゴリで、対象手法の標準指標に差し替える（出典必須） |
   | プライバシー予算 ε | 対象手法の主要ハイパーパラメータ（モデル容量・学習エポック等）に置換、または「予算」概念がなければ削除 |
   | ベースライン INDEPENDENT | 対象ドメインの最単純手法（例: 周辺分布の独立サンプリング、恒等コピー＋ノイズ等） |

4. **起動**: 対象リポジトリで Claude Code を開き、`/research-cycle` で現在地判定から開始する
   （または個別に `/report-skeleton`・`/experiment-plan` 等を呼ぶ）。

## 使い方（コピー後）

- 全体を進める / 現在地確認: `/research-cycle`
- 整理・点検のみ: `/doc-cycle`（公開前・実験追記後・定期点検）
- 個別プロセス: `/report-skeleton`・`/experiment-plan`・`/experiment-run`・
  `/report-review`・`/repro-engineering-review`・`/related-info-review`・`/publish-check`

各スキルは「軽微な問題は修正、主張・挙動に関わる指摘は報告」の方針で動く。

## 由来

dpsynth-demo（差分プライバシー合成ライブラリ google/dpsynth の実証評価）の
`.claude/` 知見を横展開可能にしたもの。Issue:
[gghatano/dpsynth-demo#35](https://github.com/gghatano/dpsynth-demo/issues/35)。
