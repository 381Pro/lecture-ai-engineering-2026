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

- 取り組んだレベル：発展
- やったこと：
  - lectures/08/gate.yml の内容を確認した（name: 品質ゲート、on: pull_request / workflow_dispatch、permissions: contents: read、段階0はAPIキーなしで走り、段階1は GEMINI_API_KEY が登録してあれば走り、なければ警告を出す）。
  - Actionsシークレット GEMINI_API_KEY の登録を試みた。Codespace内で、キーの値を画面に出さずに `printf '%s' "$GEMINI_API_KEY" | gh secret set GEMINI_API_KEY --repo 381Pro/lecture-ai-engineering-2026` を実行したが、HTTP 403（Resource not accessible by integration）で失敗した（終了コード 1）。`gh secret list` も同じ 403 だった。Codespacesのトークンにはシークレット管理の権限がない。
  - GitHub Web UIの Actions secrets ページを確認したところ「This repository has no secrets.」で、GEMINI_API_KEY は未登録だった。Web UIでの登録は、キーの値を画面に表示せずに入力する手段がないため行わなかった。
  - そのため、.github/workflows/gate.yml の追加と、別ブランチ lec08-gate-test での✗／✓確認は行わなかった。
- 結果：
  - 発展は未完了。シークレット登録がブロックとなり、テストPRは出していない。✗／✓の確認もできていない。
  - 演習分のPR（第8回 演習）のみ出す。
- 気づき・疑問：
  - ゲートを変更側が書き換えられないようにする方法を調べた。フォークには現在、ブランチ保護ルール（Settings > Branches にルールなし）も CODEOWNERS ファイルもない（リポジトリ内に .github/ も CODEOWNERS もなし）。方法としては、main に対するブランチ保護（Rulesets）で「品質ゲート」チェックの必須化と、CODEOWNERS（例：`.github/workflows/ @381Pro`）でワークフロー変更のレビュー必須を組み合わせるのが考えられる。
  - 疑問：Codespacesのトークンではシークレット登録ができない場合、学生はWeb UIで自分のキーを登録する想定なのか。
