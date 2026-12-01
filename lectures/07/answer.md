# 第7回 解答## 演習- STEP 3 の plan の最後の行: `Plan: 36 to add, 0 to change, 0 to destroy.`- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック:
  - 注：初回の plan ファイルは発展2の作業で上書きされたため、デプロイ時の構成を state から確認した値を記す。

```text
# aws_lambda_function.chat will be created
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック:
  - 注：初回の plan ファイルは発展2の作業で上書きされたため、デプロイ時の構成を state から確認した値を記す。

```text
# aws_lambda_function.chat will be created
function_name = "simplechat-chat"
handler       = "index.lambda_handler"
runtime       = "python3.14"
memory_size   = 128
timeout       = 30
environment {
  variables = {
    MODEL_ID = "us.amazon.nova-lite-v1:0"
  }
}
```

- STEP 4 の apply の最後の行: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`: E1F5M9B2680V7F
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）: `{"message":"Unauthorized"}`（HTTP 401）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）:

```text
2026-12-01 07:12:29 UTC Using model: us.amazon.nova-lite-v1:0
  usage input 2 / output 41 / total 43
  REPORT aa3a1aaa-bce2-4c75-9a91-5c7fd72197fe Duration 2908.45 ms
2026-12-01 07:15:21 UTC Using model: us.amazon.nova-lite-v1:0
  usage input 17 / output 73 / total 90
  REPORT f0b7e6cd-bb25-4867-90ac-20810664e9c3 Duration 1022.63 ms
```

- 気づき・疑問: 未認証の呼び出しは 401 になり、ログインしたユーザーだけがチャットを使える。ログに共有 Bedrock への切り替え行が出ていないことから、自分のアカウントの Bedrock で回答していることが分かった。

## 宿題

- どこまで進んだか: 発展2
- やったこと: 基礎・実装・発展1・発展2（2-1 手動 Blue/Green、2-2 Copilot エージェントモード）を順に実施し、発展1・発展2の変更はすべて元の構成に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）:
  - 動作：アプリで質問を送ると、Nova Lite が回答を返した。
  - 公開範囲：CloudFront の URL は誰でも開けるが、API は Cognito の認証がないと 401 を返す。ログインしたユーザーだけがチャットを使える。
  - 構成：CloudFront → S3（静的サイト）と API Gateway → Lambda → Bedrock（Nova Lite）。Cognito ユーザープールで認証する。Terraform の state は S3 に保存する。
  - 月額試算：仮定は利用者100人×1日10回×20日＝月20,000回、1回あたり入力17トークン・出力73トークン（07:15のログ）。単価は公式の料金ページ（https://aws.amazon.com/bedrock/pricing/）で 2026-12-01 に確認した。Nova Lite は入力 USD 0.06 / 100万トークン、出力 USD 0.24 / 100万トークン（us-east-1、Standard Tier）。入力 20,000×17＝340,000トークン→約 $0.02、出力 20,000×73＝1,460,000トークン→約 $0.35、合計 約 $0.37/月（推論のみ、無料枠引き前）。会話が続くと履歴分だけ入力トークンが増えるため、実際はもう少し増える。
- AI ツールを使った箇所と、自分で確かめた範囲の区別:
  - 発展2の2-2で Copilot（エージェントモード）を使った。Copilot が行ったのは index.py の maxTokens 変更、tfvars の書き換え、plan 作成、承認後の apply、30回のカナリア呼び出しとログ解析。自分で確かめたのは plan の差分と最終行、apply 後のバージョンとエイリアス、カナリアの集計（CloudWatch ログを自分で数え直した）、切り戻しの apply とその確認。2-2 の Gate 2 の判断と Gate 3 の切り戻しは自分で行った（Copilot の報告は Codespace の停止で失われ、見ていない）。
  - それ以外（演習・基礎・実装・発展1・発展2の2-1）は自分でコマンドを打って進めた。Copilot は使っていない。
- 気づき・疑問: Blue/Green の切り替えはエイリアスで安全にでき、切り戻しの apply 自体は12秒で終わる。maxTokens のような小さな設定が回答を壊すこと、AI の報告は plan やログそのものを見て自分で検証する必要があることが分かった。

### 実装 の記録

