# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：+ website_bucket_name = (known after apply)
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created

+ resource "aws_lambda_function" "chat" {
    + architectures                     = (known after apply)
    + arn                               = (known after apply)
    + code_sha256                       = (known after apply)
    + filename                          = "./.build/chat_lambda.zip"
    + function_name                     = "simplechat-chat"
    + handler                           = "index.lambda_handler"
    + id                                = (known after apply)
    + invoke_arn                        = (known after apply)
    + last_modified                     = (known after apply)
    + memory_size                       = 128
    + package_type                      = "Zip"
    + publish                           = false
    + qualified_arn                     = (known after apply)
    + qualified_invoke_arn              = (known after apply)
    + region                            = "us-east-1"
    + reserved_concurrent_executions    = -1
    + response_streaming_invoke_arn     = (known after apply)
    + role                              = (known after apply)
    + runtime                           = "python3.14"
    + signing_job_arn                   = (known after apply)
    + signing_profile_version_arn       = (known after apply)
    + skip_destroy                      = false
    + source_code_hash                  = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    + source_code_size                  = (known after apply)
    + tags_all = {
        + "Environment" = "Dev"
        + "ManagedBy"   = "Terraform"
        + "Project"     = "simplechat"
      }
    + timeout = 30
    + version = (known after apply)

    + environment {
        + variables = {
            + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
          }
      }

    + ephemeral_storage (known after apply)
    + logging_config    (known after apply)
    + tracing_config    (known after apply)
}
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-729c0eaaf329506143774d4737"
- STEP 4 の `cloudfront_distribution_id`：E11WFDSJ6NIO9V
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T20:18:52.854000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d INIT_START Runtime Version: python:3.14.mainline.v118     Runtime Version ARN: arn:aws:lambda:us-east-1::runtime:eaebdc1115476ede1dce9876df554dcaaae527c20c43bd19bfeaa754e9eafb4d
2026-12-06T20:18:53.142000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d START RequestId: 48019616-2693-4e96-82d7-22fe401e5547 Version: $LATEST
2026-12-06T20:18:54.737000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d Initialized Bedrock client in region: us-east-1
2026-12-06T20:18:54.794000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d Processing message: こんにちは
2026-12-06T20:18:54.794000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d Using model: us.amazon.nova-lite-v1:0
2026-12-06T20:18:54.794000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "こんにちは"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
2026-12-06T20:18:55.586000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば気軽に聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T20:18:55.595000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d END RequestId: 48019616-2693-4e96-82d7-22fe401e5547
2026-12-06T20:18:55.595000+00:00 2026/12/06/[$LATEST]1424cccb6f104cf4b8a8a690e1fb182d REPORT RequestId: 48019616-2693-4e96-82d7-22fe401e5547    Duration: 2453.03 ms Billed Duration: 2737 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 283.76 ms
```

- 気づき・疑問：terraform planで適用前の差分を確認することで、誤設定や意図しない削除のリスクを減らせることが分かった。また、API Gateway・Lambda・Bedrockが連携する構成では、CloudWatch Logsを確認することで処理がどこまで到達したかを切り分けられることを学んだ。一方で、認証で拒否されたリクエストは通常Lambdaに到達しないため、その場合はAPI GatewayやCognito側の設定を確認する必要があると理解した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：
  CloudWatch Logs で Lambda の実行ログを確認した。2026-12-06T20:18:54 にメッセージ「こんにちは」を処理し、使用モデルは us.amazon.nova-lite-v1:0 だった。入力トークン数は2、出力トークン数は25、合計27トークンで、実行時間は約2.45秒（Duration: 2453.03 ms）だった。Lambda と Bedrock が正常に連携して応答できることを確認した。
公開範囲：
フロントエンドは CloudFront の URL から誰でもアクセスできる。API は API Gateway 経由で公開されているが、未認証でアクセスした場合は HTTP/2 401 Unauthorized が返されることを確認した。そのため、実際にチャット機能を利用するには Cognito によるログインが必要である。

構成：
フロントエンド：
- CloudFront（aws_cloudfront_distribution.website）
- S3（aws_s3_bucket.website）

認証：
- Cognito User Pool（aws_cognito_user_pool.chatbot）
- Cognito User Pool Client（aws_cognito_user_pool_client.chatbot）

API：
- API Gateway（aws_api_gateway_rest_api.chatbot）

バックエンド：
- Lambda（aws_lambda_function.chat）

生成AI：
- Amazon Bedrock（Nova Lite）

ログ：
- CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）

月額試算：
前提：
利用者100人 × 1日10回 × 20日 = 20,000質問／月

STEP5のログより
入力トークン数：2
出力トークン数：25

利用モデル：
Amazon Nova Lite
入力単価：$0.06 / 100万トークン
出力単価：$0.24 / 100万トークン

入力トークン総数：
20,000 × 2 = 40,000

出力トークン総数：
20,000 × 25 = 500,000

推論費用：
40,000 / 1,000,000 × 0.06
+
500,000 / 1,000,000 × 0.24
=
約0.1224 USD / 月

- AI ツールを使った箇所と、自分で確かめた範囲：
AIには、Terraform plan の内容の確認、AWSサービス構成の整理、月額試算の考え方の確認に利用した。
一方で、実際の terraform plan・terraform apply の実行結果、CloudFront・Cognito・API Gateway・Lambda・Bedrock の構成確認、HTTP 401 の応答、CloudWatch Logs に出力された実行ログについては自分で確認した。また、Lambda が実際に Nova Lite を利用して応答していることもログから確認した。
- 気づき・疑問：
今回の例では推論コスト自体は非常に小さいことが分かった。一方で、実際の運用では会話履歴が入力に含まれるためトークン数は増加する。また、推論費用だけでなく CloudFront、API Gateway、Lambda、CloudWatch Logs などの周辺サービスの料金も考慮する必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxx-us-east-1 を削除しました。
