# 分析: welfare-facilities-db

- 更新日: 2026-12-27
- 対象: `7d7dd72`
- 結論: 良い点は、法人と施設を結ぶ取込みから画面まで一通りあること。弱点は、取込みがコード上失敗しうるのに、そのテストが無いこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしておらず、配備先と公表元のサイトも見ていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 取込みを直すときは、障害福祉の CSV を読むスクリプトが 2 本あることを先に確かめる。`backend/scripts/run_sfk_pipeline.sh` が呼ぶのは `import_sfk_csv.py`、`docs/wam_net_csv_spec.md` の手順が呼ぶのは `import_facility_csv.py`。片方の修正は、もう片方に効かない。
- 取込みのテストは、架空の法人と事業所で作った小さな CSV と SQLite で書く。外部のサイトから取らず、公表データの実物は(電話番号などの列があるので)コミットしない。
- DB の列を変えるときは、`backend/app/models.py` と `backend/alembic/versions/` の両方を直す。`backend/app/main.py` の `create_all` は、今ある表の列を変えない。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 進み方 | 注意 | コミットは 29 件で、最後は 2026-11-23。README の状態は 2026-08-01 の「本番化進行中」のまま。配備の残作業を書いた #9 は、本文のレビュー期限 2026-08-23 を過ぎて open(R3) |
| データの取込み | 悪い | コードを読む限り、定期の財務取込みは引数が足りず失敗し、障害福祉の取込みは同じ法人の事業所が 2 件あると失敗する(R1・R2)。実行はしていない |
| テスト | 注意 | `backend/tests/` のテスト関数は 16 個で、対象は API キーの操作・ハッシュ・モデル。取込みと分析 API のテストは無い。CI のカバレッジの下限は 30 で、`frontend/` を組み立てる手順は無い。master の直近の CI(2026-11-23)は成功 |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: DB の移行 3 本、取込み、API、画面、監視の設定がそろっている。README のリリース種別は `service`。
- まとめる材料: 同じ題材の別のリポがあるかは未確認。
- archive の材料: 2026-11-23 の後にコミットが無い。open の #9 は 2026-08-16 から更新が無く、コメントも無い。
- 決めるのに要る事実: 配備が動いているか、実データを入れたか、今後使うつもりがあるか。どれもリポからは分からない。

## 改善点

### R1 障害福祉の取込みが、同じ法人の 2 件目で失敗しないようにする

- 優先: 高
- 観点: データの取込み
- 状態: 未着手
- 根拠: `backend/scripts/import_sfk_csv.py` の `import_sfk_csv` は、法人が DB に無ければ行ごとに `db.add(Corporation(...))` する。`backend/app/database.py` は `autoflush=False` なので、追加して未保存の法人は次の行の検索で見つからない。同じ法人番号が 2 行あれば、commit で主キーが重なるはず。同じファイル内で事業所番号が重なる場合も同じ。`import_facility_csv.py` には、この重なりを避ける `seen_corporations` と `seen_facilities` がある。実行での再現は未確認
- 直し方: `import_sfk_csv.py` に、追加済みの法人番号と事業所番号を覚える処理を足す。事業所番号が重なる行は、捨ててよいか(サービス種別が違う行か)を CSV の仕様で確かめてから決める。`backend/tests/` に取込みのテストを足す
- 完了条件: 同じ法人番号の事業所 2 件を持つ CSV の取込みテストが、法人 1 件・事業所 2 件で通る
- Issue: なし

### R2 定期の取込みを、正しい引数で呼び、失敗と件数を正しく記録する

- 優先: 高
- 観点: データの取込み
- 状態: 未着手
- 根拠: `backend/app/scheduler.py` の `run_financial_import` は `import_corporation_csv.py` に CSV のパスだけを渡す。受け側は 1 番目を `--master` か `--financials` と読むので、終了コード 1 になる。`import_facility_csv.py` は取込みの例外を捕まえて 0 件を返し、終了コードは 0 のままなので「success」と記録される。件数は出力の 2 語目を数にしているが、2 語目は `Imported` なので常に 0 になる。また `docker-compose.yml` と `render.yaml` は `FACILITY_CSV_PATH` と `FINANCIAL_CSV_PATH` を渡さないので、その設定のままでは取込みは「skipped」になる
- 直し方: `run_financial_import` に `--financials` を足す。2 本の取込みスクリプトは、失敗したら 0 以外で終える。件数の読み取りを出力の形に合わせる。CSV の置き場所の渡し方を `docs/operations_guide.md` に合わせて設定に足す
- 完了条件: テストで、財務の取込みが件数つきの「success」になり、壊れた CSV では「failed」になる
- Issue: なし

### R3 配備を完了させるか、止めるかを決める

- 優先: 中
- 観点: 進み方
- 状態: 未着手
- 根拠: #9 は、`DATABASE_URL` が入らず API が起動できないと書いている(2026-08-16 作成、コメントなし)。`errors/deployment/render-api-fromDatabase-unsupported.md` は、`fromDatabase` が効くのは Blueprint か画面での設定だけと書いている。いまの配備の状態は未確認。README の状態の日付は 2026-08-01
- 直し方: 本人が配備先の状態を確かめる。続けるなら #9 の手順を終える。止めるなら #9 を理由つきで閉じる。どちらでも README の状態を書き直す
- 完了条件: #9 が closed。README の状態の日付と内容が、決めた結果と合っている
- Issue: #9
