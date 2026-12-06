# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-cef93a0b4d58df9ab76bd597a4"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "EWV4TIXOLZ8GA"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T09:47:34.929000+00:00 2026/12/06/[$LATEST]075a9405466740b29329ae06898608e9 Using model: us.amazon.nova-lite-v1:0
2026-12-06T09:47:39.430000+00:00 2026/12/06/[$LATEST]075a9405466740b29329ae06898608e9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがあれば、ぜひ教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 28, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T09:47:39.450000+00:00 2026/12/06/[$LATEST]075a9405466740b29329ae06898608e9 REPORT RequestId: 81914b86-30dd-4506-ab93-9d963a39cf08  Duration: 6301.83 ms    Billed Duration: 6639 ms        Memory Size: 128 MB     Max Memory Used: 92 MB        Init Duration: 336.41 ms
```

- 気づき・疑問：気づきとしてはAIがコードを生成できるようになり、簡単なデプロイまで自動で行う中でいかに人間が介在しないで済むシステムの構築に軸が移っているような気がした。デプロイして終わりではなく効果検証まで含めたCICDのフローをいかにAIに自動化させるか問われていると感じた。疑問はterraformによってクラウド構築の手順が自動化された一方で、まだ自動化できていなかったり、ボトルネックとなっている領域があるのか気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：「Bedrock LLM チャットボット」とやり取りを行い動作を検証する
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### いくつかの質問を実行し動作を検証
| No. | 時刻 (UTC) | 質問 | 出力（要約） | 使用モデル | トークン数 (入力 / 出力 / 計) | 実行時間 (Duration) | 終了理由 (stopReason) |
|---|---|---|---|---|---|---|---|
| 1 | 09:47:34 | 挨拶（「こんにちは」等） | 挨拶とサポートの申し出 | us.amazon.nova-lite-v1:0 | 3 / 28 / 31 | 6,301.83 ms (Init: 336.41 ms) | end_turn |
| 2 | 10:18:59 | 疲れたという相談・つぶやき | 労いの言葉とリラックス方法（音楽、入浴、ストレッチ等）の提案 | us.amazon.nova-lite-v1:0 | 6 / 99 / 105 | 4,981.89 ms (Init: 350.79 ms) | end_turn |
| 3 | 10:23:42 | 平日夜30分・揚げ物なし・洗い物少なめの晩ご飯レシピ | 鶏胸肉の照り焼き、豆腐とネギの味噌汁等のレシピ（※3品目の途中で途切れ） | us.amazon.nova-lite-v1:0 | 32 / 512 / 544 | 2,860.96 ms | max_tokens |
| 4 | 10:24:44 | AWSとは何か・主要サービスについて | AWSの概要と主要サービス（EC2, Lambda, S3, RDS等）の紹介（※IAMの途中で途切れ） | us.amazon.nova-lite-v1:0 | 4 / 512 / 516 | 2,363.58 ms | max_tokens |
| 5 | 10:26:19 | 引っ越し前の準備・手順 | 日取り決定、業者選び、各種手続き、荷造り等の手順（※家財確認の途中で途切れ） | us.amazon.nova-lite-v1:0 | 16 / 512 / 528 | 3,378.30 ms | max_tokens |
| 6 | 10:28:48 | パソコンが重い時の対処法 | タスクマネージャー確認、CPU/メモリ使用率、ウイルススキャンなど10項目のチェックポイント | us.amazon.nova-lite-v1:0 | 14 / 486 / 500 | 3,172.28 ms | end_turn |
| 7 | 10:33:49 | React (TSX) のToDo登録コンポーネントのコード修正 | スペルミス（handoleSubmit）指摘、flatMap() 推奨、修正後コードの提示（※途中で途切れ） | us.amazon.nova-lite-v1:0 | 654 / 512 / 1,166 | 2,716.22 ms | max_tokens |

- 動作
     - 時刻：2026/12/06 09:47:34
     - 使用モデル：us.amazon.nova-lite-v1:0
     - トークン数：平均 入力 104.14, 出力 380.14, 合計 484.29
     - 実行時間：平均 3,682.15 ms（約 3.68 秒）

- 公開範囲：公開URLにはどの端末からもインターネット経由でアクセスできる。一方で、gatewayのチャットAPIはCognitoによる認証があり、認証をしていないユーザーはAPIを使用できない（401エラー）
- 構成：

```text
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```

- 月額試算：  
     仮定  
     1月あたりの質問数　利用者100人 × 1日10回 × 30日 = 30,000件  
     
     - Amazon bedrock   
     1件あたりのコスト　(平均入力トークン数（上記）104 ×  AmazonNovaLiteの1トークン当たりに変換した入力単価USD0.00000006 + 平均出力トークン数（上記）380 ×  AmazonNovaLiteの出力1トークン当たりに変換した単価USD0.00000024) = 0.00009744  
     30,000件 × 0.00009744USD = 2.9232USD  

     - API Gateway    
     30,000件 ÷ 1,000,000 × $3.50 = $0.105  

     - AWS Lambda   
     リクエスト: 30,000 ÷ 1,000,000 × USD0.20 = USD0.006  
     GB秒: 0.125 GB × 3.68秒 × 30,000回 = 13,800 GB秒  
     実行費: 13,800 × GB秒あたりの実行単価USD0.0000166667 = USD0.23  
     計: USD0.006 + USD0.23 = USD0.236  

     - CloudFront  
     静的ファイル4点配信（数万リクエスト / 数 GB）USD0.01 未満  
 
     - CloudWatch Logs  
     取り込み量1件あたり3kbと仮定。3 KB × 30,000回 ÷ 1,000,000 ≒ 0.09 GB   
     0.09 GB × 1GB当たりの料金USD0.76 = USD0.0684  

     - S3  
     保存数 MB / 少数 USD0.01 未満  

     - cognito  
     Terraform に含まれる User Pool USD0.00  

     - 合計：USD3.3326 = 536.60円(2026/12/06)  
     2026/12/06時点で、AWSLambda,CloudFront,CloudWatchLogs,s3,cgnitoは常時無料枠の範囲内なので実質的なコストはbedrock,gatewayのUSD3.34である

- AI ツールを使った箇所と、自分で確かめた範囲：AIツールはコスト算出のデータ収集に使用。自分はAWSにデプロイしたアプリの動作検証を行った。
- 気づき・疑問：AWSの使用メモリと計算リソースの使用時間の出力についてこんなに当たり前かもしれないがAWSのようなクラウド環境を初めて使用したため、細かく計算されるのかと驚いた。今回はmax_tokensが設定されていたため、本来の出力よりは抑えられている。今後はモデルの使用やネットワーク、ストレージなど考慮する点をしっかり頭に入れたうえで構築する必要性を感じた。 今回はコードの書き換えまで至らなかったため、コードを変更した後にその変更を実際に動いているサービスにどう適応していくのかが気になった。カナリアを用いて徐々にユーザーを移行させていく実際の手順なども身に着けておきたい。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
