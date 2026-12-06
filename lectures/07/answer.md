# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-130c7608c33c3f800cfa859e3b"
- STEP 4 の `cloudfront_distribution_id`："E1J63WPGUHJJ5E"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:16:16.858000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:16:17.826000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はリアルタイムの情報にアクセスできないため、今日の日付を知ることはできません。現在の日付を知りたい場合は、お手元にあるカレンダーやインターネット、スマートフォンなどのツールを参照することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 53, "totalTokens": 64, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:16:17.838000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 REPORT RequestId: eb6bde70-5173-41e3-aaf5-957236d9e99f    Duration: 2786.03 ms      Billed Duration: 3127 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 340.92 ms
2026-12-05T06:16:50.993000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:16:51.749000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Bedrock response: {"output": {"message": {"content": [{"text": "私のデータは2022年9月までのものですので、それ以降に選出された大統領の名前を知ることはできません。2022年9月時点では、ジョー・バイデンが第46代大統領でした。最新の情報については、ニュースサイトや政府の公式ウェブサイトなどで確認することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 75, "outputTokens": 74, "totalTokens": 149, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:16:51.759000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 REPORT RequestId: 8c522158-ec57-44c5-a125-3aa37811c9cb    Duration: 765.87 ms       Billed Duration: 766 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T06:17:27.237000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:17:28.043000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 Bedrock response: {"output": {"message": {"content": [{"text": "カナダの首都はオタワです。カナダは連邦制をとっており、オタワは連邦政府の首都として機能しています。オタワはオンタリオ州に位置しており、カナダの東部に位置しています。カナダには他の州や地域にも重要な都市がありますが、連邦政府の首都としての役割はオタワが担っています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 161, "outputTokens": 90, "totalTokens": 251, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:17:28.045000+00:00 2026/12/05/[$LATEST]764e7ebd03fa4b46888a28395acb6a25 REPORT RequestId: 103cbf94-8856-4b26-a2b9-965beb7371e7    Duration: 817.57 ms       Billed Duration: 818 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：AWSのサービスを使って簡単にチャットアプリがデプロイできることを体験することができた。クラウドサービスを使って自分が作成したアプリを公開する仕組みについて学ぶことができ、細かな設定ができる反面、しっかり設計していないと、エラーが発生したり、思わぬ課金が発生することも理解できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、動作を確かめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
時刻　2026年12月5日 15:16:17
使ったモデル　us.amazon.nova-lite-v1:0
　入力トークン数：161トークン/回（質問3回目）
　出力トークン数： 90トークン/回
実行時間　0.818秒

公開範囲
自分のみ利用可
ログインしないと、リソースの取得や閲覧などが一切できない

構成
S3バケット内に配置された実際の画面用ファイル
　aws_cloudfront_distribution.website
　aws_cloudfront_origin_access_control.website
ユーザーがブラウザで操作するWeb画面を配信するコンポーネント
　aws_s3_bucket.website
　aws_s3_bucket_cors_configuration.website
　aws_s3_bucket_policy.website
　aws_s3_bucket_public_access_block.website
Webアプリの静的ファイルを保存するセキュリティ設定
　aws_s3_object.config_js
　aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
　aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
　aws_s3_object.index_html

月額試算
"stopReason": "end_turn", "usage": {"inputTokens": 161, "outputTokens": 90, "totalTokens": 251, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
1か月の質問数　20,000回、日本円換算　$1=150円で計算
Amazon Nova Lite（AIモデル利用料）：$0.63　約95円
AWS Lambda：$0.04　約6円（無料枠内なら0円）
Amazon API Gateway：$0.02　約3円（無料枠内なら0円）
合計：約$0.69/月　約104円/月

- AI ツールを使った箇所と、自分で確かめた範囲：ログの確認は自分で確かめ、利用料の計算はAIを活用した
- 気づき・疑問：月間2万回の利用想定であっても、「Amazon Nova Lite」は軽量モデルであるため、月額100円程度に収まる計算になった。ただし、InputTokensは質問を繰り返すと累積される。今回のテストも質問を3回繰り返した状態で試算を行っている。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-393897071442-us-east-1 を削除しました。
