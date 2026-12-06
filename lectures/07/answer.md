# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1UTKQHUMGZD1M
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2-1
- やったこと：
     TerraformでチャットアプリをAWSにデプロイし、ログイン・回答・未認証アクセスの拒否・Lambdaのログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     動作：2026年12月6日09:51 UTCのログで、us.amazon.nova-lite-v1:0 の使用を確認した。入力40トークン、出力26トークン、Lambdaの実行時間は約5.58秒、最大メモリ使用量は92MBだった。
     公開範囲：画面のURLにアクセスするとログイン画面が表示され、設定したメールアドレスでログイン後にチャットを利用できた。画面からのサインアップは無効に設定されている。認証トークンを付けずにAPIを呼ぶと HTTP/2 401 が返った。
     構成：CloudFrontが画面を配信し、S3が画面ファイルを保存する。Cognitoが利用者を認証し、API GatewayがAPIの入口と認証確認を担う。Lambdaが処理を実行し、Bedrockが回答を生成する。ログはCloudWatch Logs、Terraformのstateは専用のS3バケットに保存する。 
     月額試算：先ほど計算した条件では、推論費用は月額$0.1728。計算条件と参照先は以下に記載する。
- AI ツールを使った箇所と、自分で確かめた範囲：
     AIに手順の説明、出力の読み取り、月額試算と記録の整理を支援してもらった。
     コマンドの実行、設定ファイルの編集、planの確認、ログイン、質問の送信、401応答とログの確認は自分で行った。
- 気づき・疑問：
     画面を開けることと、認証してAPIを利用できることを分けて確認する必要があると分かった。
     ターミナルを開き直すとAWSのプロファイル設定を再指定する必要があり、認証設定のエラーを経験した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->
- 変更したところと理由：
  - `simplechat/lambda/index.py` の `maxTokens` を512から16に変更した。生成上限を小さくしたとき、回答がどう変わるか確認するため。
- planの差分（最後の行と、変わるリソース）：
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
  - `aws_lambda_function.chat` の `source_code_hash` が変更された。
  - 適用結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。
- 変更の前後の結果（同じ質問での違い）：
  - 質問は「日本の首都はどこですか？1文で答えてください。」を使った。
  - 変更前は「日本の首都は東京です。ただし、日本の首都を正式に定めている法律は存在しない。」という回答があり、ログでは出力26トークンだった。
  - 変更後は「東京は日本政府が置かれていて、事実上日本の首」で回答が途切れた。
  - ログでは出力16トークン、`stopReason` は `max_tokens` だった。生成上限に達して終了したことを確認した。
  - 入力トークン数は変更前40、変更後84で、会話履歴などの条件も異なるため、厳密に条件をそろえた比較ではない。
- 戻し方と、戻した結果：
  - `maxTokens` を512に戻して保存し、`terraform plan -out=day7-restore.tfplan` を実行した。
  - Lambdaのコード更新1件であることと、コードのハッシュ値が変更前に戻ることを確認して適用した。
  - 適用結果は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。
  - 再質問すると「実は日本の首都は法的には定められていません。」と文末まで回答された。生成途中の途切れは見られなかったが、回答内容には違いがあった。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - Gemini APIの `gemini-3.5-flash-lite` に接続した。

- APIの仕様（認証・リクエストとレスポンスの形）：
  - `generateContent` にPOSTし、`x-goog-api-key` ヘッダーで認証した。
  - 入力は `contents` に入れ、本文は `parts[].text` で渡した。会話履歴の `assistant` は、Geminiに送るときに `model` へ変換した。
  - 回答は `candidates[0].content.parts`、使用トークン数は `usageMetadata` から取得した。
  - 画面が扱えるように、回答を既存のレスポンス形式へ変換した。

- APIキーの渡し方：
  - AWS CLIでSecrets Managerに保存した。
  - TerraformではシークレットのARNを取得し、そのシークレットだけを読み取る権限をLambdaに付けた。
  - LambdaへはARNを環境変数で渡し、実行時にキーを読み出して再利用した。

