# 第8回 解答

## 演習

- STEP 1〜3 の判定（合格／不合格）：
  - STEP 1：合格（終了コード 0）。段階0のテストは合格し、段階1の退行ケース3件（lec01-5steps、lec02-lora、lec03-loop）はすべて合格した。run_id は 41f1fb3b71c9478fa807a69004fde0d7、instructions_sha は b922c00126d0。合格率 1.00（ベースライン 1.00 ±0.00）、出典付与率 1.00、検索エラーの割合 0.00、1回あたりのモデル応答 2.33回、1回あたりの時間は平均 3.2秒・中央値 3.3秒・最大 3.9秒。MLflowの実験 lec08-gate で run を確認し、トレースは3件。トレースの search_materials span を見ると、検索結果にはページ番号が含まれていた（例：第3回・PDF p.12、lec03-main-p012）。
  - STEP 2：不合格（終了コード 1）。pytest -q は34件すべて通過（5.43秒、終了コード 0）したが、ゲートは段階1で退行ケース3件すべて不合格となり、終了コード 1 で止まった。run_id は 86844d19f396401a9eb9f7242ce83a43、instructions_sha は f5b3ae3f5037。合格率 0.00（ベースライン 1.00 ±0.00）、出典付与率 0.00、検索エラーの割合 0.00、1回あたりのモデル応答 2.00回、1回あたりの時間は平均 2.3秒・中央値 2.4秒。
  - STEP 3：合格（終了コード 0）。git restore app/agent.py で元に戻すと、退行ケースの合格率は 1.00 に戻り、判定は合格になった。git status / git diff で app/agent.py に差分が残っていないことを確認した。
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - MLflowでSTEP 1とSTEP 2の2つのrunを比べると、instructions_sha だけが b922c00126d0 から f5b3ae3f5037 に変わり、合格率と出典付与率が 1.00 から 0.00 になった。モデル（gemini-3.5-flash-lite）や評価セット（lec08_regression.jsonl v1）は変わっていない。
  - トレースの search_materials span を見ると、検索結果自体にはページ番号（例：page 12）が含まれていたのに、回答に出典（第N回・PDF p.N）が付かなくなった。
  - つまり、検索や判定ルールが壊れたのではなく、INSTRUCTIONSから出典の指示1行「根拠ごとに『第N回・PDF p.N』を付ける。」を消したことが原因。テストはコードの動作だけを見るので通ったが、ゲートは回答の品質（出典付与）を見るので止まった。
- 気づき・疑問：
  - テストが通ることと、品質が保たれることは別だと分かった。指示1行の変更で出典付与率が 1.00 から 0.00 になった。
  - runの比較（何が変わったか）とトレース（どこで落ちたか）で、原因を切り分けられた。
  - 疑問：出典の指示がなくても、モデルがときどき出典を付けることはあるのか。

## 宿題

- 取り組んだレベル：実装
- 選んだ理由：発展は GitHub Actions シークレット GEMINI_API_KEY の登録が必須だが、登録しない方針のため実施しない。実装は Codespaces シークレット（設定済み）のみで実行でき、Actions シークレットの登録は不要なため、登録を必要としない最も高いレベルである実装を選んだ。
- やったこと：
  - app/gate.py の check_answer にルール `cited_pages_retrieved` を追加した。回答に書いた出典ページ（回, ページ）がすべて検索で取得したページに含まれるとき True になる（`bool(cited) and cited <= retrieved`）。
  - 出典の抽出（CITATION）をタイトル付きの出典（例：第2回・MLOps入門PDF p.51）にも対応させ、（回, ページ）の組を取り出すようにした。従来の正規表現は回番号しか取り出せず、タイトル付きの出典に一致しなかった。
  - CHECK_NAMES に "cited_pages_retrieved": "引用ページが検索済み" を追加した。
  - `expected_lecture` は cited が（回, ページ）の組になったため、回番号の集合で判定するようにした（`expect_lecture in {lec for lec, _page in cited}`）。
- 確認：
  - 指示の検証コマンドを実行し、想定どおり 5 項目すべて True になることを確認した（citation / searched / no_search_error / expected_lecture / cited_pages_retrieved）。
  - `uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加` を実行した。段階0の pytest は 34 passed、段階1の退行ケース 3 件はすべて合格し、新ルール「引用ページが検索済み」は 3 件とも ✓ だった。合格率 1.00、出典付与率 1.00、検索エラーの割合 0.00。MLflow run「ルールを追加」（experiment: lec08-gate）に記録した。
  - `uv run pytest -q` は 34 passed in 7.69s。
- 結果：
  - 実装は完了。発展は未実施（Actions シークレット GEMINI_API_KEY を登録しない方針のため）。
- 気づき・疑問：
  - 引用の正規表現が回番号しか取り出さないと、ページ単位のルールは書けない。出典の書き方（タイトル有無）に依存しないよう、正規表現は「第N回」と「PDF p.N」の両方を捉える必要がある。