- 変更したところと理由: terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更した。モデルを変えたときの plan・apply と回答の違いを確かめるため。
- plan の差分（最後の行と、変わるリソース）: `Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは Lambda の環境変数 MODEL_ID のみ。
- 変更の前後の結果（同じ質問での違い）: 同じ質問で nova-micro から回答を確認した（2026-12-01 07:29:46 UTC、Using model: us.amazon.nova-micro-v1:0、usage input 111 / output 80 / total 191、Duration 2668.53 ms）。回答の内容は質問に沿ったものだった。
- 戻し方と、戻した結果: terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に書き戻し、plan と apply を行った。git status が clean になることを確認した。

### 発展1 の記録

- 接続先と、使ったモデル: Gemini API（Google AI Studio）、モデル gemini-3.5-flash-lite。Lambda から呼び出す。
- API の仕様（認証・リクエストとレスポンスの形）: API キーで認証する。generateContent を呼び、リクエストは contents と generationConfig（maxOutputTokens 512、temperature 0.7、topP 0.9）で、タイムアウトは25秒。レスポンスは candidates（回答文）と usageMetadata（promptTokenCount、candidatesTokenCount、totalTokenCount）を含む。
- API キーの渡し方: Codespaces secret GEMINI_API_KEY を Secrets Manager のシークレット simplechat/gemini-api-key に登録し、Lambda に環境変数 GEMINI_API_KEY_SECRET_ARN で ARN を渡した。Lambda は実行時に Secrets Manager からキーを読む。キーをコードや Git に書いていない。
- 観測した失敗と、その原因・修正の根拠: 動作確認では API 側の失敗は出なかった。実装時に気をつけた点として、ハンドラが try ブロックの内側（8文字インデント）にあるため、Gemini への分岐も8文字インデントにし、grep で行を確認してから差し替えた。
- 動作の結果（Lambda のログなど）: 「桃太郎の話を3行で教えて」を送り、Gemini から3行の回答を確認した（2026-12-01 07:57:35 UTC、Using model: gemini-3.5-flash-lite、usageMetadata prompt 207 / candidates 82 / total 289、Duration 3421.92 ms、API 側の失敗なし）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）: git restore で simplechat/lambda/index.py と simplechat/terraform/lambda.tf を戻し、terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に書き戻し、plan と apply を行った。plan の最後の行は `Plan: 0 to add, 1 to change, 1 to destroy.`。戻し後のログは 2026-12-01 08:01:57 UTC に Using model: us.amazon.nova-lite-v1:0、usage input 338 / output 31 / total 369、Duration 2926.48 ms。git status が clean になることを確認した。シークレット simplechat/gemini-api-key は Terraform 管理外のため残置し、片付け時に削除する。

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）: エラー0件、応答時間が Blue の2倍を超えない、回答が質問に沿っている、Green の件数が3件未満なら呼び出しを追加する。
- 2-1 Green の変更: terraform.tfvars の model_id を us.amazon.nova-micro-v1:0 に変更した（Blue は us.amazon.nova-lite-v1:0）。Lambda に publish = true を追加し、エイリアス live を作った。stable_version と canary_weight で振り分ける構成にした。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）:
  - エイリアス化: `Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア: `Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え: `Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し: `Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）: エイリアスを30回呼び出し、バージョン1（Blue、nova-lite）が24回、バージョン2（Green、nova-micro）が6回（Green 20%）。エラー0件。Duration の平均は Blue 602 ms（最大1200 ms）、Green 750 ms（最大2597 ms）。全30回で回答あり（outputTokens 31〜89）。
- 2-1 切り替えたか、切り戻したか、その理由: カナリアの結果が基準を満たしたため、全体を Green（バージョン2）に切り替えた。エラー0件、Green の平均 750 ms は Blue の平均 602 ms の約1.25倍で基準（2倍）以内、全30回で回答あり。Green の最大値 2597 ms は1回だけの外れ値であり平均で判断した。切り替え後、invoke 10回で全て ExecutedVersion 2、statusCode 200 / success:true を確認した。その後、手順どおりバージョン1に切り戻した。
- 2-1 切り戻しにかかった時間: apply 自体は12秒。編集 08:50:06 UTC から完了 08:53:41 UTC まで全体で約3分35秒（plan の refresh が遅かったため）。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか: aws lambda update-alias で実物をバージョン2に直接切り替えたところ、terraform plan でドリフトを検出した（function_version = "2" -> "1"、実物2→コード1へ戻す）。コード（Terraform）に合わせることにした。理由は、Terraform を信頼できる唯一の情報源とし、CLI での直接変更は緊急時の一時しのぎで、記録に残らず次回の apply で上書きされるため。plan -out と apply でエイリアスをバージョン1に戻し、08:59:04 UTC に確認した。
- 2-2 使った AI と、指示（貼り付け）: Copilot（エージェントモード）。指示ファイル lectures/07/copilot-2-2.md（31行）に書いた。Green の変更は simplechat/lambda/index.py の195行目 "maxTokens": 512 を 16 にする（わざと小さくして回答が途中で切れる Green にする）。判断基準は、エラー0件、Green の平均応答時間（REPORT の Duration 平均）が Blue の2倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）。3つの承認ゲート（① Green を出す apply の前＝plan 報告、② カナリア確認のあと＝バージョンごとの回数・エラー・応答時間の表と切り替え／切り戻しの提案、③ 切り替えまたは切り戻しの apply の前）で、人が「承認」と書くまで進ませない。ルールは、承認した plan ファイルだけを terraform apply に渡す、-auto-approve 禁止、terraform destroy・state コマンド・force-unlock・AWS 設定変更禁止、変更してよいファイルは terraform.tfvars と Green の変更に必要なファイルだけ、アカウントID・メールアドレス・トークンを報告に書かせない、分からないことは推測せず止めて質問させる、報告は日本語で plan やコマンド出力そのものも示すこと。指示ファイルは2-2終了後に削除した（PR に含めない）。
- 2-2 ① デプロイの報告と、自分の判断: Copilot は index.py（maxTokens 512→16）と terraform.tfvars（stable_version="1"、canary_weight=0.1）を編集し、plan /tmp/simplechat-green-approval.tfplan を作成した。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（エイリアスに routing_config 追加＋Lambda の source_code_hash 変更で新バージョン発行）。自分でターミナルから確認した：index.py 195行目 "maxTokens": 16、tfvars は model_id=nova-micro・stable_version="1"・canary_weight=0.1、plan の差分（alias will be updated in-place、+ routing_config、source_code_hash 変更、Plan 0/2/0）。Copilot は報告でアカウントID・ARNを伏せていた。「承認」と書いて apply させた。apply 後の確認：最新バージョン 3、get-alias は FunctionVersion "1"、RoutingConfig {"3": 0.1}。
- 2-2 ② カナリアの状況の報告と、自分の判断: Copilot はエイリアスを30回呼び出し、CloudWatch ログをバージョンごとに解析して Gate 2 の判断を確定したと発言したが、報告を提示する前に Codespace が停止し、チャットセッションは失われた。Copilot の報告（表・提案）は見ていない。自分でログを数え直した（427行、Using model 60件）：Blue v1（nova-lite）51回、平均665 ms、最大2825 ms、エラー0件、stopReason end_turn ×51。Green v3（nova-micro、maxTokens 16）9回、平均606 ms、最大2440 ms、エラー0件、stopReason max_tokens ×9（100%で回答が途中で切れている）。判断基準の照合：エラー0件、Green の平均 606 ms は Blue の平均 665 ms の約0.91倍で2倍以内、回答が途中で切れない、の3つ目を満たさない。判断：切り替えず切り戻す。
- 2-2 ③ 切り替えの報告と、自分の判断: 切り替えではなく切り戻しを選んだ。tfvars の canary_weight を 0.1 → 0 に書き換え（stable_version は "1" のまま、model_id は nova-micro のまま）、plan を day7.tfplan に保存した。差分を確認：aws_lambda_alias.live will be updated in-place、- routing_config、Plan: 0 to add, 1 to change, 0 to destroy.。apply は12秒、完了 09:55:14 UTC。get-alias で FunctionVersion "1"、RoutingConfig なしを確認。呼び出し3回すべてバージョン1。Gate 3 は Copilot ではなく自分で実施した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い: AI の自己修正として、最初のバージョン集計に不確実さがあった（grep の問題）ため、30回分をバージョン付きで再取得した。ルール違反はなかった（承認した plan ファイルだけを apply し、-auto-approve は使わなかった。報告ではアカウントID・ARNを伏せていた）。2-1 との違い：2-1 は自分でコマンドを打って進め、Green の変更はモデル差し替えだった。2-2 は Copilot に操作を任せ、Green の変更は maxTokens を 16 にする「わざと壊す」変更で、判断のポイントが「回答が途中で切れないか」だった。Gate 2 の報告を Copilot から受け取れなかったため、集計と判断と Gate 3 は自分で行った。実験の結論として maxTokens 16 は有害だったため、index.py は git restore で 512 に戻した（apply 不要、destroy が控えているため）。指示ファイル copilot-2-2.md は PR に含めないため削除した。

## 片付け

- 片付けの状況：済（2026-12-01）
- `terraform destroy` の最終行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`（destroy plan を作成して apply。CloudFront の削除に 9分18秒かかった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最終行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 46 件・DeleteMarkers 30 件を削除）
- Secrets Manager のシークレット `simplechat/gemini-api-key` を削除した（削除日時：2026-12-01T10:52:32 UTC）。
- 残存確認：CLI で S3・Lambda・API Gateway・Cognito・Secrets Manager が空、CloudFront は None を確認した。
