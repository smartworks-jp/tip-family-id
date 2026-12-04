# 公報番号リストに EPO ファミリー ID を付けるノートブック（体験版）

公報番号のリスト（CSV）に、PATSTAT の DOCDB ファミリー ID と INPADOC ファミリー ID を付けて、CSV で返す Jupyter ノートブックです。EPO の TIP（Technology Intelligence Platform）上で動かします。

手順は画面写真つきで note の記事にまとめています。
→ https://note.com/sakaimisato/n/n0422b6ca3f50

## 必要なもの

- EPO の TIP のアカウント（[https://tip.epo.org/](https://tip.epo.org/)）
- 公報番号のリスト（下の形式の CSV）

手元のパソコンに Python を入れる必要はありません。

## ファイル

| ファイル | 中身 |
|---|---|
| `patstat_family.ipynb` | ノートブック本体 |
| `input.csv` | 入力の見本（3件） |

右上の緑の「Code」ボタン →「Download ZIP」で、まとめてダウンロードできます。

## 使い方

1. TIP にログインし、作業用のフォルダを作って中に入る
2. `patstat_family.ipynb` と `input.csv` を、そのフォルダにアップロードする
3. ノートブックを開き、▶▶（Restart the kernel and run all cells）で全部実行する
4. 動いたら、「1. 設定」のセルの `ENV = 'TEST'` を `ENV = 'PROD'` に書き換えて、もう一度 ▶▶ で実行する
5. 同じフォルダにできた `output_family.csv` をダウンロードする

`TEST` は約1万件の縮小版なので、ほとんどヒットしないのが正常です。`PROD` にすると PATSTAT の全データで照合します。

## 入力（input.csv）

`pub_no` という列に、公報番号を DOCDB 形式（国コード＋番号＋種別）で並べます。末尾の種別（A、B1 など）は省略できます。

```
pub_no
JP2020123456A
EP3456789A1
CN112345678A
```

「特開2020-123456」のような形式のままでは照合できないので、事前に変換してください。

## 出力（output_family.csv）

| 列 | 中身 |
|---|---|
| `pub_no` | 入力した番号（空白・ハイフンを除き、大文字にしたもの） |
| `auth` / `nr` / `kind` | 国コード / 番号 / 種別に分けたもの |
| `docdb_family_id` | DOCDB ファミリー ID |
| `inpadoc_family_id` | INPADOC ファミリー ID |
| `kinds` | ヒットした公報の種別（A,B など） |
| `first_publn_date` | ヒットした公報のうち最も早い発行日 |
| `matched` | PATSTAT で見つかったかどうか |
| `family_key` | ファミリー単位にまとめるためのキー。見つからなかった番号は `SINGLE_番号` |

## 注意

- PATSTAT の更新は年2回（春・秋）です。ごく最近の公報はまだ入っていないことがあります。
- PATSTAT のデータの利用条件は、TIP の利用規約で確認してください。
- このノートブックは生成AI（Claude）で作成したものです。動作は保証しません。結果は必要に応じて確認してからお使いください。

## ライセンス

MIT License です。改変・再配布・業務での利用も自由にできます。詳しくは `LICENSE` をご覧ください。
