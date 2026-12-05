# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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


- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E81FB08KQC2SR"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-05T07:38:51.124000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Using model: us.amazon.nova-lite-v1:0
2026-12-05T07:38:53.795000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模な言語モデルを高速かつ効率的に微調整するための技術です。以下にLoRAの主な内容と特徴を説明します。\n\n### 主な内容と特徴\n\n1. **低ランク近似**:\n   - LoRAは、言語モデルの重み行列を低ランク近似によって近似します。これにより、モデルのパラメータ数を大幅に削減し、計算コストとメモリ使用量を削減します。\n\n2. **適応層の導入**:\n   - LoRAは、元の言語モデルの重み行列を2つの低ランク行列の積として近似します。これにより、元のモデルの重みを変更せずに、新しいタスクに適応する重みを追加できます。\n   - 具体的には、適応層（小さな重み行列）を導入し、この適応層を元の重み行列に掛け合わせることで、新しいモデルを生成します。\n\n3. **効率的なトレーニング**:\n   - LoRAは、適応層のみをトレーニングすることで、元のモデルの重みを変更しなくても新しいタスクに適応できます。これにより、計算コストとメモリ使用量が削減されます。\n\n4. **保存と転送の容易さ**:\n   - LoRAの適応層は小さいため、保存と転送が容易です。これにより、異なるタスク間でモデルを簡単に共有できます。\n\n### 応用例\n\n- **タスク固有の適応**: 特定のタスク（例：文書分類、翻訳、要約など）にモデルを適応させる際に、LoRAを使用することで、元のモデルを変更せずに新しいタスクに適応できます。\n- **資源の制約のある環境**: 計算リソースが限られている環境（例：エッジデバイス、モバイルデバイス）でも、LoRAを使用することで、効率的にモデルを適応させることができます。\n\n### メリット\n\n- **計算効率の向上**: 適応層のみをトレーニングすることで、元のモデルの重みを変更するよりも計算コストが低減されます。\n- **メモリ効率の向上**: 適応層は小さいため"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T07:38:53.804000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 REPORT RequestId: 92166c11-15f1-4471-87f6-8d47867399de  Duration: 4443.91 ms    Billed Duration: 4779 ms        Memory Size: 128 MB     Max Memory Used: 90 MB        Init Duration: 334.87 ms
2026-12-05T07:39:22.595000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Using model: us.amazon.nova-lite-v1:0
2026-12-05T07:39:24.028000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Bedrock response: {"output": {"message": {"content": [{"text": "先ほどの回答は、LoRAの概要と特徴を説明したものです。LoRAに関する説明は、以下のポイントを中心に展開されています：\n\n1. **低ランク近似の概念**:\n   - LoRAが低ランク近似によって言語モデルの重み行列を近似する仕組みを説明しました。\n\n2. **適応層の導入**:\n   - 適応層を導入し、この適応層を元の重み行列に掛け合わせることで新しいモデルを生成する仕組みを説明しました。\n\n3. **効率的なトレーニング**:\n   - 適応層のみをトレーニングすることで新しいタスクに適応できることを説明しました。\n\n4. **保存と転送の容易さ**:\n   - 適応層が小さいため、保存と転送が容易であることを説明しました。\n\n5. **応用例とメリット**:\n   - 特定のタスクへの適応や、資源の制約のある環境での応用例とメリットを説明しました。\n\nこれらのポイントを踏まえると、全体を通じてLoRAの基本的な概念とメリットを説明したものです。\n\nご質問が具体的な内容を指している場合、もう少し詳細な情報や特定のポイントについてお尋ねいただけますか？そうすれば、より詳細な回答を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 536, "outputTokens": 291, "totalTokens": 827, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T07:39:24.030000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 REPORT RequestId: 4f1a32f7-fd07-4510-9ddf-057bcf2c7932  Duration: 1435.44 ms    Billed Duration: 1436 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T07:39:55.444000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Using model: us.amazon.nova-lite-v1:0
2026-12-05T07:39:58.153000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 Bedrock response: {"output": {"message": {"content": [{"text": "LoRAの説明は、通常の授業では以下のような進行に相当する内容です：\n\n### 授業の進行とLoRAの説明\n\n1. **導入（5-10分）**:\n   - **内容**: LoRAの基本的な概念と目的を説明。\n   - **授業での位置づけ**: 新しい技術の概要を理解させるための導入部分。\n\n2. **詳細な説明（15-20分）**:\n   - **内容**: 低ランク近似の概念、適応層の導入、効率的なトレーニング方法の詳細。\n   - **授業での位置づけ**: 技術の詳細を説明し、理解を深めるための中核部分。\n\n3. **応用例とメリット（10-15分）**:\n   - **内容**: タスク固有の適応や資源の制約のある環境での応用例、計算効率とメモリ効率の向上。\n   - **授業での位置づけ**: 具体的な応用例を通じて技術の有用性を示す部分。\n\nこのように、LoRAの説明は、授業の導入部分、詳細な説明、そして応用例とメリットの説明に相当する内容を含んでいます。\n\n### 授業資料との関連性\n\nLoRAの説明は、特定の授業資料に紐づいている場合もありますが、一般的な機械学習や深層学習の授業で取り上げられるトピックとも関連しています。以下のような授業資料やトピックに関連する可能性があります：\n\n1. **機械学習の基礎**:\n   - 適応と微調整に関する基礎知識。\n\n2. **深層学習の基礎**:\n   - ニューラルネットワークの重み行列の近似と適応。\n\n3. **効率的なモデルのトレーニング**:\n   - 低ランク近似や転移学習に関するトピック。\n\n4. **実践的な機械学習**:\n   - 特定のタスクにモデルを適応させる方法。\n\n具体的な授業資料やカリキュラムによっては、LoRAの説明が組み込まれている場合もあります。授業のカリキュラムや教科書に応じて、LoRAの位置"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 858, "outputTokens": 512, "totalTokens": 1370, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T07:39:58.164000+00:00 2026/12/05/[$LATEST]17abea9c3b47468cb7dc107bb4277026 REPORT RequestId: 80bbec26-a64f-4289-8d65-972729b0c899  Duration: 2727.74 ms    Billed Duration: 2728 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

- 気づき・疑問：ログイン前のAPIは401を返し、Lambdaのログには記録されなかった。API GatewayがCognitoで認証を確認して拒否していることを確認できた。入力トークン数は9だったが、会話履歴を含めると会話が長いほど入力トークン数が増える点が気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の初回デプロイを完了し、ログイン、未ログイン時のAPI拒否、Lambdaのログ、作成したリソース一覧などを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
 【動作】
  us.amazon.nova-lite-v1:0へ質問し、S3とLambdaの説明を取得した。入力9、出力512、合計521トークン。
  LambdaはDuration 5093.02 ms、Billed Duration 5420 ms、最大メモリ使用量90 MBで実行された。stopReasonはmax_tokensだったため、  応答は512トークンの出限に達して途中で終了した。

  【公開範囲】
  CloudFrontの画面はログイン前でも表示されるが、チャットへの質問にはCognitoのトークンが必要である。未ログインのAPI呼び出しは401だった。
  サインアップ画面はなく、allowed_emailsに登録したメールアドレスだけがログインできる。

  【構成】
  CloudFrontが画面配信、S3が画面ファイル、Cognitoが認証、API Gatewayが/chatの入口、Lambdaがリクエスト処理、BedrockがNova Liteで応答生成、CloudWatch Logsがログ保存を担当した。実際のリソースはterraform state listで確認した。

  【月額試算】
  利用者100人×1日10質問×月20日=月20,000質問と仮定した。
  1質問あたり入力9、出力512トークンを使用し、20,000 × (9 × 入力単価 + 512 × 出力単価)で推論費用を計算した。
  Lambda、API Gateway、CloudFront、S3、CloudWatch Logsの料金は、推論費用とは別に確認した。
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：会話履歴を含めた場合、各質問の入力トークン数が増えるため、月額試算では短い1回だけでなく、長い会話の平均も考慮すべき悩んだ。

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