- 観測した失敗と、その原因・修正の根拠：
  - 計画作成時にAWSのSSO認証期限切れが発生した。再ログイン後に計画を作成できた。
  - 編集中にlambda.tfを誤って削除したため、Gitから復元し、設定を追加し直した。
  - Gemini APIの呼び出しでは、今回エラーは確認されなかった。

- 動作の結果（Lambdaのログなど）：
  - 計画は `Plan: 1 to add, 1 to change, 0 to destroy.` で、読み取り権限の追加とLambdaの更新を確認して適用した。
  - ログの `Using model:` が `gemini-3.5-flash-lite` となり、`Gemini response:` に「日本の首都は東京です。」が記録された。
  - 入力123トークン、出力6トークン、終了理由は `STOP`、Lambdaの実行時間は約3.26秒だった。

- 元に戻した結果：
  - `index.py` と `lambda.tf` をGitから元に戻し、`terraform.tfvars` のモデルを `us.amazon.nova-lite-v1:0` に戻した。
  - 計画は `Plan: 0 to add, 1 to change, 1 to destroy.` だった。Lambdaを更新し、Gemini用のシークレット読み取り権限を削除する内容を確認して適用した。
  - 再質問後、ログに `Using model: us.amazon.nova-lite-v1:0` と表示された。
  - 画面には「法的には首都は存在しませんが、政治的・文化的・経済的中心地は東京です。」と回答が返り、Bedrock版での動作を確認した。
  - Secrets ManagerのAPIキーは残っているため、最後の片付けで別途削除する。
### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Blue・Greenともに、呼び出しエラーとアプリのエラーが0件であること。
  - Greenの回答が質問に沿っており、`stopReason` が `max_tokens` になっていないこと。
  - コールドスタートを除いたLambdaの実行時間の平均で、GreenがBlueの2倍を超えないこと。
  - まず30回呼び出す。比較に使えるGreenの結果が3件未満なら追加で30回呼び出し、十分な結果を確認してから判断する。
- 2-1 Greenの変更：
  - Blueは版1のNova Lite、Greenは版2のNova Microとした。モデルだけを変更し、最初はGreenへ10％を振り分けた。
- 2-1 各段階のplanの最後の行：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 全体切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果：
  - 最初の30回はBlueが30回、Greenが0回だった。判断基準に従って30回追加し、Blueが25回、Greenが5回だった。合計はBlue55回・Green5回となった。
  - ログでは版1がNova Lite、版2がNova Microを使用していた。両方ともエラーは見つからず、終了理由は全件 `end_turn` だった。
  - コールドスタートを除く平均実行時間は、Blueが54件で約758ms、Greenが4件で約375msだった。
  - Greenの回答は挨拶に沿っており、途中で切れていなかった。確認した入力は `Hello` のみで、複雑な質問への品質は未検証である。
- 2-1 切り替えたか、切り戻したか、その理由：
  - Greenが事前の基準を満たしたため、版2へ全体を切り替えた。切り替え後の30回は、すべて版2で実行された。
  - その後、復旧操作の練習として版1へ切り戻し、`live` の接続先が1になったことを確認した。
- 2-1 切り戻しにかかった時間：
  - `time terraform apply day7-rollback.tfplan` の `real` は12.194秒だった。計画作成と、適用後の接続先確認の時間は含まない。
- 2-1 Terraformを通さずに切り戻したときのplanと、どちらにそろえたか：
  - 教材の検証操作として、AWS CLIで `live` を版2へ直接変更した。
  - Terraformの設定は版1だったため、planに `function_version = "2" -> "1"` が表示された。
  - Terraformの設定に合わせる方針で計画を適用し、接続先が版1になったことを確認した。- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->
- 片付けの状況：済
- 削除計画を適用した結果：
  `Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
- state用バケットの削除：
  `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 発展1で保存したGemini APIキーも、Secrets Managerから削除する操作を実行し、`DeletionDate` の表示を確認した。
