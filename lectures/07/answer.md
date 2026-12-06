# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-1cd3bd15931638770707687205"
- STEP 4 の `cloudfront_distribution_id`："E3IEKDO2I57P6L"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-06T12:34:37.337000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:34:38.626000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！このチャットボットは、オープンソースの言語モデルに基づいて開発されたものです。具体的には、様々な情報を理解し、質問に答えるための知識を持っています。私の主な目的は、ユーザーが質問や懸念事項について、わかりやすく、迅速に情報を得られるようにサポートすることです。\n\n質問や話題があれば、お気軽に聞いてください。例えば、特定のトピックに関する情報、一般的な知識の質問、趣味や興味に関する話題など、幅広い内容に対応できます。何かお手伝いできることがあれば、どうぞお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 142, "totalTokens": 149, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T12:34:38.635000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e REPORT RequestId: 57f6de07-2fa7-49db-9999-f2f44275627e    Duration: 2994.12 ms    Billed Duration: 3266 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 271.29 ms
2026-12-06T12:36:24.793000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:36:27.463000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Bedrock response: {"output": {"message": {"content": [{"text": "このチャットボットの仕組みは、主に以下の要素によって構成されています：\n\n1. **自然言語処理 (NLP)**：\n    - **テキスト解析**：ユーザーの入力を理解するために、テキストを解析します。\n    - **意味理解**：文脈や語彙を使って、ユーザーの意図や質問の意味を理解します。\n    - **応答生成**：理解した情報を基に、適切な応答を生成します。\n\n2. **機械学習**：\n    - **トレーニングデータ**：大量の対話データを使用して、モデルを学習させています。\n    - **学習アルゴリズム**：深層学習や強化学習などのアルゴリズムを使用して、モデルの精度を向上させています。\n\n3. **データ管理**：\n    - **データベース**：ユーザーの質問や会話履歴を保存し、将来の会話の文脈を提供します。\n    - **API**：外部サービスやデータベースにアクセスし、必要な情報を提供します。\n\n4. **ユーザーインターフェース (UI)**：\n    - **テキストベースのインターフェース**：ユーザーがテキストを入力し、応答を表示するためのインターフェースです。\n    - **多様なプラットフォーム対応**：ウェブ、スマートフォンアプリ、メッセージングアプリなど、様々なプラットフォームで利用可能です。\n\n5. **セキュリティとプライバシー**：\n    - **データ保護**：ユーザーの個人情報や会話内容を保護するための対策を講じています。\n    - **コンプライアンス**：データ保護法規やプライバシーポリシーに準拠しています。\n\nこれらの要素が組み合わさることで、ユーザーが自然な会話を行えるようになっています。具体的な技術スタックやアルゴリズムは、開発者や提供元によって異なります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 418, "totalTokens": 427, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：質問内容を取得する方法は以下のコマンドとわかった。
```
 aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" \
  --since 10m \
  --filter-pattern '"Processing message:"'
2026-12-06T12:34:37.337000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Processing message: このチャッどボットは
2026-12-06T12:36:24.793000+00:00 2026/12/06/[$LATEST]3f719da8b96d4b3692595e6f4325f04e Processing message: このチャットbotの仕組みは？
```

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。）：

動作・ログで確かめたこと

12月6日 12:34 の実行では、Amazon Nova Lite（us.amazon.nova-lite-v1:0）を使用し、入力7・出力142トークン、実行時間は約2.99秒でした。初回起動時間は約271ミリ秒、最大メモリ使用量は90MBです。12:36 の実行も同じモデルで、入力9・出力418トークンでした

公開範囲
画面はCloudFront経由で配信されます。画面自体にはアクセスできますが、チャットAPIの POST /chat はCognito認証が必要で、ログイン前のAPIアクセスは HTTP/2 401 でした。利用者自身のサインアップは無効で、Terraformで指定されたメールアドレスの利用者だけが招待されます。

構成
- 画面配信：CloudFront（aws_cloudfront_distribution.website）
- 画面ファイル保存：S3（aws_s3_bucket.website。CloudFront経由でのみ読み取り）
- 認証：Cognito（ユーザープール、クライアント、招待ユーザー）
- API：API Gateway（POST /chat）
- アプリ処理：Lambda（aws_lambda_function.chat）
- 回答生成：BedrockのNova Lite。モデルそのものではなくLambdaから呼び出す設定・権限をTerraformで定義
- ログ：CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）
- 実際に作成されたリソース一覧は terraform state list で確認できます

月額試算

記録された2回分の平均は、入力8・出力280トークンです。例として月20,000回の質問を仮定すると、月間約16万入力トークン・560万出力トークンになります。推論料金は、Bedrock料金ページで確認した単価を使い、

0.16 × 入力単価（100万トークンあたり）＋ 5.6 × 出力単価（100万トークンあたり）

で計算できます。質問数と単価がまだ確定していないため、現時点では金額は未確定です。

- AI ツールを使った箇所と、自分で確かめた範囲：ターミナルの内容及びファイル設定を確認してもらい、ターミナルの内容については確認した。
- 気づき・疑問：LLM使用料金だけでなくこの仕組み自体作るのにどれぐらいお金かかる？教育機関かつ大規模演習なので、ディスカウントとかあるのか？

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-*-us-east-1 を削除しました。
